---
title: Design a Rate Limiter
group: Core System Design
order: 2
---
# Design a Rate Limiter

> All scale figures are hypothetical teaching numbers, stated so the arithmetic can be checked.

## Requirements — decisions I would lock first

The limiter sits in front of a public API and enforces rules like: 1,000 requests/minute per API key, 100/minute per IP for unauthenticated traffic, 10 login attempts/5 minutes per account+IP, and a global ceiling per endpoint to protect a fragile downstream. It returns `429` with `Retry-After` and `X-RateLimit-Limit/Remaining/Reset` headers.

Non-functional: the check adds under 2 ms p99 — it runs on every request, so it must be cheaper than the work it protects. Availability: if the limiter is down, fail open for ordinary API traffic (a limiter outage must not become a total outage) but fail closed for login/password-reset endpoints, where the limiter is a security control.

## Capacity estimation, step by step

Assume the gateway sees 50,000 requests/s peak. Every request needs one limiter check (sometimes two: per-key and per-IP).

State size: 2M active API keys + 20M IPs seen per day, but only keys active in the current window need counters. Say 5M live counters × ~100 B (key, count, expiry, overhead) = 500 MB. Trivial.

That arithmetic drives the central design choice: a local in-memory pre-check plus periodic sync to Redis can cut Redis traffic 10–50x, at the price of bounded over-admission. With 20 gateway nodes each syncing every 100 ms, worst-case overshoot per key is roughly nodes × requests-in-sync-interval; for a 1,000/min key that is acceptable, for a 10-per-5-min login limit it is not — so strict rules go straight to Redis, loose rules use local counters.

## API and data model

```text
Rule:    {id, scope: api_key|ip|account|endpoint, limit, window_seconds,
          algorithm: token_bucket|sliding_counter, action: reject|throttle|log_only}
Check:   allow(key, rule) -> {allowed, remaining, retry_after_ms}
Headers: X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, Retry-After (on 429)
```

Rules live in a config store (etcd/Consul or a versioned DB table) and are pushed to gateway nodes; each node keeps the full rule set in memory (thousands of rules, not millions) and evaluates locally which rules apply before touching Redis.

## Diagram

```text
Client -> gateway node --+-- local token buckets (loose rules)
                         +-- strict rules -> Redis Lua (atomic, sharded)
                         +-- allowed? -> upstream service
Config service --versioned push--> gateway nodes
Limiter events -> Kafka -> abuse analytics / alerts
```

## Architecture

```text
Client --> API gateway node
             |- local token buckets (loose rules, synced async)
             |- strict check --> Redis cluster (Lua script, sharded by key)
             |- rule config <--- config service (push, versioned)
           --> upstream service (only if allowed)
Limiter events --> Kafka --> abuse analytics / alerting (who is being limited, how often)
```

The strict check is a single Lua script in Redis so read-modify-write is atomic: refill tokens based on elapsed time, decrement if available, return remaining and retry-after. Doing this as separate GET/SET from the gateway races under concurrency and over-admits exactly when a client is hammering.

## Deep dives

**Algorithm choice.** Fixed window (count per clock minute) is simplest but allows 2x burst at window boundaries — 1,000 at 12:00:59 plus 1,000 at 12:01:00. Sliding window log (store every timestamp) is exact but memory-heavy: 1,000 timestamps × 8 B per key, and trimming is O(n). Sliding window counter approximates with two fixed windows weighted by overlap: `estimate = prev_count × (1 - elapsed/window) + curr_count` — O(1) memory, error small when traffic is smooth, worse under bursty patterns. Token bucket (capacity B, refill r/s) allows controlled bursts up to B then enforces average r — the best fit for APIs, where a client batching 50 requests at once is legitimate. Leaky bucket smooths output to a constant rate, which suits protecting a downstream that cannot absorb bursts, but adds queueing delay to every request.

