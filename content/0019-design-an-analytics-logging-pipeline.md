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

## Deep dive — sensitivity, failure drills and operating plan

### Where the arithmetic bends

The baseline is $10^{10}$ events/day at $500\,\mathrm{B}$, i.e. $5\,\mathrm{TB/day}$, $58\,\mathrm{MB/s}$ average and roughly $300\,\mathrm{MB/s}$ at peak, compressing to $0.5$–$1\,\mathrm{TB/day}$ in Parquet. Tripling traffic gives $30$B events, $15\,\mathrm{TB/day}$ raw, $174\,\mathrm{MB/s}$ average and about $900\,\mathrm{MB/s}$ peak; columnar growth becomes $1.5$–$3\,\mathrm{TB/day}$, so thirteen months is nearer $750\,\mathrm{TB}$ than the stated $250\,\mathrm{TB}$. At $10\times$ the figures are $100$B events, $50\,\mathrm{TB/day}$ raw, $580\,\mathrm{MB/s}$ average, $3\,\mathrm{GB/s}$ peak and $5$–$10\,\mathrm{TB/day}$ stored, or roughly $2.5\,\mathrm{PB}$ over the retention window:

$$V_{13\mathrm{mo}}\approx 395\ \mathrm{days}\times \frac{5\ \mathrm{TB/day}\times k}{5\text{--}10},\qquad k\in\{3,10\}$$

Ingestion bandwidth is purchasable; state is not so forgiving. A 24-hour exact dedupe window must remember $30$B identifiers at $3\times$ and $100$B at $10\times$ before Bloom-filter false positives are even considered, while sessionisation state grows with distinct users rather than events. Those two operators therefore break before Kafka disk does, especially if a new property such as full URL joins user, event and country in a rollup key. Query cost breaks next: $10$k dashboard queries/day is harmless against cubes, but if ad-hoc scans scale with data, each unpruned month scan reads ten times the bytes. Logs are the quiet multiplier — $50\,\mathrm{TB/day}$ before filtering becomes $150$ or $500\,\mathrm{TB/day}$ if service count and verbosity grow in step, dwarfing product events unless WARN-plus filtering and INFO sampling are enforced at the agent. The first corrective levers are shorter exact-dedupe windows backed by warehouse merge dedupe, sketch-only uniques, partition pruning budgets per query, and per-team ingestion quotas with chargeback.

### Drill: a bad checkout schema at peak

Rehearse a mobile release that emits `amount` as a localised string for `checkout_completed`, doubling quarantine volume during a sale. Detection is specific: quarantine rate above $0.5\%$ of accepted events for five minutes, schema-violation alerts naming one `schema_version`, stream watermark lag beyond $120$ seconds, and dashboard freshness breaching the one-minute target while raw Kafka lag stays flat — that combination separates a validation fault from a capacity fault. The data-platform on-call freezes promotion of that schema version, routes the offending version to quarantine without rejecting the whole batch, and keeps serving rollups from the last good version with a visible freshness banner. Rollback is a processor-version revert, not a data edit; once the client fix or a tolerant parser ships, quarantined and raw events replay into versioned rollup tables, late-window restatement covers seven days, and views swap atomically. Abort replay if reconciliation against warehouse recomputation differs by more than $0.1\%$ for checkout counts, because a fast but wrong funnel is worse than a labelled stale one.

### Rollout and ownership

Migrate event families one at a time, starting with low-volume internal events, then checkout. The tracking-plan owner in product analytics approves names and properties; data platform owns registry, ingestion and replay tooling; privacy engineering signs consent and PII blocklists; SRE owns lag and quarantine alerts; client teams own SDK buffering behaviour. Dual-write old and new schemas for fourteen days, compare counts daily, and only then retire the old version. Success means quarantine below $0.1\%$, duplicate rate after dedupe below $0.01\%$, dashboard p95 under $10$ seconds and cost per GB flat within $10\%$. Abort and return to the prior schema if PII appears in properties, consent-dropped events are stored, or count divergence exceeds $0.5\%$ for two consecutive days.

A subtler sensitivity is property cardinality rather than event count. Adding one high-cardinality dimension — say a campaign identifier with $2$M values — to a minute rollup can multiply cube cells even while raw volume is unchanged, turning a dashboard query that pruned to one date partition into a scan across hundreds of small Parquet files. Guard this with a pre-launch cardinality estimate from sampled events: if projected distinct dimension tuples exceed the cube budget, the property stays in the raw overflow column until a typed, aggregated design is reviewed. Deletion work scales similarly awkwardly. A single user erasure touching thirteen months of partitions is a row-delete and compaction job, but a regulatory request covering a whole country cohort becomes a rewrite of much of the $250\,\mathrm{TB}$ hot set; crypto-shredding per-user keys bounds that cost only if keys were separated from the start. Late mobile flushes after a holiday weekend are old by timestamp but new by arrival, so watermarks report event-time completeness and arrival backlog separately.

### Sources

- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/)

## Rubric and closing

Rubric: requirements/privacy (15), volume/compression/state maths (20), ingestion/schema/dedupe (25), stream rollups + lakehouse query design (20), identity/sessionisation (10), cost/failure handling (10).

Closing: "Events are validated against a schema registry at ingestion, deduped by event id, and landed raw as the source of truth in Kafka and then columnar object storage. Stream processors maintain rollups and sketches for minute-fresh dashboards; SQL over partitioned Parquet answers everything else, with replay fixing processing bugs. Consent and PII rules are enforced before storage, late mobile events restate within a stated window, and cardinality and query-scan guardrails keep cost proportional to value."
