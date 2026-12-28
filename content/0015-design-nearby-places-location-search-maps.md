---
title: Design Nearby Places / Location Search (Maps)
group: Core System Design
order: 15
---
# Design Nearby Places / Location Search (Maps)

> All scale figures are hypothetical teaching numbers.

## Requirements

Given user location, find nearby places (restaurants, ATMs, fuel) filtered by category, open-now, rating, price; ranked by distance blended with quality/relevance; support text search ("pizza near me", "pharmacy open now"), place details, and map viewport queries (places within visible bounds). Location updates from mobile clients for "nearby" freshness. Out of scope: turn-by-turn navigation/routing, live traffic, street imagery.

Targets: nearby query p95 < 150 ms, results fresh for open/closed status and closures, privacy: precise user location used transiently, not stored as history by default.

## Capacity estimation, step by step

Assume 200M places worldwide, 500M nearby queries/day ≈ 5,800/s average, 30,000/s peak. Each query searches radius 1–5 km in dense cities (thousands of candidates) or 25 km rural (few candidates) — adaptive radius to return ~50–200 candidates before ranking. Place record ~1 KB structured + photos on CDN: 200M × 1 KB = 200 GB index data; geospatial index with category/rating fields maybe 1–2 TB across shards — RAM-resident per region is feasible when sharded by geography.

Updates: place data changes (hours, closures, new places) ~10M/day from feeds, owners, user edits — indexing pipeline must apply within minutes for closures, hours for enrichment. User location pings: only on query/app-open, not continuous tracking — 500M/day transient, no storage.

Ranking features per place (rating, review count, popularity by time-of-day) precomputed in index; personalisation light (cuisine affinity) to keep latency.

## API and data model

```http
GET /v1/nearby?lat&lng&radius_m&category=restaurant&open_now=true&limit=20
GET /v1/search?q=pizza&lat&lng&limit=20
GET /v1/places/{id} -> details, hours, photos, reviews summary
GET /v1/viewport?bbox=...&category=...&zoom=15
```

```text
Place: {id, name, category_ids, lat, lng, geohash, rating, review_count,
        price_level, hours (weekly + exceptions, timezone), status, popularity[24]}
Index: geospatial grid/geohash cells -> place ids; inverted index for name/category text
```

Hours stored as structured weekly intervals + holiday exceptions + place timezone; open-now computed at query time in place-local time — never store a boolean that goes stale.

## Diagram

```text
Place feeds/edits -> ingestion (validate, dedupe, geocode)
  -> place DB (source of truth) -> index builders -> geo shards
Query -> cells covering radius -> fan out to shard(s)
  -> filter (category, open-now, distance) -> rank -> top 20
Popular (cell, category) results cached briefly
```

## Architecture

```text
Place feeds/owner edits/user reports -> ingestion: validate, dedupe, geocode
   -> place DB (source of truth) -> index builders -> geo/text index shards by region
Query -> API -> determine cells covering radius -> fan out to shard(s)
      -> candidate filter (category, open-now, distance) -> rank -> hydrate top 20
      -> cache popular (cell, category) results briefly
```

Shard by geography (geohash prefix / S2 cell region): a query touches 1–few shards; border queries fan out to neighbours and merge. Replicas per region serve local traffic; index updates stream via CDC with versioned snapshots for rebuilds.

## Deep dives

**Geospatial indexing.** Options: geohash grid (prefix = cell; neighbours need 8 surrounding cells; cell size fixed per precision — choose precision by radius, e.g. geohash-6 ≈ 1.2×0.6 km), S2 cells (hierarchical, better covering of circles), quadtree (adaptive to density), or R-tree/PostGIS (exact, but harder to shard at 30k QPS). Practical answer: S2/geohash cells in a search engine (Elasticsearch geo_point / OpenSearch) or custom in-memory index; candidates from covering cells, exact haversine distance filter after. Dense city centre cell may hold 50k places — subdivide adaptively (quadtree behaviour) or pre-filter by category within cell lists sorted by popularity.

