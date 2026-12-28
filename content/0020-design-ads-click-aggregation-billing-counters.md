---
title: Design Ads Click Aggregation & Billing Counters
group: Core System Design
order: 20
---
# Design Ads Click Aggregation & Billing Counters

> All scale figures are hypothetical teaching numbers.

## Requirements

Count ad impressions and clicks per campaign/ad/publisher, aggregate for reporting (near real time) and billing (exact, auditable), detect invalid traffic (bots, click fraud) before charging advertisers, and support budgets/pacing: stop serving when daily budget exhausted. Disputes require reconstructing counts from raw logs.

Targets: billing counts exact and reproducible from raw events; reporting lag < 5 min; budget overspend bounded (e.g. < 5% before cutoff propagates); invalid-traffic filtering with measured false-positive rate — charging for bot clicks and not charging for real ones are both failures.

## Capacity estimation, step by step

Assume 100B impressions/day, 2B clicks/day (2% CTR). Impression events 100B × 200 B = 20 TB/day raw; clicks 2B × 300 B = 0.6 TB/day. Ingest rate: impressions ~1.16M/s average, 3M/s peak; clicks ~23k/s average, 70k/s peak. Counting every impression synchronously in a database is absurd; stream aggregation with local combining is mandatory.

Aggregation cardinality: campaigns 1M × ads 10M × publishers 1M × hour — full cross-product impossible; aggregate at defined grains: (campaign, hour), (ad, hour), (publisher, hour), (campaign, publisher, day) for billing reconciliation. State for (ad, hour) counters: 10M ads × 24 h × 16 B ≈ 4 GB in stream state — fine. Per-(campaign,publisher) daily pairs actually observed maybe 500M → sketches or sparse state with careful memory.

Budget pacing: campaign spend checked at ad-serving time; serving fleet needs current spend per campaign with < 1 min staleness. 1M campaigns × 8 B spend counter = 8 MB — broadcastable to serving nodes every few seconds as deltas.

## API and data model

```text
Impression beacon: GET /imp?ad_id&campaign_id&publisher_id&req_id&ts&sig -> 204 (or server-side log)
Click redirect:    GET /click?ad_id&req_id&sig -> 302 landing page (log before redirect)
Reporting API: GET /v1/reports?campaign&from&to&grain=hour -> impressions, clicks, spend
```

```text
Raw events (immutable): req_id, ad_id, campaign_id, publisher_id, user/device signals,
  ts, ip_hash, ua, placement, cost_model (CPC/CPM), price
Aggregates: (entity, window) -> impressions, clicks, invalid_clicks, spend_minor
Billing ledger: advertiser charges derived from validated aggregates, adjustments as entries
Budget state: campaign_id -> spent_today, cap, pacing curve
```

Signed beacons (HMAC over ids+timestamp) prevent forged impression/click injection by third parties; req_id joins impression→click for CTR and fraud analysis.

## Diagram

```text
Ad server -> impression stream --+-> Kafka -> stream aggregation
Click redirector -> click stream -+   |- IVT validation
                                      |- windowed counters (min/hr)
                                      +- budget spend -> ad serving
Raw events -> immutable object storage -> batch recompute/audit
Validated aggregates -> reporting store -> billing ledger/invoices
```

## Architecture

```text
Ad server -> impression log stream --------> Kafka -> stream aggregation
Click redirector -> click log stream ------>   |- validation/IVT scoring
                                               |- windowed counters (minute/hour)
                                               |- budget spend updates -> serving nodes
Raw events -> object storage (immutable, partitioned) -> batch recomputation/audit
Aggregates -> reporting store; validated aggregates -> billing ledger -> invoices
```

Two paths deliberately: streaming for reporting/pacing (fast, approximate), batch recomputation from raw logs for billing finalisation (exact, reproducible). Differences reconciled with adjustment entries, never silent edits.

## Deep dives

**Counting correctly.** Dedupe by req_id+event type (beacon retries, double-fires). Late events: mobile clicks delayed; windows allowed lateness (e.g. 1 h streaming, batch finalises at day+2). Exactly-once aggregation via stream processor checkpointing + idempotent sink upserts keyed by (entity, window). Time zones: billing day defined in advertiser timezone; store UTC, aggregate with tz-aware windows.

