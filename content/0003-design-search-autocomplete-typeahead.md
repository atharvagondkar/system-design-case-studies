---
title: Design Search Autocomplete (Typeahead)
group: Core System Design
order: 3
---
# Design Search Autocomplete (Typeahead)

> Hypothetical teaching numbers throughout.

## Requirements — decisions I would lock first

As a user types, after each keystroke (debounced ~50–100 ms, minimum 2–3 characters) return up to 10 completions ranked by popularity, personalised lightly (user's own past searches first), with typo tolerance for the last word. Freshness: trending queries (a breaking news term) should appear within ~5 minutes; the long-tail corpus can refresh daily.

Out of scope: full search results, spell-correction of the submitted query, and voice input. Safety is in scope: completions must never suggest disallowed content, and a single user's private or rare query must never leak into another user's suggestions — that forces an aggregation threshold before a query enters the shared corpus.

## Capacity estimation, step by step

Assume 1B searches/day. Each search generates on average 4 prefix requests (typed characters after debounce and client-side caching of earlier prefixes). That is 4B autocomplete requests/day = 4B / 86,400 ≈ 46,000/s average, ~150,000/s peak.

Corpus: distinct queries worth suggesting maybe 200M phrases after filtering (frequency ≥ threshold, e.g. ≥ 50 searches/day from distinct users). Storing each phrase (~30 B) with its top-10 completions precomputed per prefix is the key move: distinct prefixes of length 2–10 across 200M phrases might be ~500M, each holding 10 pointers — too much for RAM naively (500M × 10 × 8 B = 40 GB of pointers alone, before strings). Restrict precomputation to prefixes up to length ~6–8 and use a trie with top-k stored only at nodes near the root, falling back to subtree search for longer prefixes where branching is small.

Update volume: query logs stream in at 1B/day ≈ 12,000/s; aggregating counts per query in a streaming job is cheap. Rebuilding the trie from aggregated counts is a batch job over 200M phrases — minutes to an hour on a modest cluster, done daily, with a small streaming overlay for trending terms.

## API and data model

```http
GET /v1/suggest?q=wea&lang=en&region=IN&limit=10
-> {suggestions: [{text: "weather today", score: 0.93, type: "query"}, ...]}
```

```text
Trie node: children map, top_k: [(phrase_id, score)] (only depth <= 8)
Phrase table: phrase_id -> text, global_count, last_seen, category flags
User history: user_id -> recent queries (separate store, merged at request time)
Trending overlay: prefix -> [(phrase, burst_score)] refreshed every minute
```

## Diagram

```text
Query logs -> Kafka -> stream counts -> daily trie snapshot -> suggest
Trending detector (5-min window) -------- overlay ------------^  servers
Client keystroke -> edge cache -> suggest svc -> trie (prefix shards)
                                       + merge history/trending, filter
                                       +-> top 10 suggestions
```

## Architecture

```text
Query logs --> Kafka --> stream aggregator (counts, distinct-user estimate)
                     --> daily batch: filter, score, build trie snapshot
                     --> object storage --> suggest servers load snapshot (atomic swap)
Trending detector (5-min window vs baseline) --> overlay pushed to suggest servers
Client --keystroke--> edge cache (popular prefixes) --> suggest service
                         |- trie lookup (in-memory, sharded by prefix)
                         |- merge: user history + trending overlay
                         |- safety filter --> top 10
```

Suggest servers are stateless apart from the loaded snapshot; a new snapshot is loaded alongside the old and swapped atomically, so deploys and data refreshes never drop requests. Sharding by first 2–3 characters routes `wea` to one shard; popular prefixes (`a`, `the`, `how`) are replicated more heavily and also cached at the edge/CDN with a 60 s TTL, since their answers change slowly and they dominate volume.

## Deep dives

**Ranking.** Score = weighted blend: log(global frequency), recency/trending boost, personalisation (user clicked this before), and context (region/language). Pure frequency makes suggestions stale and generic; pure recency lets spam in.

**Trie vs inverted index.** A trie gives O(prefix length) lookup and natural top-k precomputation. An n-gram/inverted index (like a search engine's) handles mid-phrase matching ("york" → "new york") and fuzzy matching better but is heavier per query.

**Typo tolerance.** Edit-distance-1 variants of the typed prefix explode combinatorially; instead, if exact prefix returns fewer than, say, 3 results, run a fuzzy lookup against a BK-tree or use a SymSpell-style deletion index over the vocabulary, then map corrected terms back to phrases. Only correct the last (incomplete) word, and rank fuzzy results below exact ones.

**Privacy and safety.** A query enters the shared corpus only after ≥ N distinct users (e.g. 50) searched it — preventing both personal-data leakage and one actor injecting a suggestion. Blocklists and a classifier filter disallowed completions at build time (cheaper and safer than per-request), with a runtime kill-list for fast takedown.

**Client behaviour.** Debounce, cancel in-flight requests when a new keystroke lands, cache prefix results in the client (backspacing should be instant and free), and render only if the response matches the current input — out-of-order responses showing stale suggestions is the classic visible bug.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| In-memory trie fleet | Latency-critical, huge QPS | Snapshot rebuild pipeline to operate |
| Search engine (Elasticsearch completion suggester) | Small/medium scale, fuzzy needs | Cost and latency at 150k QPS; FST suggester limits |
| Database prefix query (`LIKE 'wea%'`) | Prototype, < 1k QPS | Collapses under keystroke volume; no ranking |

## Scaling and failure handling

10x QPS: edge caching absorbs popular prefixes (the head of the distribution is extremely concentrated — top 10k prefixes may be half of traffic); add suggest replicas per shard. Hot shard for prefix `a`: replicate and split by second character. Snapshot build failure: keep serving yesterday's trie — stale suggestions beat none. Trending overlay failure: degrade to static ranking.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Suggest compute | ECS/EKS + ALB, CloudFront edge cache | GKE/Cloud Run + Cloud CDN | AKS/Container Apps + Front Door |
| Log pipeline | Kinesis/MSK + EMR/Spark | Pub/Sub + Dataflow | Event Hubs + Databricks/Fabric |
| Snapshot storage | S3 | Cloud Storage | Blob Storage |
| User history | DynamoDB | Bigtable/Firestore | Cosmos DB |
| Trending stream | Amazon Managed Service for Apache Flink / Flink on EMR | Dataflow streaming | Stream Analytics / Flink |

## Traps

- Querying the production search index per keystroke — 4x the search load for a feature that must be faster than search.
- Suggesting a query searched by one user to everyone (privacy leak, and how embarrassing suggestions happen).
- Ranking purely by all-time frequency, so nothing new ever surfaces.
- No client-side cancellation/caching, wasting most of the request budget.
- Forgetting languages/scripts: tokenisation, transliteration (Hinglish queries), and per-language tries.

## Follow-ups, with answers

**How fresh can a breaking-news term be?** The trending overlay compares last-5-minutes count vs baseline; a burst score crossing threshold injects it within ~1–2 minutes, still subject to the distinct-user floor lowered for verified-news entities.

**Personalisation without slowing the hot path?** Fetch user history in parallel with trie lookup (or cache it at the edge session), merge client-side or in the suggest service with a 5 ms budget; on timeout, return global results.

**How do you measure quality?** Suggestion CTR, keystrokes saved, and downstream search success; A/B test ranking weights, watching for filter-bubble effects where suggestions narrow what people search.

**What if QPS doubles overnight?** Edge cache hit-rate rises with concentration; autoscale suggest replicas; shed load by raising minimum prefix length from 2 to 3 characters (cuts requests sharply) before dropping the feature.

## Rubric and closing

Rubric: requirements and latency budget (15), capacity maths incl. 4x keystroke multiplier (20), trie design and top-k precomputation (25), ranking/freshness/privacy (20), client behaviour (10), failure degradation (10).

Closing: "Autocomplete is 150k tiny lookups a second that must answer in under 20 ms, so I precompute: query logs are aggregated offline into a filtered, safety-checked trie with top-10 completions stored at shallow nodes, served from memory by stateless replicas sharded on prefix, with popular prefixes cached at the edge. A streaming trending overlay gives five-minute freshness, personal history merges at request time, and no query enters the shared corpus until fifty distinct users have searched it.