**Ranking.** Score = w1·distance_decay + w2·rating_quality (Bayesian average with review count, so 5.0 from 2 reviews loses to 4.6 from 2,000) + w3·popularity_now + w4·personal_affinity + text relevance for search queries. Distance decay is category-dependent: coffee 500 m matters, hospital 5 km fine. Open-now is a hard filter only if requested; otherwise closed places demoted, not hidden (user may plan ahead). Sponsored results labelled and slot-limited.

**Text + geo search.** "pizza" near location: inverted index over name/category/attributes intersected with geo cells; typo tolerance and synonyms (ATM/cash machine, petrol/gas). Autocomplete for place names shares the typeahead design with geo bias. Chain locations: many identical names — distance decides; deduplicate same place from multiple feeds by geo proximity + name similarity during ingestion, with merge audit trail.

**Freshness and trust.** Owner-verified data outranks scraped; user reports (closed, moved) need corroboration thresholds before suppressing a place (competitor sabotage is real). Temporary closures and holiday hours as exception intervals. Popularity from anonymised, aggregated visit signals with k-anonymity thresholds; never expose individual location trails.

**Viewport queries.** Map pan/zoom: query bounding box, return clustered pins at low zoom (precomputed cluster counts per cell/zoom), individual places at high zoom capped by importance. Cache by (tile, category, zoom) — map tiles are the natural cache key.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Search engine geo index (chosen) | Text+geo+facets, scale, ops maturity | Index size; ranking control limits |
| PostGIS single/cluster | Moderate scale, exact geometry | 30k QPS global sharding pain |
| Custom in-memory grid | Lowest latency, full control | Build/operate everything |
| Third-party Places API | MVP, coverage | Cost per query, data control, quotas |

## Scaling and failure handling

Hot city shard (festival, dense metro): read replicas + result caching by cell/category; queries are read-only and cache-friendly (60 s TTL, open-now boundary effects minor). Index update lag: closures delayed minutes — acceptable with report fast-path for safety-critical categories. Region failure: queries route to neighbouring region replicas with slightly staler index. Bad ingestion batch: index snapshots versioned, rollback to previous; place DB untouched.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Geo/text index | OpenSearch | Agent Search (formerly Vertex AI Search) / Elastic on GKE | Azure AI Search |
| Place DB | Aurora PostgreSQL + PostGIS | AlloyDB/Spanner | Azure SQL/Cosmos DB |
| Cache | ElastiCache Redis | Memorystore | Azure Managed Redis |
| Ingestion stream | MSK/Kinesis | Pub/Sub/Dataflow | Event Hubs |
| Photos | S3 + CloudFront | Cloud Storage + CDN | Blob + Front Door |

## Traps

- Single geohash cell lookup missing places across the border.
- Storing open_now as a boolean.
- Rating sort without review-count shrinkage.
- Euclidean distance on lat/lng degrees.
- Storing precise user location history "just in case".
- Duplicate places from multiple feeds shown side by side.

## Follow-ups, with answers

**Radius with zero results (rural)?** Expand radius stepwise (1→5→25 km) until minimum results or max radius; tell user the expanded distance.

**"Open now" across timezone/DST?** Compute in place timezone with exception intervals; test DST transition nights explicitly.

**Personalised ranking without location history?** On-device affinity signals or coarse, consented, aggregated preferences; precise trail never leaves device by default.

**Live busy-ness ("usually busy at 7pm")?** Aggregated popularity histogram per place-hour with anonymity thresholds and smoothing for low-traffic places.

**Indoor/mall places?** Place hierarchy (mall → stores), floor metadata; geo cell contains parent, ranking surfaces both levels sensibly.

## Deep dive — sensitivity, failure drills and operating plan

### Query growth versus place growth

The design point is $500$ million nearby queries/day, $30{,}000$/s at peak, $200$ million places, roughly $200$ GB of structured place data and a $1$–$2$ TB geo/text index, with $10$ million place updates/day. Tripling queries gives $90{,}000$/s at peak. Because results cache by cell and category for about $60$ s, origin load depends on geographic concentration: a festival district can miss cache constantly as users move across cells, while suburban queries repeat. Ranking CPU is the first pressure point when dense cells return thousands of candidates and open-now, category and distance filters run before the top $20$ are chosen. Pre-filtering by category within subdivided cells matters more than adding generic search nodes.