**Where it runs.** Client-side limiting is unenforceable. A standalone limiter service adds a network hop and a failure domain. Embedding in the gateway (library/sidecar) with Redis as shared state is the standard answer.

**Distributed accuracy.** With Redis sharded by key, all checks for one key hit one shard, so counts are exact for strict rules. The cost is cross-AZ latency if the shard leader is remote; pin gateway-to-shard affinity by region and accept per-region limits (e.g. limit split across regions by traffic share) rather than paying cross-region latency on every request.

**Abuse beyond volume.** Rate limiting by IP fails against distributed credential stuffing (10k IPs × 3 attempts each). Pair it with per-account limits, device fingerprint signals, and progressive challenges (CAPTCHA after N failures). The limiter is one layer; say so.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Redis + Lua token bucket | Exactness, shared state, moderate QPS | Redis becomes critical path; hot keys |
| Local counters + gossip/sync | Extreme QPS, latency-critical | Bounded over-admission; complex tuning |
| Managed (API Gateway usage plans, Cloud Armor, APIM policies) | Already on that cloud, simple rules | Coarse algorithms, per-request cost, lock-in |

## Scaling and failure handling

10x traffic (500k req/s): local pre-checks absorb most; Redis shards scale horizontally since keys hash evenly — except one giant customer whose key is hot; split that key into sub-buckets (`key#0..7`, limit/8 each) and sum approximately. Redis shard failure: fail open for API rules (log loudly), fail closed for auth rules, and keep local buckets running with last-known limits so behaviour degrades to per-node limiting rather than none.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Gateway | API Gateway / ALB + WAF rate rules | Apigee / Cloud Load Balancing + Cloud Armor | API Management policies / Front Door WAF |
| Shared counters | ElastiCache Redis cluster | Memorystore Redis | Azure Managed Redis |
| Config distribution | AppConfig / Parameter Store | Firestore + Pub/Sub config push | App Configuration |
| Analytics | Kinesis + Athena | Pub/Sub + BigQuery | Event Hubs + Data Explorer |

## Traps

- Fixed-window boundary bursts doubling the effective limit.
- GET-then-SET races instead of an atomic script.
- Failing closed on everything, turning a Redis blip into a full outage — or failing open on login.
- Limiting only by IP behind NAT (a university or mobile carrier shares one IP; you just blocked 10,000 legitimate users).
- Returning 429 without `Retry-After`, so well-behaved clients retry immediately and make it worse.
- Counting health checks and internal traffic against customer limits.

## Follow-ups, with answers

**How do clients know their quota?** The `X-RateLimit-*` headers on every response, plus a docs page; remaining is approximate under local-bucket mode and I would say so.

**One customer legitimately needs 10x the standard limit?** Per-key rule override in config, plus sub-bucketing their hot key; pricing tier maps to rule templates, not code changes.

**How do you test a new rule safely?** `log_only` mode first: evaluate and emit would-have-rejected events for a week, compare against expectations, then enforce.

**DDoS at 10x normal volume?** The limiter protects upstreams but the gateway itself needs edge absorption — CDN/WAF rate rules and anycast; application-layer limiting is not a DDoS defence.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: counters are cheap, exactness is not

The baseline is $50{,}000$ requests/s at peak, about $5$ million live counters, and roughly $500$ MB of counter state. At $3\times$ traffic the gateway must judge $150{,}000$ requests/s; at $10\times$, $500{,}000$/s. If the active-key population grows in proportion, state rises to $15$ million counters ($1.5$ GB) and then $50$ million ($5$ GB), still shardable. The harder question is how many checks must be exact. Suppose strict rules cover $20\%$ of requests. Redis then executes $10{,}000$ Lua checks/s now, $30{,}000$/s at $3\times$, and $100{,}000$/s at $10\times$. If a security review makes every rule strict, those figures become $50{,}000$, $150{,}000$, and $500{,}000$ atomic operations/s, with hot API keys no longer spreading evenly across shards.

