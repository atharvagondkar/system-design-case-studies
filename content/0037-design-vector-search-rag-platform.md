---
title: Design Vector Search / RAG Platform
group: Core System Design
order: 37
---
# Design Vector Search / RAG Platform

> Hypothetical teaching numbers for case 37; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a retrieval platform other teams build RAG on: ingest documents, chunk and embed them, serve hybrid search with metadata filters and access control, return cited passages to an LLM. Objective: recall@10 above 0.9 against a labelled set, p95 search latency under 200 ms excluding generation, fresh documents searchable within 5 minutes. Constraints: tenants must never see each other's chunks; embedding model upgrades must not require downtime; some corpora are huge and cold, others small and hot.

## Clarifying questions, with assumed answers

- Corpus size? Assume 200M chunks across 500 tenants, largest tenant 40M chunks.
- Query volume? Assume 5,000 queries/s peak, each returning top 50 candidates for reranking.
- Update rate? Assume 2M document updates/day, deletes must propagate within 1 hour (compliance).
- Chunking ownership? Platform default with per-tenant overrides for structured docs.

## Capacity maths

```text
Vectors: 200M x 1,024 dims; fp16 = 410 GB raw; int8 quantised = 205 GB;
  binary quantisation + rescore = 25 GB + originals on SSD
HNSW graph overhead: ~64 bytes/vector links -> +13 GB RAM per full replica
Query load: 5,000/s x top-50; HNSW efSearch=128 -> roughly 2-5k distance
  computations/query -> 10-25M/sec, feasible on ~20-40 CPU nodes sharded
Ingestion: 2M docs/day x ~8 chunks = 16M embeddings/day; embedding model
  at 5k chunks/s/GPU -> under 1 GPU-hour/day average, burst-sized instead
Index build: 40M-chunk tenant rebuild ~ hours -> incremental segments required
```

Memory is the bill: quantisation choice (int8 vs binary with rescoring) moves RAM cost by 8x, so recall must be measured per quantisation level, not assumed.

## API and schema

```text
POST /v1/collections/{id}/documents  {doc_id, text|uri, metadata, acl_groups[]}
DELETE /v1/collections/{id}/documents/{doc_id}
POST /v1/search {collection, query, filters, top_k, hybrid_alpha, acl_context}
     -> {hits:[{chunk_id, doc_id, score, text, citation}], latency_ms}
POST /v1/collections/{id}/reembed   {new_model}  -- background migration
```

```sql
collections(collection_id, tenant_id, embedding_model, dims, chunking_config)
chunks(chunk_id, doc_id, collection_id, ordinal, text_ref, metadata JSONB, acl_hash)
documents(doc_id, collection_id, version, content_hash, updated_at, deleted_at)
index_segments(segment_id, collection_id, state, vector_count, model_version)
```

Chunk text lives in object/columnar storage; the index holds vectors plus filterable metadata bitmaps. ACL is enforced inside search (pre-filter by group bitmap), never by post-filtering top-k, which both leaks counts and starves recall.

## Diagram

```text
Docs -> parse -> structure-aware chunk -> embed (batch)
  -> new index segment -> atomic publish (tombstones for deletes)
Query -> embed -> hybrid retrieval (BM25 + vector ANN, ACL pre-filter)
  -> reciprocal-rank fusion -> cross-encoder rerank top50 -> top10
Background segment merges/compaction; recall measured per quant level
```

## Architecture

Ingestion pipeline: parse (PDF/HTML/office to text with layout), chunk (structure-aware, ~500 tokens with 80-token overlap as default, tables kept intact), embed in batches, write vectors into a new index segment, publish segment atomically. Segments are immutable; deletes are tombstones applied at query time and physically purged on merge. This LSM-style design gives fresh docs in minutes without rebuilding HNSW graphs, and merges run in the background with compaction budgets.