**Invalid traffic (IVT).** Layers: datacenter IP lists, known bot UA/fingerprints, velocity anomalies (one device 500 clicks/hour), click-to-impression ratio outliers per publisher, dwell/conversion absence, geo impossibility. Score events; billing excludes invalid, reporting shows gross vs valid. Publisher fraud (click farms, ad stacking, hidden impressions): viewability signals, placement audits, payment holds for anomalous publishers. False positives cost advertiser trust in opposite direction — sample-based human review and advertiser-facing IVT reports with categories.

**Budget pacing and cutoff.** Spend accrues from validated clicks (CPC) or impressions (CPM). Serving nodes receive spend deltas every ~10 s and local counters between syncs; overspend bound ≈ spend rate × propagation delay — for a campaign spending $10k/hour, 60 s delay ≈ $167 (1.7%) overshoot; state and cap contractually. Pacing algorithm spreads budget across day (probability of entering auction throttled by remaining budget vs remaining time) to avoid exhausting by 9 a.m. Frequency capping per user shares infrastructure with counters (approximate, Redis).

**Attribution and conversions.** Click → conversion window (e.g. 30 days) joins via click id stored by advertiser tag; aggregate conversions per campaign without exposing user-level data across advertisers. Privacy: consent signals, identifier deprecation (third-party cookies), aggregated reporting thresholds.

**Auditability.** Raw logs immutable (WORM object storage), aggregates reproducible by replaying batch job with versioned code; billing adjustments are ledger entries with reasons (IVT reclassification, make-good). Advertiser dispute = rerun counts for their campaign from raw and compare.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Stream + batch reconciliation (chosen) | Fast reporting, exact billing | Two paths to keep consistent |
| Stream only | Simplicity | Billing disputes unanswerable |
| Batch only (hourly) | Exactness, simplicity | Pacing/budget overspend, stale reporting |
| Third-party ad server | Speed to market | Margin, data ownership, IVT control |

## Scaling and failure handling

Kafka partitioned by campaign_id for aggregation locality; hot campaign (Super Bowl advertiser) salted across partitions with second-stage combine. Stream lag: reporting watermark displayed, pacing uses last known spend with conservative throttling as staleness grows. Click redirector must never fail closed: if logging pipeline is down, buffer locally/queue and still redirect — losing clicks is revenue loss, blocking clicks is advertiser harm. Batch recomputation catches streaming losses before invoicing.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Ingest/stream | ALB + MSK + Flink | Cloud LB + Pub/Sub + Dataflow | Front Door + Event Hubs + Stream Analytics |
| Raw archive | S3 Object Lock | Cloud Storage retention lock | Blob immutability |
| Aggregates/reporting | DynamoDB/Redshift | Bigtable/BigQuery | Cosmos DB/Fabric |
| Budget broadcast | ElastiCache + AppConfig | Memorystore + Pub/Sub | Azure Managed Redis + Service Bus |
| Batch audit | EMR/Spark + Athena | Dataproc/BigQuery | Databricks/Fabric |

## Traps

- Billing directly from streaming counters with no raw-log recomputation.
- Unsigned beacons anyone can forge.
- Deduping clicks by user+ad, deleting legitimate repeat clicks.
- Budget cutoff checked only in database at serving time (latency + hot rows).
- IVT filtering with no false-positive measurement.
- Advertiser timezone ignored in daily budgets/reports.

## Follow-ups, with answers

**Real-time advertiser dashboard vs final invoice differ?** Expected: label dashboard preliminary, show IVT/late adjustments; finalise billing after batch window.

**Publisher disputes invalidated clicks?** Provide categorised IVT evidence aggregates; appeals process with sampled raw review under privacy constraints.

**CPC auction pricing interaction?** Clearing price computed at serving, stored on impression/click event; aggregation sums actual prices, not averages.

**Frequency cap across devices?** Identity graph where consented; otherwise per-device caps and probabilistic estimates stated as such.

**Make-goods for under-delivery?** Ledger credit entries linked to campaign; serving priority boost until delivered.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: impressions dominate, pairs explode

Start from $100$B impressions and $2$B clicks daily: $20\,\mathrm{TB}$ plus $0.6\,\mathrm{TB}$ raw, peaking near $3$M impressions/s and $70$k clicks/s. At $3\times$ that is $300$B impressions, $6$B clicks, $61.8\,\mathrm{TB/day}$ and peaks of $9$M/s and $210$k/s. At $10\times$ it is one trillion impressions, $20$B clicks, $206\,\mathrm{TB/day}$, $30$M impressions/s and $700$k clicks/s at peak. Local combining keeps stream CPU roughly linear, so the fragile term is cardinality. The (ad, hour) state grows from about $4\,\mathrm{GB}$ to $12\,\mathrm{GB}$ and $40\,\mathrm{GB}$ if ad count scales with traffic, which is manageable; observed (campaign, publisher, day) pairs, already near $500$M, would reach $1.5$B and then $5$B, and that sparse join state — not raw ingest — breaks first. Budget risk scales in money rather than percentage:

