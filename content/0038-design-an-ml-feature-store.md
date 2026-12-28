---
title: Design an ML Feature Store
group: Core System Design
order: 38
---
# Design an ML Feature Store

> Hypothetical teaching numbers for case 38; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a feature store serving online inference and offline training from the same definitions, so training-serving skew is eliminated by construction. Objective: p99 online read under 10 ms for a feature vector, point-in-time correct training sets generated in hours not days, feature freshness SLOs per feature. Constraints: features range from static attributes to 1-minute streaming aggregates; dozens of teams publish features; some features contain personal data with retention limits.

## Clarifying questions, with assumed answers

- Scale? Assume 300 features, 50 models, online reads 20k vectors/s peak, entities: user, merchant, device, item.
- Freshness classes? Assume batch daily, hourly, and streaming under 1 minute.
- Who writes features? Data/ML teams via declarative definitions, reviewed like code.
- Backfill needs? New feature needs 180 days of history for training.

## Capacity maths

```text
Online reads: 20k/s x 300 features; fetching individually = 6M reads/s (too much)
  -> materialise per-entity feature vectors, one read per entity per request
Vector size: 300 features x ~16 bytes avg = ~5 KB/entity; 100M users = 500 GB
  online store, sharded, replicated x2 = 1 TB RAM/SSD tier
Streaming updates: 50M events/day feeding aggregates = ~600/s avg, 5k/s peak
Training set: 100M rows x 300 features = 30B values; columnar ~120 GB per dataset
Backfill: 180 days x 50M events = 9B events replayed -> batch compute, hours
```

The materialised-vector decision is the design: online serving reads one blob per entity, updated by whichever pipeline owns each feature, instead of joining 300 sources at request time.

## API and schema

```text
POST /v1/features            {name, entity, dtype, definition_sql|stream_expr,
                              freshness_slo, owner, pii_class, ttl}
GET  /v1/online/{entity}/{id}?features=a,b,c   -> {values, as_of, stale_flags}
POST /v1/training-sets      {entities_ref, feature_list, label_ref, as_of_range}
     -> dataset_uri with point-in-time joins applied
GET  /v1/features/{name}/quality  -> null rate, drift, freshness, lineage
```

```sql
feature_definitions(name, version, entity, definition, owner, freshness_slo, pii_class)
feature_values_online(entity_type, entity_id, vector_blob, updated_at, version_map)
feature_history(entity_type, entity_id, feature, value, event_ts, ingestion_ts)
materialisation_jobs(job_id, feature, window, state, rows_written, started_at)
```

History table is append-only with both event time and ingestion time; point-in-time joins use event time but only values ingested before the label timestamp when simulating production availability.

## Diagram

```text
Feature definition (once, as code) --+-- batch engine -> offline
                                      |    lakehouse (history)
                                      +-- stream engine -> online KV
                                           (materialised vectors)
Training builder: entity/label spine + as-of joins -> dataset+manifest
Online read: one vector per entity (no 300-way join at request time)
```

## Architecture

One definition, two executions. A feature is declared once (SQL for batch, stream expression for real-time, or a Python transform for both where the engine allows); the platform compiles it to the batch engine (Spark-class) for offline history and to the streaming engine (Flink-class) or scheduled materialiser for online values. Shared definition plus shared transform code is what removes skew; two hand-written implementations will drift no matter how careful the review.

Offline store is a lakehouse table partitioned by date and entity, storing feature history for training-set generation. Training-set builder takes an entity/label spine (entity_id, label, label_ts) and performs as-of joins per feature, outputting columnar files with a manifest recording feature versions. Online store is a sharded key-value store holding materialised vectors; materialisation jobs merge updated features into the vector with per-feature timestamps so staleness is visible per feature, not per vector. Streaming features (velocity counts, last-event recency) update the online vector within a minute and also land in history for training.

Governance: feature registry with owner, description, PII class, and deprecation flow; quality monitors check null rate, distribution drift (PSI), and freshness against SLO, alerting the owning team. Access control by PII class; retention jobs delete history past TTL and propagate to online vectors. Schema evolution: new feature version writes alongside old until models migrate; breaking changes require a new name, never silent redefinition.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Unified definitions, dual execution (recommended) | Many models, skew has bitten before | One model, one team: overhead not repaid |
| Per-model pipelines + shared online cache | Fast start, few models | Skew and duplicated logic compound |
| Buy managed feature store | Small team, standard sources | Streaming custom transforms, cost at 20k reads/s |

## Scaling and failure handling

Online store shards by entity hash; hot entities (celebrity merchant) replicated and cached at serving tier. Materialisation lag: serving returns last value with stale flag; models are trained with missing/stale augmentation so degradation is graceful. Backfill storms are quota-limited so training-set generation does not starve daily materialisation. A bad feature deploy rolls back by version pointer; online vectors carry version_map so mixed versions are detectable.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Online store | DynamoDB / ElastiCache | Bigtable / Memorystore | Cosmos DB / Redis |
| Offline lakehouse | S3 + Glue/Iceberg | GCS + BigQuery | ADLS + Fabric |
| Streaming | MSK + Amazon Managed Service for Apache Flink | Pub/Sub + Dataflow | Event Hubs + Stream Analytics |
| Batch compute | EMR / Glue | Dataproc / BigQuery | Fabric / Databricks |

