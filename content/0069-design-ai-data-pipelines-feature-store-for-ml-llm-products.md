---
title: Design AI Data Pipelines & Feature Store for ML/LLM Products
group: AI System Design
order: 69
---

# Design AI Data Pipelines & Feature Store for ML/LLM Products

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

ML and LLM products need data pipelines and a feature store: batch and streaming features, embeddings, labels, lineage and point-in-time correctness so training matches serving. Teams currently hand-roll pipelines and ship leakage bugs.

**Objective.** North-star: feature freshness SLA met 99% (streaming <5 min, batch by 06:00) and zero known train/serve skew incidents per quarter. Guardrails: every production feature has owner, lineage and quality checks; p95 online feature fetch under 15 ms.

## Clarifying questions (with the answers assumed)

- **Which consumers first?** Fraud, recommendations and LLM retrieval embeddings — three latency/freshness profiles.
- **Build or buy?** Buy/adopt feature store core, build domain pipelines and quality rules.
- **What consistency is required?** Point-in-time correctness for training; eventual consistency online within freshness SLA.

## Capacity exhibit

Size the system for “Design AI Data Pipelines & Feature Store for ML/LLM Products” before choosing components. The exhibit below uses labelled hypothetical volumes; replace them with measured traffic in a real interview and recompute the same way.

| Quantity | Value | Derivation |
|---|---|---|
| Features | 1,450 production features, 38 feature groups (hypothetical) |  |
| Streaming events | 2.1B/day, peak 85k events/s | Clicks, transactions, device signals |
| Online reads | 9,000 req/s peak, 40 features/request | p95 fetch budget 15 ms |
| Embedding corpus | 120M documents, 1,024-dim | ~0.5 TB vectors plus index overhead |

## Diagram

```text
Sources -> Kafka/Kinesis + schema registry (contracts at publish)
  -> stream processing (windowed features, watermarks, late policy)
  -> offline lakehouse (Iceberg/Delta, time-travel) for training
  -> online KV (Redis/DynamoDB-style, TTL = freshness SLA)
Feature registry: definitions as code, owners, PII tags, lineage
Embedding pipeline: versioned model/chunking, dual-index backfill
```

## Architecture

The “Design AI Data Pipelines & Feature Store for ML/LLM Products” architecture separates the fast path from the judgement path, so expensive or human steps only touch the traffic that needs them.

- Ingestion via Kafka/Kinesis with schema registry; contracts reject breaking changes at publish time, not at 03:00 in a training job.
- Stream processing (Flink/Spark Structured Streaming) computes windowed features with watermarks and late-data policy per feature group.
- Offline store on lakehouse tables (Iceberg/Delta) with time-travel; online store in Redis/DynamoDB-style KV with TTLs matched to freshness SLA.
- Feature registry: definitions as code, owners, SLAs, PII tags, lineage to sources and consuming models; CI checks for leakage patterns and naming.
- Embedding pipeline versions model + chunking config; re-embedding backfills run as tracked jobs with dual-index cutover.

## Data and model design

Point-in-time joins use event time plus ingestion-time cutoff to prevent label leakage; training datasets are immutable snapshots with dataset cards. Labels arrive delayed (chargebacks at 30-90 days), so label joins support maturity windows and partial-label flags. PII features carry purpose tags; deletion requests propagate to offline tables and online KV within 72 h, verified by audit query.

## Evals, safety and observability

Data quality: per-feature freshness, null-rate, distribution drift (PSI) and volume anomaly checks gate promotion to production. Train/serve skew detector compares offline vs online feature distributions daily; divergence beyond threshold pages the feature owner. Backfill correctness tested by replaying a known day and diffing outputs. Consumer model metrics sliced by feature freshness to prove SLA value.

## Cost exhibit

Streaming compute ~$38k/month, online KV $22k/month, lakehouse storage/compute $31k/month, embedding inference $14k/month at steady state (hypothetical). The avoided cost: one leakage-driven model rollback and retrain cycle historically burns ~6 engineer-weeks; platform team of 4 supports 11 product teams versus each hand-rolling pipelines.

## Recommendation and phased rollout

**Recommendation.** Platformise features for fraud, recommendations and embeddings first, with registry, lineage and freshness SLAs. Phase 1: migrate 200 highest-value features with point-in-time join tests and skew detection. Phase 2: streaming feature groups with watermark/late-data policies; gate on freshness SLA and backfill replay diffs. Phase 3: self-serve feature onboarding with CI leakage checks and cost showback. Deprecate ownerless features aggressively. Success is zero train/serve skew incidents and freshness SLA attainment, reported per consuming model.

## Alternates — and when each wins

- Per-team pipelines into a shared warehouse only: wins for 1-2 models; loses consistency, freshness and leakage control as consumers multiply.
- Fully managed feature store SaaS: wins on time-to-value; loses where data residency or streaming volume makes egress/pricing punitive — model the 85k events/s bill carefully.

## Scaling and failure handling

Partition streaming by entity key to keep window state local; hot entities (viral item, attacked account) get salting and approximate counters. Online store shards by entity hash; read replicas per region. Backfills throttled to protect production freshness — SLA traffic always pre-empts reprocessing.

## Cloud deployment (AWS / GCP / Azure)

AWS: MSK, Flink on EMR/Managed Service for Apache Flink, SageMaker Feature Store or Redis, S3+Iceberg. GCP: Pub/Sub, Dataflow, Agent Platform Feature Store (V2, not legacy), BigQuery. Azure: Event Hubs, Stream Analytics/Fabric, Cosmos DB online store. Keep feature definitions portable (SQL/Python) so the store is replaceable.

## Traps that fail this case

- Joining labels without maturity windows and training on immature negatives.
- Using processing time instead of event time in point-in-time joins.
- Embedding model upgrades without re-embedding the corpus, mixing vector spaces.
- Features with no owner quietly rotting until a model degrades.

## Interview follow-ups

**How do you prove no leakage in a new feature?** Lineage review plus a leakage test: feature must be computable from data available at prediction time; CI enforces timestamp semantics.

**Streaming job falls behind — who knows?** Freshness SLA alerts route to feature owner with consumer impact list from lineage; models fall back to default values with flags.

**How are schema changes rolled out?** Backward-compatible first, dual-write, consumer migration window, then contract enforcement.

**Cost per feature team?** Meter compute/storage by feature group; monthly showback, unused features deprecated after two quarters.

## Scoring rubric

| Dimension | What earns full marks |
|---|---|
| Problem framing | Constraints, objective and guardrails stated with numbers before components |
| Capacity maths | Peak load, storage and human capacity derived, not asserted |
| Architecture | Trust/latency boundaries clear; failure modes per component named |
| Evals and safety | Offline gates, online audits and slice metrics defined |
| Economics | Cost per successful outcome with the dominant cost identified |
| Trade-offs | Alternates with explicit win conditions; traps avoided |

## 60–90 second closing

The platform sells correctness: point-in-time joins, freshness SLAs, lineage and skew detection. Compute is cheap relative to one leakage incident or a quarter of silent model decay, and the registry makes ownership unavoidable.
