---
title: Design a Notification System
group: Core System Design
order: 4
---
# Design a Notification System

> All scale figures are hypothetical teaching numbers, stated so the arithmetic can be checked.

## Requirements — decisions I would lock first

One internal API sends notifications across push (APNs/FCM), email, SMS, WhatsApp-style messaging and in-app inbox. Callers specify user, template, data, priority (transactional vs marketing) and an idempotency key; the system resolves user preferences and quiet hours, renders localised templates, routes to providers, retries transient failures, tracks delivery/open events, and honours opt-outs and frequency caps.

Non-functional: transactional p95 from API call to provider handoff under 5 s (OTP under 2 s); no duplicate sends for the same idempotency key; at-least-once delivery attempt with dedupe, because exactly-once across external providers does not exist. Compliance: consent per channel, unsubscribe handling, and provider rules (SMS sender IDs, email authentication SPF/DKIM/DMARC) are requirements, not polish.

## Capacity estimation, step by step

Assume 500M notifications/day across channels: push 350M, email 100M, SMS 30M, in-app 20M. Average rate 500M / 86,400 ≈ 5,800/s. But traffic is spiky: a marketing campaign to 50M users in 10 minutes is 83,000/s, and a breaking-news push to 100M devices should land within minutes.

Provider limits size the drain: FCM/APNs accept high throughput with per-app quotas; email sending reputation caps a domain/IP pool to, say, 50k–200k/hour per IP until warmed; SMS aggregators might allow 100–1,000 TPS per route. Storage: notification records (id, user, channel, template, status timeline) at ~1 KB each × 500M/day = 500 GB/day — keep hot status 30 days (15 TB, partitioned by day), archive aggregates beyond that, and store rendered bodies only where legally needed (re-render from template + data instead).

Device tokens: 300M registered devices × ~200 B = 60 GB with indexes — a sharded KV store, with token invalidation handling as a first-class flow because stale tokens are the top cause of push "failures".

## API and data model

```http
POST /v1/notifications
{user_id, template_id, data:{...}, channels:["push","email"], priority:"transactional",
 idempotency_key:"order-9821-shipped", send_after?, expires_at?}
-> 202 {notification_id, status:"queued"}
GET /v1/notifications/{id} -> per-channel status timeline
POST /v1/users/{id}/preferences  {push:false, quiet_hours:"22:00-08:00", tz:"Asia/Kolkata"}
```

```sql
notifications(id, user_id, template_id, priority, idempotency_key UNIQUE, created_at, expires_at)
deliveries(notification_id, channel, provider, status, attempts, last_error, updated_at)
devices(user_id, device_id, platform, token, app_version, last_seen, valid)
preferences(user_id, channel, category, opted_in, quiet_hours, timezone)
```

## Diagram

```text
Product svc -> Notification API -> priority queues (per channel)
  -> router (prefs, quiet hours, caps) -> template render
  -> push workers -> APNs/FCM   email workers -> SES/IP pools
  -> SMS workers -> aggregators
Provider webhooks -> status store + analytics;  DLQ -> ops replay
```

## Architecture

```text
Product services --POST--> Notification API (auth, validate, idempotency)
   --> priority queues (transactional / marketing, per channel)
   --> router: preferences, quiet hours, frequency caps, channel selection
   --> template rendering (localised) --> provider workers
        |- push workers --> APNs / FCM
        |- email workers --> SES/SendGrid (IP pools by stream)
        |- SMS workers --> aggregators (multi-route)
   --> delivery events <-- provider webhooks --> status store + analytics
Dead-letter queue --> ops dashboard, replay tooling
```

Queues are the shock absorber and the priority mechanism: separate topics per priority × channel, workers scale per queue, and marketing workers are throttled or paused when transactional lag grows. The router is where policy lives — one place decides "user opted out of marketing email, it is 23:00 in their timezone, they already got 3 pushes today" — rather than every product team reimplementing it badly.

## Deep dives

**Channel selection and fallback.** For an OTP: SMS primary, voice/WhatsApp fallback after 60 s without verification (the caller signals success, cancelling pending fallbacks). For order updates: push if the app is installed and token valid, else email/SMS.