Keep definitions in git, not in a vendor UI; the registry is code-reviewed.

## Traps

- Two implementations of the same feature (SQL for training, service code online) — skew guaranteed.
- Point-in-time joins using ingestion time only, leaking future information into training.
- Serving 300 individual feature reads per request instead of a materialised vector.
- No per-feature freshness: one stale streaming feature hides inside a fresh-looking vector.
- Redefining a feature in place; every model trained on the old meaning silently breaks.

## Follow-ups, with answers

**Model performance drops in production but offline metrics were fine.** First suspect skew: compare online-served values logged at inference against offline-recomputed values for the same entities/timestamps; diff by feature to find the drifting definition.

**A team needs a feature with 5-second freshness.** Streaming aggregate with state store, priced by state size; check whether the model actually gains from 5 s versus 1 min before paying for it.

**Backfill for a new feature takes 3 days.** Parallelise by date partition, sample entities for first training iteration, and cache intermediate aggregates; set backfill SLOs in the registry.

**Personal data deletion request arrives.** Retention/DSR job deletes history rows and online vector fields for the entity, with audit log; feature definitions carry PII class so scope is known in advance.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: vectors, joins and write amplification

Scale reads, entities and events by $3\times$: online traffic becomes $60{,}000$ vectors/s, $300$M users at $5$ KB each need $1.5$ TB before replication and $3$ TB with two copies, streaming peaks near $15{,}000$ events/s, and a $100$M-row training extract grows from roughly $120$ GB to $360$ GB if rows triple with the population. That is uncomfortable but purchasable. The sharper edge is feature count: at $900$ features the vector is about $15$ KB, so the same $100$M users occupy $1.5$ TB per copy and every materialisation merge rewrites a larger blob, turning small streaming updates into write amplification. At $10\times$ — $200{,}000$ reads/s, $1$B entities, $5$ TB per copy, $500$M events/day and a $90$B-event, $180$-day backfill — the online store is no longer the first failure. Point-in-time joins shuffle tens of billions of values, backfills contend with daily materialisation for the same lakehouse compute, and hot merchants concentrate reads and updates on a few shards. Per-feature storage with vector assembly at read time, or splitting vectors by freshness class so a one-minute velocity feature does not rewrite static attributes, becomes necessary despite the original one-blob elegance.

$$Storage_{online} \approx E \times F \times 16\ \mathrm{bytes} \times R$$

With entities $E$, features $F$ and replicas $R$, the formula shows why adding features is a serving-cost decision, not merely a modelling one.

### Failure drill: streaming aggregates silently double-count

Run a game day in which a replayed event partition makes velocity features count each transaction twice for thirty minutes. Detection thresholds: online-versus-offline sampled diff for the affected features exceeds $0.5\%$ of entities, PSI drift crosses $0.2$ within an hour, or freshness looks healthy while value distribution shifts — the dangerous combination. The feature owner and serving on-call first pin models to the previous feature version through the version pointer, then mark the bad window in history so training-set generation excludes or corrects it rather than learning from poisoned labels. Serving degrades to last-known-good values with stale flags; models trained with missing-value augmentation absorb this, and any model that cannot is rolled back to its prior feature list. Replay is idempotent by event id before aggregates resume, and the drill passes only if the diff detector fires before a downstream model's score distribution moves more than $1\%$. If detection relies on a human noticing, the fix is automated skew comparison at inference logging, sampled continuously, not a bigger dashboard.

### Rollout and ownership

Migrate feature by feature, not platform-wide: register the definition, backfill $180$ days, shadow-materialise online values without serving them, compare against the legacy pipeline for seven days, then flip one model, then its siblings. Data platform owns registry, materialisation and online store; feature-owning teams own definitions, freshness SLOs and drift response; model owners own stale-value tolerance. Success gates are p99 vector read under $10$ ms, point-in-time dataset build inside the agreed hours, null-rate and PSI inside feature-specific bands, and online-offline diff below $0.1\%$ on sampled entities. Abort a feature migration if backfill misses its window twice, freshness breaches its class SLO for three consecutive hours, or PII retention deletion cannot be demonstrated in both history and online vectors. Deprecated features stay readable until every consuming model version is retired, because deleting a definition that a rollback model needs converts a routine revert into an outage.

Feature freshness classes need separate sensitivity treatment too. Moving a feature from hourly to one-minute streaming multiplies its materialisation writes by about sixty while barely changing read cost, and stateful aggregates retain window state per entity whether or not models use it. Registry reviews should therefore price freshness explicitly, showing owners the write and state cost of each class before approval, and revisit features whose models show no measurable gain from fresher values.

### Sources

- [Feast feature store documentation](https://docs.feast.dev/)
- [Apache Flink project and streaming documentation](https://flink.apache.org/)

## Rubric

Skew elimination via single definition 25; point-in-time correctness 25; online serving maths 20; freshness/quality governance 15; failure and staleness handling 15.

## 60-90 second closing

"Declare each feature once and compile it to batch for history and streaming or scheduled materialisation for online vectors; serve one materialised blob per entity so 20k requests a second do not become 6M feature reads. Training sets are as-of joins against append-only history with event and ingestion timestamps, which is what makes them point-in-time correct. Per-feature freshness, drift monitors, and versioned definitions with owners keep 300 features from becoming 300 liabilities."
