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

## Rubric and closing

Rubric: requirements incl. fail-open/closed split (20), capacity and latency maths (15), algorithm comparison (25), atomicity and distribution (20), abuse layering (10), operability — config, log-only mode, headers (10).

Closing: "I embed the check in the gateway: token buckets for API keys so legitimate bursts pass, sliding counters for IPs, exact sliding logs for the small login limits. Strict rules run as one atomic Lua script in a Redis cluster sharded by key; loose rules use local buckets synced asynchronously, trading ±5% accuracy for an order of magnitude less Redis traffic. The limiter fails open for normal traffic and closed for auth, every 429 carries Retry-After, and new rules ship in log-only mode first.