Query path: embed query (cache frequent queries), run hybrid retrieval — BM25 over an inverted index plus vector ANN — fuse with reciprocal rank fusion, apply metadata and ACL pre-filters during traversal, then cross-encoder rerank top 50 to top 10. Hybrid matters because exact identifiers, error codes, and names are where pure vector search fails. Reranker is a small model on GPU/CPU with a strict 80 ms budget; if it times out, return fusion order.

Multi-tenancy: small tenants share shards with collection-level isolation and per-tenant rate limits; the 40M-chunk tenant gets dedicated shards. Embedding model migration: dual-index — new segments built with new model, queries fan out to both during transition, cut over when coverage exceeds 99%, old index dropped after validation. Recall is monitored continuously with synthetic labelled queries per collection; a recall drop pages the platform team, not the tenant.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Hybrid BM25 + ANN + rerank (recommended) | Mixed corpora, identifiers plus semantics | Tiny corpus where brute force is exact and simpler |
| Vector-only | Pure semantic search, no exact terms | Names, codes, SKUs silently miss |
| Managed vector DB per tenant | Fast start, small tenants | Cost and ACL/filter control at 200M chunks |

## Scaling and failure handling

Shard by collection, replicate segments across AZs; query fan-out merges shard results with deadlines so one slow shard degrades recall slightly instead of failing the query. Hot collection: read replicas and query-result cache with short TTL. Ingestion burst (tenant bulk-loads 10M docs): per-tenant ingestion quota and separate bulk lane so freshness SLO for others holds. Corrupt segment: checksum on publish, automatic rebuild from chunk store.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| ANN + BM25 | OpenSearch / custom on EC2 | Agent Platform Vector Search + custom BM25 | Azure AI Search |
| Ingestion | SQS + ECS GPU embedding | Pub/Sub + GKE | Service Bus + AKS |
| Chunk storage | S3 + DynamoDB | GCS + Bigtable | Blob + Cosmos DB |
| Reranker | SageMaker / EKS | Agent Platform (formerly Vertex AI) / GKE | Azure ML / AKS |

The segment format and ACL model are the lock-in points; keep them documented and exportable.

## Traps

- Post-filtering ACL after top-k: leaks existence and returns empty results for restricted users.
- Chunking by fixed characters through tables and code; retrieval quality dies before embeddings matter.
- Rebuilding the whole index for every embedding model upgrade; dual-index instead.
- Reporting ANN recall against itself; measure end-to-end recall@10 on labelled queries.
- Ignoring delete propagation; tombstones must reach every replica and the reranker cache.

## Follow-ups, with answers

**Recall@10 dropped after a chunking change.** Compare per-collection labelled sets old versus new chunking offline before rollout; chunking config is versioned per collection with rollback to previous segments.

**A tenant needs p95 under 50 ms.** Dedicated shards, binary quantisation with rescore, smaller efSearch with measured recall cost, query cache; price the tier by the RAM it pins.

**Documents update every minute (live wiki).** Incremental segments plus tombstones handle it; cap segment count via merge policy so query fan-out does not grow unboundedly.

**How do citations stay accurate?** Chunk stores doc_id, ordinal, and character offsets; the answer layer cites chunk_ids, and a verifier checks quoted spans exist in the cited chunk before display.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: where the memory bill bends

Tripling corpus and traffic together gives $600$M chunks and $15{,}000$ queries/s. Int8 vectors alone grow from $205$ GB to about $615$ GB per replica, HNSW links from $13$ GB to $38$ GB, while binary codes stay near $75$ GB before rescoring originals on SSD. Distance work rises to $30$–$75$M computations/s at $efSearch=128$, implying roughly $60$–$120$ search nodes rather than $20$–$40$, and ingestion reaches $48$M embeddings/day, still only a few GPU-hours but now burst-shaped around tenant bulk loads. The first component to break is not ANN traversal; it is the cross-encoder, asked to score $15{,}000 \times 50 = 750{,}000$ pairs/s inside an $80$ ms budget. At $10\times$ — $2$B chunks, $50{,}000$ queries/s, $2.5$M rerank pairs/s — int8 RAM is $2.05$ TB plus $130$ GB of graph per replica, so shard count, replica placement and merge I/O dominate. Binary quantisation with rescoring becomes mandatory for cold collections, dedicated shards stop being a premium tier for the largest tenant, and ACL bitmap intersection over $2$B chunks needs per-collection partitioning rather than one shared filter structure. Cost therefore scales worse than linearly if recall is defended by raising $efSearch$, because every extra candidate also pays fusion, ACL checks and reranking.

