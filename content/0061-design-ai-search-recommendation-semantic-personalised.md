---
title: Design AI Search & Recommendation (Semantic + Personalised)
group: AI System Design
order: 61
---
# Design AI Search & Recommendation (Semantic + Personalised)

> Hypothetical teaching numbers for case 61; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design search plus recommendations for a content/commerce catalogue where queries are natural language ("gift for a runner who hates gadgets under $50"), results are personalised, and an AI answer summarises top results with citations. Objective: search success (click/purchase or satisfied answer) up 15% over keyword baseline, p95 results under 400 ms, answer generation streaming after results. Constraints: catalogue 50M items with prices/availability changing hourly; personalisation must respect privacy/opt-out; sponsored results labelled and separated; hallucinated products/prices are unacceptable.

## Clarifying questions, with assumed answers

- Catalogue/traffic? Assume 50M items, 20M searches/day, peak 1,500 queries/s, 100M DAU browsing.
- Personalisation signals? Purchase/view history, follows, location, price sensitivity; opt-out honoured.
- Answer scope? Summary over retrieved items only, with citations; no invented items.
- Freshness? Price/availability updates within 15 minutes; new items searchable in 1 hour.

## Capacity maths

```text
Queries: 20M/day, peak 1,500/s; retrieval top-200 hybrid, rank to 50, show 20
Index: 50M items, embedding 768 dims int8 = 38 GB; BM25 index ~200 GB
  sharded/replicated; filters: category, price, availability, location
Feature reads: 1,500 q/s x 200 candidates = 300k candidate feature reads/s
  -> candidate features in index/co-located, user features cached per session
Answer generation: 30% queries get AI summary, 1,500 in / 250 out tokens
  = 6M summaries/day, streamed, cached for identical query+context class
Recommendations: home feed precomputed per user segment + real-time rerank
  100M DAU x 50 items refreshed hourly for active users only
Updates: 2M item updates/day (price/stock) -> streaming index updates
```

Candidate-feature locality again: ranking 200 candidates per query at 1,500 q/s cannot fetch features remotely per candidate.

## API and schema

```text
GET  /v1/search?q=&user_id=&filters=&cursor=
  -> {results:[{item_id, title, price, availability, sponsored, reason}],
      answer_stream_url?, facets, latency_ms}
GET  /v1/recommendations?user_id=&surface=home -> items with reason codes
POST /v1/events {user_id, item_id, type: impression|click|purchase, position, query_id}
POST /v1/catalogue/items {item_id, title, description, price, attrs, availability}
```

```sql
items(item_id, seller_id, title, description, category, price_minor, availability, updated_at)
item_embeddings(item_id, model_version, vector_ref)
user_profiles(user_id, interest_vector, price_band, locale, personalisation_opt_out)
search_logs(query_id, user_id_hash, query_text, result_ids, clicked_id, ts)
```

Price/availability in results come from the item store at render time for top results, not from stale index copies alone.

## Architecture

Query understanding: language detection, intent classification (navigational, transactional, exploratory), entity/constraint extraction (budget, recipient, attributes), query rewriting/expansion with synonyms and embeddings. Retrieval hybrid: BM25 for exact terms/brands/SKUs, vector ANN for semantic match, personalised candidate source from user interest vector, trending/fresh source; fusion then filtering (availability, location, policy, sponsored separation). Ranking model predicts click/purchase/satisfaction with features: relevance, personalisation affinity, price fit, quality signals (ratings, returns), freshness, diversity; sponsored slots ranked separately with labelling and relevance floor.

AI answer layer retrieves top items, generates summary constrained to those items with citations to item cards; numeric verifier checks prices against item store; if retrieval confidence low, show results without answer rather than summarising weak matches. Recommendations share retrieval/ranking stack with different candidate sources and slate rules (diversity, novelty, fatigue). Feedback loop: impressions/clicks/purchases logged with position and query context; training corrects position bias; offline relevance judgements plus online A/B with search-success metric.

