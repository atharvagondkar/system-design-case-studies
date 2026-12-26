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

## Rubric

Hybrid retrieval design 25; capacity/memory maths 20; ACL-correct filtering 20; ingestion freshness and segment lifecycle 20; migration and recall monitoring 15.

## 60-90 second closing

"Immutable index segments with tombstone deletes give five-minute freshness without rebuilds; hybrid BM25 plus quantised ANN plus a budgeted reranker gives recall on both semantics and exact identifiers; ACL bitmaps filter during traversal so restricted chunks are never candidates. At a hypothetical 200M chunks, quantisation choice is an 8x RAM decision, so it is set by measured recall per collection. Embedding upgrades run dual-index with cutover at 99% coverage, and labelled-query recall is an SLO with an owner."