$$\text{overspend}\approx \dot{S}\,\Delta t,\qquad \$10\mathrm{k/h}\times 60\,\mathrm{s}\approx \$167\ \text{at baseline}$$

If a campaign's spend rate triples, the same sixty-second propagation delay leaks about $\$500$; at ten times the rate, about $\$1{,}667$, still near $1.7\%$ but now large enough to trigger contractual disputes. A single hot campaign also concentrates Kafka partitions, so salting with a second-stage combine must be ready before a major sporting event, not improvised during it. Reporting storage and batch recomputation grow linearly and can be bought; exact pair-level billing state and overspend dollars cannot.

### Drill: invalid-traffic model turns hostile

Simulate a new IVT model that suddenly invalidates $18\%$ of clicks for a large publisher whose historical rate is $3\%$, while conversion volume stays normal. Detection thresholds: publisher IVT rate moving more than five percentage points in fifteen minutes, advertiser-level valid-click drop above $10\%$ hour-on-hour, sampled human-review false-positive estimate above $2\%$, and stream-versus-batch count divergence above $0.25\%$. Trust-and-safety on-call freezes the model version, reverts scoring to the previous release, and marks affected windows preliminary rather than billable. Clicks keep redirecting — the redirector never fails closed — and raw signed events remain immutable for recomputation. Degradation is deliberately asymmetric: pacing may use conservative spend estimates, but invoicing waits for batch finalisation and adjustment entries. Rollback completes only after replaying the affected hours and issuing ledger credits where advertisers were charged; abort the model permanently if false positives stay above $2\%$ on the labelled sample.

### Rollout and ownership

Ship counting changes in shadow first: stream aggregates run beside production for one full billing cycle while finance reconciles them against batch recomputation from raw logs. Ads infrastructure owns aggregation and budget broadcast, trust and safety owns IVT thresholds, finance owns invoice finalisation and adjustment policy, and publisher operations owns appeals evidence. Promote from $1\%$ of campaigns to all campaigns only if reporting lag stays under five minutes, budget overspend remains below the $5\%$ bound, and stream-batch divergence is under $0.1\%$ at day close. Abort if spend-delta age exceeds $30$ seconds for sustained periods, if any campaign overspends beyond its contractual cap, or if dispute reconstruction cannot reproduce an invoice from raw events.

CTR is another lever worth stressing independently of traffic. If click-through rises from $2\%$ to $4\%$ on the same $100$B impressions — a format change, say, or a shift to search-like placements — clicks double to $4$B/day and peak click ingest to roughly $140$k/s while impression cost is unchanged; IVT scoring, attribution joins and CPC budget burn all double, and campaigns exhaust budgets by midday unless pacing curves are re-estimated. Time-zone boundaries create a daily thundering herd of their own: advertiser-local midnight resets budgets and reporting windows for many campaigns at once, so spend-delta broadcasts and day-close batch jobs should be staggered by timezone rather than fired on UTC midnight. Frequency capping shares the counter infrastructure but has opposite freshness needs — a stale cap shows an ad once too often, a stale budget spends real money — so under load, shed frequency-cap precision first and protect spend accuracy. Attribution windows add storage rather than throughput pressure: thirty days of click identifiers for conversion joins is $60$B records at baseline click volume, which argues for aggregated, thresholded conversion reporting instead of indefinite user-level retention.

### Sources

- [Google Ads: About invalid traffic](https://support.google.com/google-ads/answer/11182074?hl=en)
- [Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-managing.html)

## Rubric and closing

Rubric: requirements/billing exactness (20), volume/cardinality maths (20), stream+batch counting design (25), IVT and pacing (20), audit/privacy (10), failure behaviour (5).

Closing: "Signed impression and click events stream into windowed aggregation for five-minute reporting and budget pacing, while immutable raw logs in object storage let batch recomputation produce the exact, auditable numbers billing runs on. Invalid traffic is scored and excluded with measured false-positive rates, spend deltas broadcast to serving nodes bound budget overspend to a stated percentage, and every adjustment is a ledger entry. Fast numbers are labelled preliminary; invoiced numbers can be reproduced from raw events on demand."