Privacy: personalisation opt-out switches to contextual ranking; user profile deletable; sensitive categories excluded from personalisation signals; reason codes ("because you bought running shoes") shown and controllable.

## Diagram

```text
[Query: 'gift for runner <$50'] -> [Query understanding: intent,
                                     budget/entity constraints]
                                            |
              +-----------------+-----------+------------+
              v                 v                        v
        [BM25 exact/SKU]  [Vector ANN semantic]  [Personalised + trending]
              +-----------------+-----------+------------+
                                v
                    [Fusion + filters: stock, price, policy]
                                v
                    [Ranker: relevance, affinity, price fit,
                     quality, diversity; sponsored separate]
                                |
              +-----------------+------------------+
              v                                    v
     [Results render first]              [AI answer: cited items only,
      price rechecked at render           price-verified, streamed]
[Impressions/clicks/purchases + position] -> [Training, bias-corrected]
```

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Hybrid retrieval + ranker + grounded answer (recommended) | Natural-language queries, large catalogue | Small catalogue, exact-match dominance |
| Keyword search + filters only | SKU/part-number search | Semantic intent, discovery |
| LLM answer only, no result list | Pure Q&A | Shopping comparison, trust, sponsored transparency |

## Scaling and failure handling

Index sharded by item hash/category with replicas per region; query fan-out with deadlines, partial results over failure. Hot queries cached with personalisation class key; answer cache invalidated on price/availability change for cited items. Ranking model timeout falls back to fusion order; personalisation service outage falls back to contextual ranking. Catalogue update lag monitored; stale price display is a correctness bug with alert threshold.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Search index | OpenSearch | Vertex AI Search/custom | Azure AI Search |
| Ranking | Amazon SageMaker AI/EKS | Vertex AI/GKE | Azure ML/AKS |
| Answer LLM | Bedrock | Gemini/Vertex AI | Azure OpenAI |
| Events/features | Kinesis + ElastiCache | Pub/Sub + Memorystore | Event Hubs + Azure Managed Redis |

Item/event schemas and ranking features stay portable; index engine is replaceable.

Service check: the GCP column's Vertex AI Search is Google Cloud's managed semantic-search offering; its extension/API surface is documented at https://docs.cloud.google.com/vertex-ai/generative-ai/docs/extensions/vertex-ai-search — verify ranking controls there before assuming feature parity with a self-run OpenSearch index.

## Traps

- Answer summarising items not in results, or prices from model memory.
- Sponsored results blended invisibly into organic ranking.
- Personalisation without opt-out or reason codes; trust and regulation both fail.
- Training ranker on clicks without position-bias correction.
- Stale price/availability from index copies shown as fact.

## Follow-ups, with answers

**Semantic search hurts exact SKU queries.** Intent routing: navigational/exact queries weight BM25 and exact-match boost; measure success by intent slice, not blended.

**Answer cites a sold-out item.** Availability rechecked at render; answer regenerated or item removed with citation update; cache invalidation on stock change.

**Personalisation creates filter bubble complaints.** Diversity/novelty in slate, reason codes with controls, exploration slots; measure catalogue coverage and seller concentration.

**Latency p95 900 ms.** Stage profile: query understanding, retrieval fan-out, ranking features, answer start. Results must not wait for answer; stream answer after results render.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: answer generation and index freshness, in that order

Separate traffic scale from catalogue scale, because they break different things. Traffic at $3\times$ is 60M searches/day peaking near 4,500 queries/s; candidate feature reads rise from 300k/s to 900k/s, and AI summaries from 6M to 18M/day. At $10\times$ traffic — 200M searches/day, 15k queries/s peak — ranking touches:

$$F_{10\times}=15{,}000\ \mathrm{q/s}\times200\ \mathrm{candidates}=3\mathrm{M\ candidate\ feature\ reads/s}$$

