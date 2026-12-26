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

## Rubric

Hybrid retrieval/query understanding 25; ranking/personalisation design 20; grounded answer safety 20; capacity/feature locality maths 20; privacy/sponsored transparency 15.

## 60-90 second closing

"Query understanding extracts constraints, hybrid BM25 plus vector retrieval finds candidates, a ranker blends relevance, personal affinity, price fit, and quality with sponsored slots separated and labelled, and the AI answer summarises only retrieved items with citations and price verification. At a hypothetical 1,500 queries a second, candidate features live with the index and results render before the answer streams. Personalisation carries reason codes and opt-out, and success is measured by intent slice so semantic gains do not hide exact-search regressions."
