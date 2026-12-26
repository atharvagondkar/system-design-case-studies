---
title: Design Web Search: Crawler + Index + Ranking
group: Core System Design
order: 25
---
# Design Web Search: Crawler + Index + Ranking

> All scale figures are hypothetical teaching numbers.

## Requirements

Crawl the public web, build an inverted index, answer queries with ranked results (title, snippet, URL) in < 500 ms, fresh enough that news pages appear in minutes and ordinary pages in days. Handle spam/SEO manipulation, duplicate content, language/region relevance, safe search. Out of scope: ads auction, AI answer generation (mention retrieval reuse), verticals (images/video as separate indexes).

Scale honesty: full web search is hyperscaler territory; design a credible mid-scale version (10B pages) and state what changes at 100B+.

## Capacity estimation, step by step

Assume index of 10B pages, average extracted text 10 KB → 100 TB raw text; inverted index with positions, compressed (delta + variable-byte) maybe 20–50 TB, sharded across thousands of nodes. Crawl: refresh 10B pages monthly average = 3,900 pages/s; prioritised recrawl (news/homepages hourly, deep pages quarterly) makes effective fetch ~20k pages/s × 50 KB average HTML = 1 GB/s ingress. Politeness limits per host (e.g. 1 req/s/host typical) mean crawl parallelism is bounded by host diversity, not bandwidth.

Queries: 1B/day ≈ 11,600/s average, 50k/s peak. Each query fans out to index shards (document-partitioned: every shard searched, top-k merged) — 1,000 shards × 50k queries = 50M shard-queries/s if naive. Hence tiering: head queries cached, index partitioned into tiers by page importance (top 1B pages answer most queries), early termination, and shard count per query limited by tier routing. This fan-out maths is the heart of search serving cost.

Index updates: newly crawled pages stream into delta indexes merged periodically (LSM-style segments), not rebuilt wholesale.

## API and data model

```http
GET /v1/search?q=...&lang=en&region=IN&cursor -> {results:[{url,title,snippet,score}], total_estimate}
```

```text
Inverted index: term -> posting list [(doc_id, tf, positions, fields)] compressed
Document store: doc_id -> url, title, text extract, crawl_ts, quality signals, lang
Link graph: doc -> outlinks; authority scores (PageRank-like) computed offline
Crawl frontier: URL priority queue by host politeness, importance, recrawl due
Signals: anchor text, click data (aggregated), freshness, spam scores
```

Doc ids assigned by tier/importance so posting lists for head terms can early-terminate on high-quality docs.

## Architecture

```text
Seed URLs + sitemaps -> crawl frontier (priority, politeness per host)
  -> fetchers (robots.txt obeyed) -> parse/extract, dedupe (content hash, canonical)
  -> link extraction -> frontier; document pipeline -> delta index segments
Offline: link graph authority, spam classification, index segment merges
Query: parse/understand -> cache -> fan out to index tiers/shards
  -> retrieve candidates -> rank (BM25 + authority + freshness + personalisation)
  -> snippet generation -> results page
```

## Diagram

```text
[Seeds/sitemaps] -> [Crawl frontier: priority + per-host politeness]
                          | robots.txt (RFC 9309)
                          v
                    [Fetchers] -> [Parse, canonicalise, SimHash dedupe]
                          |              | outlinks -> frontier
                          v              v
                    [Document store] -> [Delta index segments -> merges]
[Offline: link authority, spam scores] ------^
[Query] -> [Understand + head-query cache] -> [Tiered index shards]
        -> [BM25/block-max WAND top ~1k] -> [LTR re-rank] -> [Snippets]
```

## Deep dives

**Crawler.** Frontier scheduling balances importance (authority, traffic), freshness (change rate estimate per URL/host), and politeness (per-host rate, robots.txt, crawl-delay). Fetchers handle redirects, canonicalisation (URL normalisation, parameter stripping), near-duplicate detection (shingling/SimHash) so index is not flooded with copies. Trap avoidance: infinite URL spaces (calendars, faceted navigation), spider traps, huge files, slow hosts with timeouts. JavaScript rendering for important pages is expensive (headless browser ~seconds/page) — selective rendering queue by importance.

**Indexing.** Tokenisation per language (stemming, stopwords, CJK segmentation), fields (title, headings, body, anchor text) with separate posting statistics. Segments: small delta segments from fresh crawl, merged into larger tiers; deletions/tombstones for removed pages, legal removals fast-pathed. Compression: delta-encoded doc ids, variable-byte, block skipping (skip lists / block-max WAND) so ranking can skip posting blocks that cannot beat current top-k threshold.

