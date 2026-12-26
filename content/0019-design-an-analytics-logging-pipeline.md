---
title: Design an Analytics / Logging Pipeline
group: Core System Design
order: 19
---
# Design an Analytics / Logging Pipeline

> All scale figures are hypothetical teaching numbers.

## Requirements

Collect product analytics events and application logs from web/mobile/backend, make them queryable for dashboards (near real time, < 1 min), ad-hoc analysis (SQL over months), and ML features. Schema governance: events have names/properties, versioned, validated; bad events quarantined, not silently dropped or crashing ingestion. Privacy: PII minimisation, consent flags, deletion requests honoured in stored data.

Targets: ingestion availability 99.95% (clients buffer and retry), no acknowledged event loss, query p95 < 10 s for dashboard aggregates, cost per GB ingested is a first-class metric.

## Capacity estimation, step by step

Assume 10B events/day, average 500 B JSON → 5 TB/day raw, ~58 MB/s average, 300 MB/s peak. Columnar compression (Parquet) typically 5–10x on analytics data → 0.5–1 TB/day stored. Retention: hot/queryable 13 months → ~250 TB columnar; raw archive in object storage cheap. Logs separately: 50 TB/day text from services, mostly DEBUG/INFO noise — sample/filter at source (keep WARN+, sample INFO 1–10%, always keep errors with trace ids) or logging cost exceeds product infra.

Streaming aggregation: dashboard metrics (DAU, funnel steps) computed in stream processor with state per dimension — cardinality is the risk: dimensions like user_id × event × country explode state; use sketches (HyperLogLog for uniques, Count-Min for heavy hitters) where exactness is not needed.

Query load: 10k dashboard queries/day + ad-hoc; pre-aggregated rollups (minute/hour/day cubes) serve dashboards, raw columnar scans serve exploration with partition pruning by date/event.

## API and data model

```http
POST /v1/events  [{event:"checkout_completed", ts, user_id, session_id,
                   properties:{amount_minor:..., currency:"INR"}, consent:{analytics:true}}]
Client SDK: batch (50 events / 10 s), retry with backoff, offline queue on mobile
```

```text
Event envelope: event_id (uuid), event_name, schema_version, ts_client, ts_server,
  user_id/device_id, session_id, properties (typed per schema), context (app, os, geo coarse)
Storage: partitioned by date/event_name; columns per property (typed) + raw JSON overflow
Rollups: metric cubes by minute/hour/day x dimensions; sketches for uniques
Schema registry: event definitions, property types, owners, deprecation
```

Server timestamp is authoritative for ordering/partitioning; client ts kept for analysis with skew bounds (reject/clamp absurd values).

## Diagram

```text
Clients/svcs -> ingestion API (auth, consent, validate) -> Kafka
  -> stream processors --+-- rollups/sketches -> dashboard store
                         +-- sessionisation/funnels -> derived topics
  -> Parquet sink (partitioned) -> lakehouse SQL
Invalid events -> quarantine + schema alerts; logs filtered/sampled
```

## Architecture

```text
Clients/services -> ingestion API (auth, validate, enrich coarse geo, consent filter)
  -> Kafka (partitioned by user_id) -> stream processors:
       |- real-time rollups/sketches -> serving store (dashboards)
       |- sessionisation/funnels -> derived topics
  -> sink to object storage Parquet (partitioned) -> warehouse/lakehouse SQL
  -> quarantine topic for invalid events + schema violation alerts
Logs: agents -> filter/sample -> log store (hot 7-30d) + archive; trace_id joins
```

Kafka decouples ingestion spikes from processing; replay from Kafka (retention days) fixes processing bugs, replay from raw archive fixes older ones — raw events are the source of truth, everything else is derived.

## Deep dives

**Schema governance.** Registry with compatibility rules; ingestion validates types, required properties, enum values; violations quarantined with reason and alerted to owning team (data quality SLO per event). Property naming conventions and a tracking plan reviewed like API changes. Free-form properties allowed in overflow column but unqueryable at scale until promoted to typed columns — freedom with a price tag.

**Exactly-once-ish counting.** Clients retry → duplicates. event_id dedupe in stream processor within window (e.g. 24 h state, Bloom + exact store) and warehouse dedupe on merge for late data. Late events (mobile offline for days): accepted into correct date partition with late-arrival handling; dashboards show freshness/watermark, restate rollups for late windows within policy (e.g. 7 days).