**Retries and provider failure.** Classify errors: invalid token/address → mark device invalid, never retry; throttling (429) → backoff with jitter and reduce worker concurrency; provider 5xx → exponential backoff (1m, 5m, 30m) then DLQ; permanent rejection (unsubscribed, spam complaint) → update preferences/suppression list immediately. Multi-provider routing for SMS/email: health-based failover, but careful — failing over email to a cold IP pool destroys deliverability, so keep secondary pools warm with a slice of traffic.

**Dedupe and ordering.** Idempotency key unique constraint at ingestion kills caller retries. Provider-level duplicates can still occur when a send succeeds but the response times out; accept this rare duplicate for marketing, and for OTPs include the code's validity window so a duplicate is harmless.

**Frequency caps and fatigue.** Global per-user caps (e.g. marketing push ≤ 3/day, ≤ 10/week across campaigns) enforced in the router with counters in Redis. Without this, five product teams each sending "just one" campaign produce an uninstall spike that no single team sees coming. Track opt-out and uninstall rate per campaign as guardrails with automatic campaign pause thresholds.

**Template and localisation.** Templates versioned, rendered server-side with the user's locale; missing translation falls back to default language, never to raw placeholders. Pre-render validation rejects templates with unfilled variables before they reach millions of inboxes.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Build on queues + providers (this design) | Multi-channel, policy-heavy, high volume | Team must run deliverability ops |
| Managed platform (Braze/CleverTap/OneSignal) | Marketing-led, speed over control | Cost at 500M/day, transactional latency control, data residency |
| Each team sends directly via provider SDKs | Tiny scale, one channel | No caps, no dedupe, inconsistent opt-outs — compliance risk |

## Scaling and failure handling

10x burst: queues absorb, workers autoscale, marketing sheds first. Provider outage: circuit-break, reroute channel or provider, and surface lag dashboards per priority so support knows OTPs are delayed before users complain. Queue backlog age, not just depth, is the alerting metric — 1M messages 10 seconds old is fine; 10k messages 10 minutes old is an incident for transactional.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| API + workers | ECS/Lambda + SQS/SNS | Cloud Run + Pub/Sub | Container Apps + Service Bus |
| Email | SES (dedicated IPs) | SendGrid/Mailgun via marketplace | Azure Communication Services Email |
| Push/SMS | SNS / AWS End User Messaging | FCM + aggregators | Notification Hubs, ACS SMS |
| State | DynamoDB + ElastiCache | Firestore/Bigtable + Memorystore | Cosmos DB + Azure Managed Redis |
| Events/analytics | Kinesis + S3/Athena | Pub/Sub + BigQuery | Event Hubs + Data Explorer |

## Traps

- One shared queue where a marketing blast delays OTPs.
- Retrying invalid tokens forever and getting throttled by APNs/FCM.
- No idempotency, so a caller retry double-sends a payment alert.
- Ignoring quiet hours/timezones — 3 a.m. promotional pushes.
- Sending expired notifications late instead of dropping them.
- No suppression-list handling: emailing users who unsubscribed or complained, torching sender reputation.
- Treating "sent to provider" as "delivered" in metrics.

## Follow-ups, with answers

**How do you know a push was delivered?** APNs/FCM confirm acceptance, not display; use delivery receipts where available, app-open/click events, and silent-push pings sparingly. Report "accepted" and "opened" as separate funnel stages, never conflated.

**A campaign must reach 100M devices in 5 minutes.** Pre-warm workers, fan out ingestion in parallel shards, use provider batch APIs, and accept that provider quotas set the floor — negotiate quota ahead of known events.

**User has 3 devices; notify all or one?** Transactional: all active devices with collapse keys. Marketing: most recently active device only, to reduce fatigue. In-app inbox is the durable record regardless.

**Cost control?** SMS is the expensive channel: route by country cost, prefer push/WhatsApp where consented, cap marketing SMS, and report cost per delivered notification by campaign.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: provider ceilings arrive before queue ceilings

