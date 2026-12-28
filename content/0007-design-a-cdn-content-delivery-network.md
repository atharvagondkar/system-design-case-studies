---
title: Design a CDN (Content Delivery Network)
group: Core System Design
order: 7
---
# Design a CDN (Content Delivery Network)

> Hypothetical teaching numbers throughout.

## Requirements

Serve static and cacheable dynamic content (images, JS/CSS, video segments, API GETs) from edge locations near users: cache hit ratio > 90% for static assets, time-to-first-byte p95 < 50 ms for cache hits, instant purge (single URL < 5 s globally), TLS everywhere with customer certificates, origin shielding so a viral asset does not stampede the origin, and per-customer traffic analytics. Support cache rules by path/header/cookie, signed URLs for private content, and HTTP/2+3.

Out of scope: being the origin's compute platform (edge functions are an add-on, mentioned briefly), and caching truly personalised responses — those pass through with connection optimisation only.

## Capacity estimation, step by step

Assume a mid-size CDN: 10 Tbps peak egress, 2M requests/s at edge. Average object served 500 KB (video segments and images dominate bytes; small assets dominate request count). Origin offload at 95% byte hit ratio means origin egress is 0.5 Tbps — still large, which is why a mid-tier shield cache layer exists between edge and origin.

Edge storage: catalogue of cacheable objects maybe 100 PB logically, but the working set is what matters: if the hottest 1% of objects take 90% of requests, each PoP needs only its regional hot set — order 10–100 TB of NVMe per large PoP, with RAM for the hottest small objects and metadata. Cache admission policy decides what earns disk: caching a 2 GB video requested once evicts thousands of useful images, so admit on second request (or use TinyLFU-style frequency sketch) for large objects.

Request routing maths: DNS-based steering with TTL 30–60 s reacts slowly to PoP failure; anycast reacts in seconds but gives less control. Most large CDNs blend: anycast to a nearby PoP, then internal load balancing across servers by consistent hashing on URL so the same object lands on the same server (maximising hit ratio) — hashing by URL across, say, 100 servers/PoP means each server's cache holds a distinct slice, multiplying effective PoP capacity ~100x versus every server caching everything.

## API and data model

```http
PUT  /v1/distributions {origin, cache_rules:[{path:"/img/*", ttl:86400, vary:["Accept"]}],
                        signed_url_key, tls_cert}
POST /v1/purge {urls:[...]}  or  {tags:["product-123"]}
GET  /v1/analytics?distribution&from&to -> bytes, requests, hit_ratio, status mix
```

```text
Object metadata (per edge server): key=hash(host,path,vary-headers), ttl, etag,
  size, last_access, popularity sketch counters; body on NVMe, index in RAM
Config: distributions, origins, rules -- replicated to all PoPs, versioned
Purge stream: pub/sub fan-out of invalidations with per-PoP acknowledgement
```

## Diagram

```text
User -> DNS/anycast -> nearest PoP edge (hash by URL)
  hit -> serve RAM/NVMe
  miss -> request coalescing -> regional shield cache -> origin
Origin reply cached per Cache-Control; stale-while-revalidate
Control plane -> config/certs/purge fan-out;  logs -> analytics
```

## Architecture

```text
User --DNS/anycast--> nearest PoP --> edge server (hash by URL)
   hit  -> serve from RAM/NVMe
   miss -> request coalescing (one fetch per object) -> regional shield cache
        -> miss -> origin (persistent connections, HTTP/2)
Origin response cached per Cache-Control / rules; stale-while-revalidate
Control plane: config + certs + purge fan-out to PoPs; logs --> analytics pipeline
```

Request coalescing (collapsing) is essential: 10,000 simultaneous misses for one viral object become one origin fetch, the rest wait or serve stale. Stale-while-revalidate and stale-if-error let the edge serve slightly old content while refreshing or while the origin is down — availability over freshness for cacheable content.

## Deep dives

**Cache key design.** Key = host + path + selected query params + selected `Vary` headers. Getting this wrong in either direction hurts: including tracking params (`utm_*`) fragments the cache and destroys hit ratio; excluding a header that changes content (language, encoding, device class) serves wrong variants. Default: strip known tracking params, normalise encoding to a few buckets (br/gzip/identity), and make cookie presence bypass cache unless rules say otherwise.