**Sessionisation and identity.** Sessions by 30-min inactivity gap computed in stream with state per user; identity stitching anonymous device_id → user_id on login, applied as mapping table joined at query/processing time, with care: retroactive stitching changes historical funnels — version the identity graph. Cross-device attribution windows defined explicitly.

**Privacy and deletion.** Consent flags enforced at ingestion (drop or anonymise), PII properties blocklisted by schema (no emails/passwords in properties), IP truncated, geo coarse. Deletion requests: crypto-shredding per user key or partition-level delete jobs in lakehouse (Iceberg/Delta row deletes) + rollup exclusion; state honestly that aggregates/sketches cannot un-count a user, hence minimise PII in them.

**Cost engineering.** Columnar + partition pruning + rollups; query guardrails (scan limits, timeouts, result caching); log sampling; tiered storage (hot SSD serving store, object storage lake). Show teams their ingestion volume/cost — cardinality and event spam follow incentives.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Kafka + lakehouse (chosen) | Scale, replay, SQL freedom | Many moving parts to operate |
| Managed analytics (Amplitude/Mixpanel/GA) | Product analytics fast | Cost at 10B/day, raw data access, privacy |
| Warehouse streaming inserts only | Simpler, moderate volume | Real-time dashboards, cost per query |
| Logs into search cluster (ELK) | Log search UX | Cost at 50 TB/day; analytics joins |

## Scaling and failure handling

Ingestion scales statelessly; Kafka partitions by user for ordering/session state. Stream processor lag: dashboards show watermark; scale stateful operators with keyed state backends and checkpointing. Poison events quarantined, never stall partitions. Schema registry outage: ingestion uses cached schemas, fail-open with quarantine on unknown. Region failure: clients buffer (SDK queue), ingestion multi-region with regional Kafka + replication to central lake.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Ingestion/stream | API GW/ALB + MSK + Flink | Cloud Run + Pub/Sub + Dataflow | Container Apps + Event Hubs + Stream Analytics |
| Lakehouse | S3 + Iceberg/Glue + Athena/Redshift | Cloud Storage + BigQuery | ADLS + Delta/Fabric |
| Serving rollups | DynamoDB/ElastiCache + OpenSearch | Bigtable + Memorystore | Cosmos DB + Azure Managed Redis |
| Logs | CloudWatch Logs/OpenSearch | Cloud Logging | Log Analytics |
| Schema registry | Glue Schema Registry | Pub/Sub schemas | Schema Registry |

## Traps

- No schema governance: `userId`, `user_id`, `uid` and amounts as strings.
- Counting duplicates from client retries as real conversions.
- PII in event properties, discovered during a compliance audit.
- Cardinality explosion in streaming state (per-user × per-URL).
- Dashboards scanning raw tables; query cost surprise.
- Client timestamps trusted for partitioning (clock skew, fraud).

## Follow-ups, with answers

**Real-time funnel vs batch truth mismatch?** Watermarks, late-data policy, and reconciliation jobs comparing stream rollups to warehouse recomputation; publish data-quality dashboard.

**A/B test analysis integration?** Exposure events joined to outcomes by user with assignment logs; guard against sample-ratio mismatch checks in pipeline.

**Mobile offline events arriving a week late?** Accept with original ts, restate partitions/rollups within window, flag beyond-window as archive-only.

**Log-trace-metric correlation?** trace_id in logs and events, exemplars from metrics to traces; sampling keeps error traces preferentially (tail sampling).

**Backfill after a bug?** Replay raw archive through fixed processor into versioned tables; swap views atomically.

## Rubric and closing

Rubric: requirements/privacy (15), volume/compression/state maths (20), ingestion/schema/dedupe (25), stream rollups + lakehouse query design (20), identity/sessionisation (10), cost/failure handling (10).

Closing: "Events are validated against a schema registry at ingestion, deduped by event id, and landed raw as the source of truth in Kafka and then columnar object storage. Stream processors maintain rollups and sketches for minute-fresh dashboards; SQL over partitioned Parquet answers everything else, with replay fixing processing bugs. Consent and PII rules are enforced before storage, late mobile events restate within a stated window, and cardinality and query-scan guardrails keep cost proportional to value."