The design carries $500$ million notifications/day, averaging about $5{,}800$/s, split into $350$ million push, $100$ million email, $30$ million SMS, and $20$ million in-app. At $3\times$, volume is $1.5$ billion/day or roughly $17{,}400$/s average; at $10\times$, $5$ billion/day or $58{,}000$/s average. A campaign that reaches $50$ million users in ten minutes already needs about $83{,}000$/s of ingestion and routing. The equivalent campaign becomes $250{,}000$/s at $3\times$ audience and $830{,}000$/s at $10\times$, although sensible campaign pacing should stretch send windows rather than demand that burst.

Storage scales linearly and unpleasantly. Notification records at $1$ KB each consume $500$ GB/day now, $1.5$ TB/day at $3\times$, and $5$ TB/day at $10\times$; thirty hot days grow from $15$ TB to $45$ TB and $150$ TB. Provider quotas bite earlier. If a warmed email IP can send $100{,}000$ messages/hour, it handles $2.4$ million/day, so $100$ million daily emails need about $42$ such IPs before redundancy:

$$
N_{\text{IP}} = \frac{100{,}000{,}000}{100{,}000 \times 24} \approx 42, \qquad N_{\text{IP},10\times} \approx 417
$$

SMS averages $347$/s today, about $1{,}040$/s at $3\times$, and $3{,}470$/s at $10\times$, far beyond a single $100$–$1{,}000$ TPS aggregator route during peaks. Push token hygiene also becomes a capacity issue: with $300$ million devices, even a $1\%$ stale-token rate creates millions of doomed sends. What breaks first is therefore email reputation and SMS route capacity, then status-store write throughput; internal queues can be scaled, but external trust cannot be provisioned overnight.

### Drill: OTPs age behind a marketing blast

Start a $50$-million-user campaign, then throttle one SMS aggregator to half its contracted TPS while OTP traffic rises. The paging metric is queue age, not depth: transactional p95 handoff above five seconds, OTP queue age above $30$ seconds, provider $429$ responses above $2\%$ for five minutes, or delivery-receipt lag doubling all trigger action. The incident commander pauses marketing workers first, preserving push and email capacity for transactional traffic, then shifts SMS volume to a second route by country where sender IDs are already approved. OTPs older than their validity window are dropped rather than delivered late, and callers receive a clear expired status so users can request a fresh code. If push is healthy, eligible users receive an in-app or push fallback, but marketing consent rules still apply. Rollback of the campaign resumes at $10\%$ of its former rate only after OTP p95 stays below two seconds for twenty minutes and provider throttling disappears. The drill fails if dashboards show messages merely accepted by providers while users still wait.

### Adding a WhatsApp-style channel safely

The lifecycle PM owns use cases and frequency policy, a deliverability lead owns provider approval and template quality, the SRE lead owns queues and failover, Compliance owns consent evidence, and Support owns user-facing explanations. Launch begins with transactional templates for one country, explicit opt-in checks, and a small set of senders whose quality ratings can be monitored hourly. Volume rises from $1\%$ to $10\%$, $50\%$, and $100\%$ of eligible traffic only if delivery rate, block rate, opt-out rate, and cost per delivered message stay within agreed bands. Abort if blocks exceed the provider warning threshold, template rejections spike, or transactional latency regresses because the new channel steals worker capacity. Rollback is a router rule returning traffic to SMS or push; templates and consent records remain intact for a later retry. Marketing use waits until transactional quality has survived a full month-end peak.

The operating budget should separate internal compute from provider spend per delivered message by channel and country. SMS and email reputation work can dwarf queue costs, so a campaign that looks cheap in worker utilisation may still be expensive once aggregator fees, dedicated IPs, and opt-out damage are included in the same report.

### Sources

- [Apple User Notifications](https://developer.apple.com/documentation/usernotifications)
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)

## Rubric and closing

Rubric: requirements incl. priority separation (20), capacity and provider-limit maths (15), queue/router architecture (20), retries/dedupe/expiry semantics (20), preferences/caps/compliance (15), failure and deliverability handling (10).

Closing: "One API, policy in one router, and queues separating transactional from marketing so a 50-million-user campaign can never delay an OTP. Ingestion absorbs 100k messages a second; per-channel workers drain at provider-safe rates with classified retries, dead-lettering, and token invalidation. Idempotency keys prevent duplicate sends, expiry timestamps drop stale messages instead of delivering them late, and per-user frequency caps plus quiet hours protect the channel from our own teams.