$$RAM_{replica} \approx N(d \cdot b + 64\ \mathrm{bytes})$$

Here $N$ is chunk count, $d=1{,}024$ dimensions and $b$ bytes per dimension; moving $b$ from $1$ to $1/8$ is the $8\times$ lever, bought only if labelled recall@10 survives.

### Failure drill: a segment publishes with stale ACL bitmaps

Quarterly, inject a segment whose vectors are correct but whose group bitmaps lag one directory sync, in a staging collection cloned from the $40$M-chunk tenant. Detection must fire from three independent signals: synthetic canary queries for a revoked group returning any hit (threshold: one hit pages), segment publish checks comparing bitmap hash against the ACL snapshot (any mismatch blocks publish), and recall probes dropping more than $2$ points from the seven-day baseline. The on-call search engineer freezes segment publication for that collection, pins queries to the previous segment generation, and purges query-result and reranker caches keyed to the bad generation. Degradation is explicit: freshness SLO is sacrificed, searches keep serving the last verified generation, and bulk ingestion continues into quarantine segments. Rollback is a generation pointer flip, not a rebuild; the suspect segment is rebuilt from the chunk store and only re-published after canary, checksum and recall gates pass. Success means detection under five minutes and zero canary leaks after the flip; if either fails, ACL-bearing collections move to synchronous bitmap verification before any publish, accepting slower freshness.

### Rollout and ownership

Ship quantisation or chunking changes collection by collection: offline replay on labelled queries, shadow traffic at $1\%$ with results discarded, then $10\%$, $50\%$ and full cutover, each step held for one peak cycle. The platform team owns segment lifecycle and recall SLOs, tenant-facing engineers own chunking overrides and labelled sets, and security owns ACL canaries and delete-propagation evidence. Promotion requires recall@10 at or above $0.90$, p95 search under $200$ ms excluding generation, delete visibility under one hour, and no tenant-isolation canary hits. Abort and roll back if recall falls $2$ points, p95 exceeds $260$ ms for fifteen minutes, merge backlog pushes segment count above the fan-out budget, or cost per thousand queries rises $20\%$ without a recall gain. Embedding-model migrations follow the same gates on the dual index, cutting over only past $99\%$ coverage and keeping the old generation until a full delete cycle has been observed.

One further sensitivity deserves its own line in capacity reviews: overlap. Raising chunk overlap from $80$ to $160$ tokens on $500$-token chunks inflates chunk count and index size by roughly a fifth without adding documents, while sometimes buying recall that reranking would have bought cheaper. Chunking, quantisation and $efSearch$ therefore share one experiment budget, reviewed together whenever a tenant requests a quality tier, so local tuning cannot silently multiply the fleet.

### Sources

- [Malkov and Yashunin, HNSW graph search](https://arxiv.org/abs/1603.09320)
- [OpenSearch k-NN vector documentation](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-vector/)

## Rubric

Hybrid retrieval design 25; capacity/memory maths 20; ACL-correct filtering 20; ingestion freshness and segment lifecycle 20; migration and recall monitoring 15.

## 60-90 second closing

"Immutable index segments with tombstone deletes give five-minute freshness without rebuilds; hybrid BM25 plus quantised ANN plus a budgeted reranker gives recall on both semantics and exact identifiers; ACL bitmaps filter during traversal so restricted chunks are never candidates. At a hypothetical 200M chunks, quantisation choice is an 8x RAM decision, so it is set by measured recall per collection. Embedding upgrades run dual-index with cutover at 99% coverage, and labelled-query recall is an SLO with an owner."
