---
title: Design a URL Shortener (TinyURL / bit.ly)
group: Core System Design
order: 1
---
# Design a URL Shortener (TinyURL / bit.ly)

> Hypothetical teaching numbers throughout.

## Requirements — decisions I would lock first

Functional: create a short code for a long URL (optional custom alias, optional expiry), redirect `GET /{code}` to the destination, disable/delete a link, and report click counts by day, country and referrer. Out of scope: link-in-bio pages, QR generation (a pure client-side rendering of the code), and editing a destination after creation — allowing edits turns every shared link into a bait-and-switch risk, so a changed destination means a new code.

Non-functional targets: redirect p99 under 50 ms server-side, 99.99% redirect availability (a dead shortener breaks other people's printed material), creation p99 under 200 ms, and codes must never collide or be reissued after deletion. Reads dominate writes by roughly 100:1, so I optimise the redirect path ruthlessly and let creation be comparatively slow.

## Capacity estimation, step by step

Assume 100M new links/month and 10B redirects/month. A month is about 2.6M seconds. Creation: 100M / 2.6M ≈ 38/s average; with a 5x peak factor, ~200 creates/s — trivial for one database primary. Redirects: 10B / 2.6M ≈ 3,850/s average, ~20,000/s peak. That peak, not creation, sizes the system.

Storage: keep links 5 years → 100M × 60 = 6B rows. A row (code 7 B, long URL ~200 B average, owner id, timestamps, expiry, flags) is ~500 B with index overhead → 6B × 500 B = 3 TB.

Code space: Base62 (a–z, A–Z, 0–9) with 7 characters gives 62^7 ≈ 3.5 trillion codes; 6B used is 0.17% occupancy, so random codes almost never collide and are unguessable enough that enumeration is uneconomic. Six characters (56B) would still work but leaves less headroom for reserved words and abuse-driven burning of codes.

Cache sizing: click traffic follows a power law; assume the hottest 1% of codes take 80% of redirects. Caching 10M hot mappings at ~300 B each is 3 GB — one Redis node holds it, replicated per region.

## API and data model

```http
POST /v1/links        {long_url, custom_alias?, expires_at?}  -> 201 {code, short_url}
GET  /{code}          -> 302 Location: <long_url>   (404 unknown, 410 expired/disabled)
DELETE /v1/links/{code} -> 204
GET  /v1/links/{code}/stats?from&to -> [{day, clicks, uniques, top_referrers}]
```

```sql
links(code VARCHAR(16) PRIMARY KEY, long_url TEXT, owner_id BIGINT,
      created_at TIMESTAMPTZ, expires_at TIMESTAMPTZ, disabled BOOLEAN)
click_events(code, ts, country, referrer_host, ua_class)  -- append-only, in analytics store
```

Creation is idempotent via an `Idempotency-Key` header so a retried POST does not mint two codes for one intent; note I deliberately do not dedupe by long URL, because two users shortening the same URL need separate codes for separate analytics and revocation.

## Diagram

```text
Creator -> API -> code gen (random Base62) -> links DB (hash shards)
Clicker -> CDN edge -> redirect svc -> Redis hot codes -> DB replica
                              | 302 to browser (miss backfills caches)
                              +-> async click event -> Kafka -> stats
Abuse scanner -> blocklist check -> disable flag -> cache purge
```

## Architecture

```text
Creator --POST--> API service --> code generator (random Base62 / counter+scramble)
                              --> links DB (sharded by hash(code))
Clicker --GET /{code}--> CDN/edge cache --miss--> redirect service
                              --> Redis (hot codes) --miss--> links DB replica
                              --> 302 to browser
Redirect service --async click event--> Kafka --> aggregator --> stats store
Abuse scanner --async--> checks long_url vs blocklists --> disable flag
```

The redirect service is stateless and deployed in every region close to clickers; it checks edge cache, then regional Redis, then a regional read replica. A cache miss that finds the row backfills both caches with a TTL (e.g. 24 h, jittered). Negative results (unknown code) are cached briefly (60 s) to blunt enumeration scans.

## Deep dives

**Code generation.** Three options. (1) Random 7-char Base62 with insert-and-retry on the rare primary-key conflict: simple, unguessable, but each create needs a uniqueness check against the shard owning that code — fine at 200/s. (2) A global counter encoded in Base62: no collisions ever, but codes are sequential and enumerable (competitors can count your volume; users can guess neighbours), so scramble the counter with a Feistel network or XOR with a secret before encoding. Counter ranges are pre-allocated to each API node in blocks of 10,000 so there is no per-request coordination. (3) Hash of the long URL truncated: deterministic, but the same URL from two users collides semantically and a changed expiry cannot be represented.

**301 vs 302.** A 301 (permanent) lets browsers and proxies cache forever — fastest, but you lose click analytics and can never disable or retarget the link. A 302 (or 307) forces every click through you: analytics and revocation work, at the cost of serving every redirect.

**Abuse.** A shortener is a phishing laundromat. Creation-time checks: URL parse and scheme allowlist (http/https only — block `javascript:`/`data:`), domain reputation and Safe-Browsing-style blocklist lookup, per-account and per-IP creation rate limits, and reserved-alias list. Post-creation, an async crawler re-checks destinations because a benign URL can be swapped to malware later; disabling sets the flag, purges caches via pub/sub invalidation, and returns 410.

**Hot codes.** One viral link can take 100k clicks/s alone. Edge caching absorbs most; the origin sees only cache-fill traffic.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Single Postgres + Redis cache | < ~5k redirects/s, small team | Multi-region latency, 6B-row growth |
| Sharded KV (Dynamo/Cassandra) by code | Huge write scale, simple access pattern | Ad-hoc queries (owner's links need a secondary index) |
| Edge-only (CDN KV, e.g. Workers KV) | Redirect latency is the whole product | Propagation delay on disable; analytics still needs a pipeline |

## Scaling and failure handling

At 10x redirects (200k/s peak) the design holds: add redirect replicas and edge cache hit-rate does the work; the DB sees only misses. At 100x creation, switch to block-allocated scrambled counters and shard writes.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Redirect/API compute | ALB + ECS Fargate / Lambda@Edge | Cloud Run + Global LB | Container Apps + Front Door |
| Edge cache | CloudFront | Cloud CDN | Azure Front Door cache |
| Hot-code cache | ElastiCache Redis | Memorystore Redis | Azure Managed Redis |
| Links store | Aurora PostgreSQL (sharded) / DynamoDB | Cloud SQL / Spanner / Bigtable | Azure SQL / Cosmos DB |

## Traps

- Using an auto-increment id directly as the code — enumerable, leaks volume.
- Synchronous click counting on the redirect path.
- 301 redirects, then discovering you cannot revoke a phishing link.
- No negative caching, so a bot scanning random codes hammers the DB.

## Follow-ups, with answers

**How do you guarantee uniqueness across regions?** Random codes checked against the owning shard's primary key, or pre-allocated counter blocks per region with disjoint ranges; never "check then insert" without a unique constraint — the constraint is the guarantee, the check is an optimisation.

**A celebrity posts a link; 500k clicks in a minute. What breaks?** Nothing at origin if edge-cached; if uncached, Redis hot key and the stats counter. Mitigate with edge TTL even for tracked links (sample analytics), key sharding, and Kafka-based counting.

**GDPR erasure of a user's links?** Delete rows, purge caches, tombstone codes so they are never reissued, and drop click events by owner mapping in the analytics store within the retention window.

## Rubric and closing

Rubric: requirements and 301/302 reasoning (20), capacity maths (20), code generation and collision handling (20), redirect path caching and hot keys (20), abuse and revocation (10), analytics pipeline (10).

Closing: "Reads outnumber writes 100:1, so I built a read-optimised system: random 7-character Base62 codes in a hash-sharded store, 302 redirects served from edge and Redis caches at 20k/s peak with the database seeing only misses, and click analytics pushed async through Kafka so counting never slows a redirect. The two decisions I would defend hardest are 302 over 301 — it keeps revocation and analytics — and never incrementing a counter synchronously.
