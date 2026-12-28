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

## Deep dive — sensitivity, failure drills and operating plan

### What moves first when redirects multiply

Start from the stated peak of $20{,}000$ redirects/s, roughly $200$ creates/s, $6$ billion links retained over five years, and $3$ TB of link rows. Tripling click volume gives $60{,}000$/s; a tenfold jump gives $200{,}000$/s. Creation need not follow clicks, but if both grow together it reaches only $600$/s and then $2{,}000$/s, still modest for hash-sharded writes. Retention is less forgiving: five-year storage becomes about $9$ TB at $3\times$ creation and $30$ TB at $10\times$, before replicas and indexes beyond the allowance already included. Code exhaustion is not the constraint. Occupancy rises from $6/3500 \approx 0.17\%$ to roughly $0.51\%$ and $1.7\%$ of the $62^7$ space, so random-code retries remain rare; abuse teams burning aliases will matter sooner than mathematics.

The sensitive variable is cache effectiveness. If edge plus Redis together absorb $98\%$ of clicks, origin lookups are $400$/s today, $1{,}200$/s at $3\times$, and $4{,}000$/s at $10\times$:

$$
R_{\text{origin}} = R_{\text{peak}}(1-h), \qquad 200{,}000(1-0.98)=4{,}000\ \text{lookups/s}
$$

Let $h$ slip to $0.90$ during a long-tail campaign and that same $10\times$ peak sends $20{,}000$ lookups/s to replicas — the entire present-day redirect load, but concentrated on colder codes. Click telemetry scales similarly: at an assumed $200$ bytes per event, peak Kafka ingress grows from $4$ MB/s to $12$ MB/s and $40$ MB/s. Therefore the first break is likely a hot-code or negative-lookup surge overwhelming one Redis shard or replica, followed by analytics lag; the stateless redirect tier is comparatively easy to clone. I would pre-split celebrity codes across edge rules, keep negative-cache TTLs short but nonzero, and sample click events before ever queueing redirects behind statistics.

### Drill: a disabled phishing link keeps resolving

Inject a test code, warm it in every region, disable it, then deliberately delay the purge message to one region. Detection is specific: any $302$ for that code more than $60$ seconds after disablement pages Trust and Safety and the on-call SRE; purge acknowledgement below $99.9\%$ of edge locations within five minutes, a sudden rise in $404$ responses, or redirect p99 above $50$ ms for ten minutes opens the incident bridge. The first mitigation is an edge deny rule for the exact code, which overrides cached mappings while engineers replay purge events and compare each region's invalidation offset. If the deny rule cannot propagate, shorten that distribution's TTL to $30$ seconds and route its hostname through the redirect service, accepting extra origin load to regain control. Rollback means removing the emergency rule only after synthetic checks from all regions return $410$ for fifteen consecutive minutes; the code stays tombstoned permanently. A post-drill action is to alert on disabled-code $302$s as a correctness signal, not merely on aggregate error rate.

### Shipping a new region without breaking printed links

The PM owns the launch criteria and customer communications, the SRE lead owns traffic shifting, a backend lead owns replica consistency, Trust and Safety owns blocklist parity, and the data lead owns click-event completeness. We would backfill links, run the region in shadow against sampled production codes, then send $1\%$, $10\%$, $50\%$, and finally all regional traffic over separate observation windows. Promotion requires redirect p99 below $50$ ms, cache-hit ratio within two points of the mature region, disablement visible within $60$ seconds, and click counts reconciling within $0.1\%$ daily. Abort and return DNS weight to the old region if $5xx$ responses exceed $0.1\%$ for ten minutes, replica lag exceeds $30$ seconds, or any disabled test code resolves. Because codes are global rather than region-owned, rollback changes routing only; no link needs rewriting.

Cost follows the same split: redirect compute and edge egress dominate, while creation and storage are comparatively predictable line items. I would therefore budget by cost per million redirects, alert when cache-hit ratio makes that unit cost rise faster than traffic, and negotiate edge pricing only after measuring how many requests actually leave the edge.

### Sources

- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Google Safe Browsing](https://developers.google.com/safe-browsing)

## Rubric and closing

Rubric: requirements and 301/302 reasoning (20), capacity maths (20), code generation and collision handling (20), redirect path caching and hot keys (20), abuse and revocation (10), analytics pipeline (10).

Closing: "Reads outnumber writes 100:1, so I built a read-optimised system: random 7-character Base62 codes in a hash-sharded store, 302 redirects served from edge and Redis caches at 20k/s peak with the database seeing only misses, and click analytics pushed async through Kafka so counting never slows a redirect. The two decisions I would defend hardest are 302 over 301 — it keeps revocation and analytics — and never incrementing a counter synchronously.