At $10\times$ queries, peak reaches $300{,}000$/s and location-bearing requests reach $5$ billion/day, which makes privacy architecture a capacity issue too: transient location must not accidentally land in logs, traces or analytics at that volume. If places also grew tenfold to $2$ billion, structured data alone would be

$$
2\times10^{9}\times1\ \mathrm{KB}=2\ \mathrm{TB},\qquad
\text{index}\approx10\text{--}20\ \mathrm{TB}
$$

before replicas, and updates at $100$ million/day would average about $1{,}160$/s. That is shardable, but duplicate detection across feeds becomes the bottleneck: comparing each new place against nearby same-name candidates is cheap in a village and expensive in a mall district. What breaks first is result quality under stale or duplicated data, not raw QPS. A fast answer naming a closed pharmacy, twice, at the wrong entrance, fails the product even at $100$ ms.

### Drill: a feed moves every pharmacy in one city

Inject a supplier batch that shifts pharmacy coordinates by roughly $2$ km and marks many as permanently closed. Detection uses per-feed, per-city invariants: median coordinate movement above $200$ m, closure rate ten times the trailing baseline, and user-report rate rising for places the feed touched. Ingestion freezes that feed and rolls the index back to the previous versioned snapshot for the affected region; the place database keeps the suspect records quarantined rather than overwriting verified data. Search continues on the older index, with owner-verified hours still applied through the fast path. Data-quality operations samples affected businesses, the feed owner replays a corrected batch into shadow, and promotion requires coordinate-shift and closure distributions back inside normal bands plus spot checks against owner data. Safety-critical categories get human review before republication, because a wrong ATM is annoying and a wrong emergency pharmacy is worse.

### Rebuilding the index on finer cells

Geo-search engineering owns cell subdivision; data platform owns snapshot builds; ranking owns relevance evaluation; privacy review owns location-logging checks. Build the finer-cell index as a shadow snapshot, replay sampled production queries without storing precise locations, and compare candidate recall, border misses, p95 latency and top-$20$ overlap against the live index. Then serve one low-risk region, followed by one dense metro. Success requires p95 under $150$ ms, no increase in zero-result rural queries after radius expansion, and open-now correctness across timezone and daylight-saving tests. Abort if dense-cell candidate counts raise tail latency, if viewport clustering flickers between zooms, or if cache hit ratio falls enough to raise origin cost per $1{,}000$ queries by more than $15\%$. Rollback is a snapshot pointer change, rehearsed before the first region moves.

### Ranking explanations users can act on

When a nearer place ranks below a farther one, the interface should be able to say why in ordinary language: open now, higher rated, usually less busy, or matches the cuisine searched. That explanation is also a debugging tool for ranking changes, because a result nobody can justify is often a stale hours record or duplicated listing wearing a good score. Log the top contributing factors for sampled queries, without precise user location, so relevance regressions can be reproduced. Sponsored placement must remain labelled even when it also happens to be the best organic answer.

### Sources

- [S2 Geometry documentation, cell hierarchy](http://s2geometry.io/devguide/s2cell_hierarchy.html)
- [Elasticsearch documentation, geo queries](https://www.elastic.co/guide/en/elasticsearch/reference/current/geo-queries.html)

## Rubric and closing

Rubric: requirements/privacy (15), capacity/index-size maths (15), geo indexing and border handling (25), ranking incl. Bayesian rating/open-now (20), ingestion dedupe/freshness (15), caching/failure (10).

Closing: "Places live in a geo-sharded index keyed by S2/geohash cells; a query covers the radius with cells, filters exactly by haversine distance, category and open-now computed in place-local time, then ranks by distance decay, Bayesian rating and current popularity. Ingestion dedupes the same place across feeds and requires corroboration before user reports suppress a business. Results cache by cell and category, viewport queries cluster by zoom, and user location is used transiently — the system knows where places are, not where you have been."