**Eviction and admission.** LRU is scan-vulnerable (one crawl of unique URLs flushes the cache). Segmented LRU or TinyLFU admission (admit only if the new object's estimated frequency beats the eviction victim's) protects hot content.

**Purge and consistency.** Purge by URL and by surrogate tag (all objects tagged `product-123`). Fan-out via persistent pub/sub to every PoP with ack tracking; target < 5 s. But purge is inherently racy — an in-flight origin fetch can re-cache the old object after purge — so objects carry a version/generation and fetches started before the purge generation are discarded.

**TLS and protocols.** Terminate TLS at edge with session resumption and OCSP stapling; HTTP/3 (QUIC) cuts connection setup for mobile. Origin connections are pooled, persistent, and optionally mTLS so origins accept traffic only from the CDN (preventing bypass). Signed URLs: HMAC over path+expiry with a customer key, validated at edge in microseconds; key rotation with overlapping validity windows.

**DDoS and abuse.** Edge absorbs volumetric attacks by scale; per-IP/per-ASN rate limits, bot signals, and origin shielding (origin only talks to shield IPs) protect the customer. A CDN that lets attackers reach the origin directly has failed its second job.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Buy CDN (CloudFront/Akamai/Cloudflare) | Almost always for a product company | Cost at extreme scale; niche routing needs |
| Build edge cache on cloud VMs | Learning, specific geography/compliance | Anycast, peering, DDoS capacity take years |
| Origin-only with big cache headers | Tiny audience, one region | Global latency, origin bandwidth cost |

## Scaling and failure handling

PoP failure: anycast withdraws routes, DNS health checks steer away, neighbouring PoPs absorb load with colder caches — origin sees a miss surge, mitigated by shield layer and stale-if-error. Origin failure: serve stale within grace window, then controlled 502s; never let retries from every PoP multiply into an origin DDoS (coalescing + backoff).

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| CDN | CloudFront | Cloud CDN / Media CDN | Azure Front Door / CDN |
| Origin storage | S3 | Cloud Storage | Blob Storage |
| Edge compute | Lambda@Edge / CloudFront Functions | Cloud Run / edge extensions | Front Door rules / Functions |
| Shield/origin LB | ALB + Global Accelerator | Global Load Balancing | Front Door origin groups |
| Analytics | CloudFront logs + Athena | Cloud Logging + BigQuery | Front Door logs + Data Explorer |

## Traps

- Caching private/authenticated responses; ignoring `Vary` or `Set-Cookie`.
- Cache key including session ids or tracking params — hit ratio near zero.
- No request coalescing: viral object = origin stampede.
- Long TTLs with no purge path when content must change now.
- Every edge server caching everything instead of hashing by URL.

## Follow-ups, with answers

**Hit ratio is 60%, how do you debug?** Segment by content type/path: check cache-key fragmentation (query params), TTLs too short, `Vary: *` or cookies bypassing, long-tail catalogue where admission policy matters. Byte hit ratio and request hit ratio tell different stories; report both.

**Dynamic API caching?** Short TTL (5–30 s) with stale-while-revalidate for read-heavy, non-personalised GETs; surrogate-key purge on writes. Personalised responses: pass through, but still gain TLS/connection optimisation and HTTP/3.

**Video delivery specifics?** Segmented formats (HLS/DASH): manifest short TTL, segments long TTL and immutable; byte-range caching; pre-positioning predicted-popular content in PoPs overnight.

**Cost optimisation?** Hit ratio is money: origin egress and request fees dominate. Tiered caching (shield), longer TTLs with purge, and compression (brotli) usually beat negotiating unit price.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: hit ratio is a multiplier on every other number