Local buckets change the error term rather than abolishing cost. With $N$ gateway nodes syncing every $\Delta t$ seconds, a client bursting at rate $r$ can overshoot by approximately

$$
E_{\text{overshoot}} \approx N \cdot r \cdot \Delta t
$$

For $20$ nodes, a $100$-request/s client, and $\Delta t=0.1$ s, the bound is about $200$ extra admissions before nodes converge — tolerable against $1{,}000$/minute, unacceptable against ten login attempts in five minutes. Scaling to $200$ nodes at $10\times$ makes that same bound roughly $2{,}000$ unless sync intervals shrink or per-node sub-limits are assigned. Latency also tightens: the $2$ ms p99 budget leaves little room for a cross-AZ Redis hop plus TLS and queueing. What breaks first is therefore not memory but a hot strict key or tail latency in the Lua path; next comes over-admission from an enlarged local fleet. Sub-bucketing giant customers and keeping auth rules exact are the pressure valves.

### Drill: one enterprise key melts its shard

Simulate a partner retry storm that sends $30{,}000$ requests/s under a single API key while normal traffic continues. Alerts fire when that key exceeds five times its seven-day peak for three minutes, Redis Lua p99 crosses $2$ ms, shard CPU passes $75\%$, or the global $429$ rate doubles without a matching rise in distinct keys. The incident lead first enables pre-created sub-buckets for the key, splitting its allowance across eight counters, and asks the partner-success owner to contact the customer with the request IDs and retry guidance. If shard latency still climbs, ordinary API rules for that tenant fall back to local buckets with a conservative per-node allowance, while login and password-reset checks stay on Redis and fail closed. A temporary concurrency cap prevents retries from occupying upstream workers. Recovery is staged: remove the concurrency cap after fifteen minutes below thresholds, merge sub-bucket accounting in analytics, and only then restore the single exact counter. Any period of local fallback is reported as approximate enforcement, never silently treated as exact.

### Rolling out a stricter login rule

Security engineering owns the threat model, the API PM owns developer impact, the SRE lead owns enforcement switches, and Support owns macros for locked-out users. The rule begins in `log_only` for two weeks, segmented by account age, ASN, and geography so shared carrier NATs are visible before anyone is blocked. Next it enforces for $1\%$ of accounts, then $10\%$, $50\%$, and $100\%$, with at least one full weekday peak at each step. Success means credential-stuffing successes fall, legitimate login completion drops by no more than $0.2$ percentage points, and limiter-added p99 stays under $2$ ms. Abort to log-only if false-positive appeals exceed the pre-agreed daily threshold, challenge completion collapses, or fail-closed responses appear outside the auth surface. Rollback is a config version change, not a deploy, and the previous rule remains available for instant restoration.

Cost is mostly gateway CPU and Redis operations, so the finance view should be cost per million admitted requests separated by strict and local checks. If strict coverage expands for security reasons, that unit cost will rise deliberately; the review should approve the security benefit explicitly rather than discovering it as an unexplained infrastructure increase.

### Sources

- [Stripe: Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
- [Google Cloud: Rate-limiting strategies and techniques](https://cloud.google.com/architecture/rate-limiting-strategies-techniques)

## Rubric and closing

Rubric: requirements incl. fail-open/closed split (20), capacity and latency maths (15), algorithm comparison (25), atomicity and distribution (20), abuse layering (10), operability — config, log-only mode, headers (10).

Closing: "I embed the check in the gateway: token buckets for API keys so legitimate bursts pass, sliding counters for IPs, exact sliding logs for the small login limits. Strict rules run as one atomic Lua script in a Redis cluster sharded by key; loose rules use local buckets synced asynchronously, trading ±5% accuracy for an order of magnitude less Redis traffic. The limiter fails open for normal traffic and closed for auth, every 429 carries Retry-After, and new rules ship in log-only mode first.