That is only feasible with features co-located in index shards; any per-candidate remote fetch turns the 400 ms p95 budget into a queueing exercise, and tail latency across shard fan-out, not mean throughput, becomes the binding constraint. Summaries at $10\times$ reach 60M/day at 1,500 in / 250 out tokens, so answer generation is a first-class inference fleet: cache by query-plus-personalisation-class, trigger only where intent is exploratory, and never let results wait for the answer. Catalogue scale is the second axis: 150M items at $3\times$ implies roughly 114 GB of int8 embeddings and a 600 GB BM25 index before replication; 500M items at $10\times$ implies about 380 GB and 2 TB, with item updates rising from 2M/day to 20M/day. Freshness then breaks before storage does — price/availability within 15 minutes across 20M daily updates requires streaming index updates with per-shard lag budgets, and the render-time price recheck for top results becomes a hot read path of its own. Personalisation state for 100M DAU growing toward a billion profiles makes opt-out and deletion propagation, not vector maths, the compliance-critical pipeline.

### Failure drill: price drop makes cached answers lie

Scenario: a major sale changes prices on 2M items in an hour; cached AI answers keep citing pre-sale prices and one sold-out hero product, while sponsored slots for the sale crowd organic results. Detection: answer-price verifier mismatch rate above 0.1% of generated answers, cache-invalidation lag per cited item, stale-price display alerts from render-time rechecks, and sponsored share of clicks spiking beyond its labelled slots. Any verified wrong price in a served answer is treated as a correctness incident, not a ranking wobble. Containment: disable answer generation for affected categories (results list continues, which is why decoupling matters), purge answer cache entries citing changed items, and recheck availability at render for every cited item before any answer is regenerated. Degradation ladder: full answer, then answer without prices, then results only, then fusion-order ranking if the ranker itself is implicated — each step pre-approved so the on-call is choosing, not inventing. Rollback covers ranking model and query-understanding versions separately, because a sale-day incident is often a data-freshness failure wearing a model costume; rolling back the model while prices stay stale fixes nothing and burns the incident clock. Pass criteria: wrong-price answers below 0.01% within 30 minutes of detection in the drill, results p95 stays under 400 ms throughout, sponsored labelling intact in every degraded mode, and a post-drill audit can list every query that received a stale citation.

### Rollout and operating plan

Phase 1 (hybrid retrieval, no answers, 5% traffic): Search Engineering owns intent-sliced success metrics, with exact-SKU queries as a protected slice; gate is no regression on navigational intent while exploratory success improves. Phase 2 (personalised reranking with reason codes and opt-out): Privacy and Product own consent, sensitive-category exclusions and user controls; abort if opt-out users see any personalisation signal or complaint rate on filter-bubble grounds rises materially. Phase 3 (AI answers for exploratory queries only): Content/Trust owns citation and price-verification standards; gate is verifier mismatch near zero on sampled answers and search-success lift in A/B, not answer engagement alone. Phase 4 (recommendations sharing the stack, sponsored separation audit): Ads owns labelling and relevance floor, Marketplace owns seller-concentration monitoring. Weekly review reads success by intent slice, latency stage breakdown, freshness lag, answer accuracy and catalogue coverage together, because a blended click metric will happily trade exact-search trust for semantic novelty.

### Sources

- [Malkov and Yashunin, Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320)
- [Elasticsearch reference, similarity modules (BM25)](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-similarity.html)

## Rubric

Hybrid retrieval/query understanding 25; ranking/personalisation design 20; grounded answer safety 20; capacity/feature locality maths 20; privacy/sponsored transparency 15.

## 60-90 second closing

"Query understanding extracts constraints, hybrid BM25 plus vector retrieval finds candidates, a ranker blends relevance, personal affinity, price fit, and quality with sponsored slots separated and labelled, and the AI answer summarises only retrieved items with citations and price verification. At a hypothetical 1,500 queries a second, candidate features live with the index and results render before the answer streams. Personalisation carries reason codes and opt-out, and success is measured by intent slice so semantic gains do not hide exact-search regressions."