**Ranking.** Stage 1 retrieval: BM25/TF-IDF over posting lists with WAND/block-max pruning → top ~1,000 candidates. Stage 2 re-rank: learning-to-rank model over features — term match quality, authority, freshness, language/region match, click signals (position-bias corrected), spam/quality scores, entity understanding. Query understanding: spell correction, synonym/expansion, intent classification (navigational vs informational), entity recognition. Personalisation light (location, language, history) with privacy controls.

**Spam and quality.** Link farms, cloaking (different content to crawler vs user), keyword stuffing, auto-generated content at scale. Defences: authority propagation with trust seeds, spam classifiers, manual actions, demoting sites with manipulative patterns; measure with human rater guidelines and query-set evaluation, not clicks alone. Freshness vs authority tension for news queries: query-dependent weighting (QDF — query deserves freshness) detected from search volume spikes.

**Serving economics.** Head-query result cache (top 1% queries = large share), tiered index (head tier on fast SSD/RAM, tail tier cheaper), early termination with quality bounds, result snippets generated from stored extracts. p99 latency governed by slowest shard — hedged requests, shard replicas, deadline-aware partial results.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Build crawler+index (chosen, mid-scale) | Control, niche/enterprise search | Web-scale cost vs incumbents |
| Search API (Bing/Google programmable) | Product search feature fast | Cost, ranking control, dependence |
| Open-source engine (OpenSearch) on own corpus | Enterprise/site search | Web crawl, spam, authority graph absent |
| Vertical search only | Depth in one domain | General web expectations |

## Scaling and failure handling

Index shard loss: replicas serve; partial results with deadline rather than timeout. Crawler host overload: politeness backoff, host-level circuit breakers. Index corruption: segments immutable, rebuild from document store. Spam wave: classifier updates + manual demotion lists pushed to ranking without reindex. Query spike (breaking event): cache absorbs head queries, tail shedding reduces candidates re-ranked.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Crawler fleet | EC2/EKS + SQS frontier | Compute Engine/GKE + Pub/Sub | VMs/AKS + Service Bus |
| Index serving | EC2 NVMe/OpenSearch | GKE/Compute Engine | AKS/VMs, Azure AI Search |
| Document store | S3 + DynamoDB | Cloud Storage + Bigtable | Blob + Cosmos DB |
| Offline compute | EMR/Spark | Dataproc/Dataflow | Databricks/Synapse |
| Query cache | ElastiCache + CloudFront | Memorystore + Cloud CDN | Azure Managed Redis + Front Door |

Protocol check: robots.txt handling follows the Robots Exclusion Protocol, IETF RFC 9309 (https://www.rfc-editor.org/info/rfc9309); note crawl-delay is a widely used extension, not part of that RFC.

## Traps

- Crawling without politeness/robots: IP bans, legal/ethical harm.
- Document-partitioned fan-out maths ignored until serving cost explodes.
- Ranking by term frequency alone; spam wins.
- No dedupe/canonicalisation: index full of copies.
- Click signals without position-bias correction entrenching incumbents.
- Rebuilding whole index for freshness instead of delta segments.

## Follow-ups, with answers

**News freshness in minutes?** Priority crawl queue from sitemaps/feeds, delta index in near real time, QDF ranking boost; separate news vertical index.

**Site owner removal request?** Removal fast-path: tombstone doc, purge caches, block recrawl via robots/verification; legal removals geo-scoped where required.

**Multilingual ranking?** Language detection per doc/query, per-language tokenisation and indexes or language field filtering, cross-language only when intent suggests.

**AI answers over index?** Retrieval layer supplies cited passages; ranking quality and freshness directly bound answer quality; generation is downstream.

**Measure ranking quality?** Human rater sets, interleaving, A/B with guardrails; offline NDCG on judged queries plus online success metrics.

## Rubric and closing

Rubric: requirements/scale honesty (15), crawl/index/query capacity maths (25), crawler politeness/dedupe (15), index segments/compression/pruning (20), ranking/spam/freshness (20), serving failure economics (5).

Closing: "A polite, priority-driven crawler feeds delta index segments; documents are deduped, canonicalised and scored for authority and spam offline. Queries fan out to a tiered, document-partitioned index with block-max pruning, BM25 retrieval, and a learning-to-rank re-ranker blending relevance, authority and freshness. Head queries cache, deadlines bound shard tail latency, and legal removals fast-path past normal indexing. At ten billion pages this is buildable; at a hundred billion the serving fan-out maths, not the crawler, decides the budget."