The reference CDN peaks at $10$ Tbps and $2$ million requests/s. With a $95\%$ byte hit ratio, origin egress is about $0.5$ Tbps. Triple demand and edge egress becomes $30$ Tbps with $6$ million requests/s; origin traffic rises to roughly $1.5$ Tbps if hit ratio holds. At $10\times$, the edge must serve $100$ Tbps and $20$ million requests/s, while the origin still supplies about $5$ Tbps. Those origin figures are optimistic because hit ratio often falls when growth comes from new regions, new content, or a viral long tail. If byte hit ratio drops from $95\%$ to $90\%$, origin share doubles at the same demand:

$$
B_{\text{origin}} = B_{\text{edge}}(1-h), \qquad 100\ \text{Tbps} \times 0.10 = 10\ \text{Tbps}
$$

Storage has a subtler curve. A logical catalogue of $100$ PB does not mean every PoP stores $100$ PB; each large PoP needs its regional hot set, estimated at $10$–$100$ TB of NVMe. Tripling users in existing regions mostly raises bandwidth and request rate, while entering new geographies adds PoPs whose caches start cold. Tenfold growth driven by video bitrate raises bytes without proportionally raising requests, stressing NICs and peering; growth driven by small API objects does the opposite, stressing request handling, TLS, and metadata lookups. What breaks first is therefore scenario-dependent: peering capacity for video, per-server request rate for small objects, and origin egress whenever admission policy lets one-hit wonders evict reusable content. Purge fan-out also grows with PoP count, so the five-second invalidation target needs acknowledgement tracking rather than hopeful broadcast.

### Drill: a PoP withdrawal creates a cold-cache stampede

Withdraw routes from a major PoP during peak and send its traffic to two neighbours whose caches lack the region's hot objects. Alarms trigger when neighbour hit ratio falls more than five percentage points in five minutes, origin egress exceeds $150\%$ of forecast, shield request coalescing queues grow, or cache-hit TTFB p95 passes $50$ ms. The network lead caps shifted traffic so neighbours do not collapse, while the CDN SRE lead enables stale-if-error and longer stale-while-revalidate windows for eligible content. Request coalescing is tightened so thousands of misses for one object still produce one shield fetch, and pre-warming pushes the top objects by regional popularity into receiving PoPs. Private or signed content is never served stale beyond its authorisation rules. If origin latency climbs, low-priority prefetch and analytics uploads are shed before customer traffic. Rollback re-announces the PoP gradually — $10\%$, $50\%$, then full weight — after its caches warm and error rates match peers. Success is measured by origin protection and user TTFB, not by how quickly the route returns.

### Opening a new PoP

The CDN PM owns customer commitments, the network engineering lead owns peering and capacity, the SRE lead owns traffic steering, Security owns certificate and signed-URL validation, and Support owns customer notices. The PoP first serves synthetic and internal traffic, then $1\%$ of nearby production requests, with cache pre-warming from regional popularity data. Promotion to $10\%$, $50\%$, and full weight requires hit ratio within three points of comparable PoPs, purge acknowledgement under five seconds, TTFB p95 below $50$ ms for hits, and no increase in origin egress per delivered byte. Abort withdraws steering weight if TLS errors rise, signed URLs fail validation, or the new site pulls disproportionate origin traffic because its cache is cold. Rollback is a routing change; customer origins and DNS names stay unchanged. The PoP graduates only after surviving a peak period and a deliberate neighbour-failure exercise.

Commercially, delivered-byte cost and origin-egress cost must be reviewed together, because a cheaper edge contract can be undone by poor hit ratio. I would forecast both under the $3\times$ and $10\times$ cases, including peering commitments, before promising customers a unit price that assumes today's cache behaviour.

### Sources

- [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [MDN: HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)

## Rubric and closing

Rubric: requirements incl. purge/hit-ratio targets (15), capacity and working-set maths (20), cache key/admission/eviction (25), coalescing, shield, stale semantics (20), TLS/signed URLs/security (10), failure behaviour (10).

Closing: "Route users by anycast to a nearby PoP, hash objects to servers within the PoP so cache capacity multiplies, and protect the origin with request coalescing plus a shield tier. The design lives or dies on the cache key — strip tracking params, respect Vary and private directives absolutely — and on admission policy, so one-hit wonders never evict hot content. Purge fans out in seconds with generation checks, stale-while-revalidate covers origin blips, and signed URLs plus origin lockdown keep private content private.
