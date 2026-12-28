---
title: Design LLM Observability and Telemetry Platform
group: AI System Design
order: 52
---
# Design LLM Observability and Telemetry Platform

> Hypothetical teaching numbers for case 52; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design observability for LLM applications: traces of prompts, tool calls, retrieval, generations; quality, latency, cost dashboards; alerting on drift and failures; debugging a bad answer in minutes. Objective: every production answer traceable to model, prompt version, retrieved chunks, and tools; cost per feature/user known daily; quality regressions alerted within an hour. Constraints: prompts contain personal/sensitive data; trace volume is large; sampling must not hide rare safety failures; teams use different frameworks and providers.

## Clarifying questions, with assumed answers

- Scale? Assume 100M LLM calls/day across 40 features, avg trace 15 KB with payloads.
- Retention? Assume hot searchable 14 days, aggregated metrics 13 months, sampled traces 90 days.
- Privacy? Assume PII redaction at ingestion, per-feature data classes, access-controlled trace viewing.
- Signals? Latency, tokens, cost, errors, feedback, judge scores on samples, drift metrics.

## Capacity maths

```text
Traces: 100M/day x 15 KB = 1.5 TB/day raw; too much to keep fully indexed
  tiered: metrics for 100% (aggregated), full traces sampled 5% + all errors/
  safety flags/feedback-negative = ~8M traces/day = 120 GB/day indexed
Ingestion: 100M spans/day ~1,200/s avg, 10k/s peak with retries
Judge sampling: 0.5% of calls scored by judge model = 500k/day
  at 1.5k tokens = 750M tokens/day; sample by feature risk, not uniformly
Cost attribution: tokens x price table by model/version; daily rollup by
  feature, team, user tier; price changes versioned
Alert latency: streaming aggregates 1-min windows; quality judge lag <1 h
```

Sampling policy is the design: 100% metrics, sampled traces, 100% capture of errors and safety events, so rare failures are never sampled away.

## API and schema

```text
SDK/OTel ingestion: spans with attributes
  llm.model, llm.prompt_version, llm.tokens_in/out, llm.cost, feature, tenant
  retrieval.chunk_ids, tool.name, tool.latency, safety.flags, feedback
GET /v1/traces/{trace_id} -> span tree, payloads (access-checked, redacted view)
GET /v1/metrics?feature=&window= -> latency p50/p95, cost, error, quality
POST /v1/alerts {feature, metric, threshold, window, owner}
GET /v1/cost?team=&day= -> tokens, cost by model/feature
```

```sql
trace_index(trace_id, feature, ts, model, prompt_version, status, cost, user_tier, sampled_reason)
spans(trace_id, span_id, parent_id, type, name, started_at, duration_ms, attributes JSONB)
metrics_1m(feature, minute, calls, errors, tokens_in, tokens_out, cost, latency_hist)
quality_samples(trace_id, judge_version, scores JSONB, sampled_at)
```

Payloads (prompt/response text) stored separately from index metadata, encrypted, with stricter access and shorter retention.

## Diagram

```text
Apps/gateway --OpenTelemetry--> ingestion (validate, PII redact,
  cost enrich from versioned price table) -> streaming aggregates
Sampling: 100% metrics; traces = errors/safety/negative/high-cost
  + random sample per feature -> hot index + payload object store
Dashboards/alerts: latency, cost, refusal, judge-score, drift
```

## Architecture

Instrumentation via OpenTelemetry with LLM semantic conventions; SDKs for major frameworks plus gateway-level capture for teams that cannot instrument (provider proxy logs calls). Ingestion pipeline validates, redacts PII (pattern plus classifier), enriches with cost from versioned price table, computes streaming aggregates, and routes traces by sampling policy: keep all errors, safety flags, negative feedback, high-cost outliers, plus random sample per feature. Storage tiers: hot columnar/search for trace index, object storage for payloads, warehouse for long-term aggregates.

Product layer: feature dashboards (latency, cost, quality, drift), trace viewer showing prompt, retrieved chunks with scores, tool calls, generation, judge scores; diff view between prompt/model versions; alerting on error rate, TTFT, cost anomaly, refusal rate, judge-score drop, input distribution drift (embedding centroid shift, language mix). Feedback joins traces by id; failure mining exports candidate eval cases to the evals platform. Access control: trace payload viewing requires feature-team membership and is audit-logged; redacted view default.

Quality monitoring without ground truth: judge sampling with calibrated rubric, heuristic checks (format validity, citation presence, refusal patterns), user feedback rates, task completion where defined. Drift alerts compare current window to baseline with statistical thresholds, not fixed percentages that fire on volume changes.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| OTel-based platform, tiered sampling (recommended) | Many features/providers, privacy control | Single app: vendor SDK faster |
| Buy LLM observability vendor | Fast start, polished UI | Payload data leaves boundary, cost at 100M calls/day |
| Logs + dashboards only (generic APM) | Already paid for | No prompt/retrieval/judge semantics; debugging blind |

## Scaling and failure handling

Ingestion is append-only and backpressured: SDK buffers and drops payload sampling first, never blocks the application. Pipeline lag alarms; dashboards show data freshness. Regional ingestion with residency routing for payloads. Cost-table errors corrected by reprocessing aggregates from token counts, since tokens are stored raw. Sampling rates adjustable per feature during incidents (capture 100% for one feature temporarily).

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Ingestion | Kinesis/MSK + ECS | Pub/Sub + Dataflow/GKE | Event Hubs + AKS |
| Trace index | OpenSearch | BigQuery + custom search | Azure Data Explorer/AI Search |
| Payload store | S3 encrypted | GCS encrypted | Blob encrypted |
| Dashboards/alerts | Grafana/CloudWatch | Grafana/Cloud Monitoring | Grafana/Azure Monitor |

OpenTelemetry format is the portability guarantee; storage backends can change.

## Traps

- Storing all payloads forever, unredacted, broadly accessible; privacy incident waiting.
- Uniform random sampling that discards the rare safety failures you most need.
- Cost computed with today's prices for last quarter; price table must be versioned.
- Alerts on raw volume instead of rates/drift; every launch pages someone.
- Trace viewer without retrieval/tool spans; bad answer cannot be diagnosed.

## Follow-ups, with answers

**Support escalates one bad answer.** Trace id from feedback/support tool opens full span tree: prompt version, chunks retrieved, tool outputs, model, judge score. Fix is targeted (retrieval, prompt, tool) with eval case added.

**Cost doubled overnight for a feature.** Cost anomaly alert with breakdown by model, prompt version, user tier, tokens/call; usual causes: prompt change inflating context, retry loop, traffic mix shift.

**Judge scores drop but feedback stable.** Check judge version/drift and sample mix before declaring product regression; compare heuristic and feedback signals.

**Privacy team asks who viewed traces.** Payload access audit log by user/feature/trace; redacted default means most debugging never touches raw text.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: sampling fractions must shrink as volume grows

At $3\times$ the platform ingests 300M calls/day: raw traces would be 4.5 TB/day, the current policy keeps about 24M traces/day or 360 GB/day indexed, ingestion peaks near 30k spans/s, and judge sampling at 0.5% means 1.5M scored calls/day consuming roughly 2.25B judge tokens. At $10\times$ it is 1B calls/day, 15 TB/day raw, about 80M kept traces and 1.2 TB/day indexed under unchanged fractions, 100k spans/s at peak, and 5M judge calls/day at about 7.5B tokens. Fourteen days of hot retention turns the indexed tier from roughly 1.7 TB into about 5 TB at $3\times$ and 17 TB at $10\times$, before replication. The arithmetic that matters is which quantities are capped absolutely rather than proportionally:

$$\text{kept traces/day} = \text{calls} \times (\text{error} + \text{safety} + \text{negative} + \text{random sample}) \approx 10^9 \times 8\% = 80\text{M}.$$

Errors and safety flags must stay at 100% capture, so the random sample is the shock absorber: holding judge spend flat at $10\times$ means the judged fraction falls from 0.5% to 0.05%, which preserves headline quality tracking but starves small features and rare language slices of signal unless sampling is stratified by feature risk. What breaks first is judge cost, then hot-index cardinality — feature × model × prompt version × tenant dimensions explode as teams multiply — then PII redaction throughput, since pattern-plus-classifier redaction runs on every payload before sampling decisions can discard it. Privacy risk also scales with kept payloads, not calls: 80M retained traces/day is a breach-impact problem even if each is individually redacted. The design response is explicit budgets per feature for kept traces and judge calls, with sampling rates computed from budget divided by volume rather than fixed percentages.

### Failure drill: redaction misses a new PII format

Monthly, seed synthetic traffic containing novel personal-data formats — a new national ID pattern, card numbers split across tool-call arguments, addresses embedded in retrieved chunks — through ingestion in a test tenant, then search the hot index and payload store for the seeded values. Detection: redaction recall on the seeded set, classifier confidence distribution shifts, and canary strings appearing in any stored payload. Thresholds are strict: a single seeded identifier retrievable in clear text fails the drill; redaction recall below 99.5% on the seeded corpus blocks new feature onboarding. Response path: tighten the affected feature to metadata-only capture (no payloads) while patterns and classifier are updated, purge and reprocess the affected retention window, and notify the privacy owner with the list of traces and viewers from the access audit log. Rollback means reverting the redaction model or pattern set that regressed; degradation means payload capture off, metrics and aggregates continuing so dashboards stay alive. Pass criteria: seeded values unfindable after remediation, purge verified by rescan, access-log review completed within one business day, and the new format added permanently to the seeded corpus.

### Rollout and operating plan

Phase 0 (observability team): OTel ingestion, streaming aggregates and cost attribution for the five highest-traffic features, payloads off. Phase 1 (privacy owner plus feature teams): redacted payload capture with the tiered sampling policy, trace viewer with access audit. Phase 2 (quality owner): judge sampling stratified by feature risk, drift alerts with statistical thresholds, failure-mining export to the evals platform. Phase 3 (platform team): remaining features onboarded by SDK or gateway capture, per-feature kept-trace and judge budgets enforced. Named owners: ingestion on-call, privacy/data-protection owner, cost-attribution owner for the versioned price table, quality-monitoring owner. Success gates: ingestion lag p95 under 2 minutes with freshness shown on dashboards, cost attribution reconciling to provider invoices within 2% monthly, quality alerts firing within one hour of an injected regression in game days, and zero unredacted seeded PII in monthly drills. Abort criteria: payload access audit gaps, redaction drill failure, or judge spend exceeding its budget two weeks running — each pauses payload capture expansion, not metrics.

### Sources

- [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OpenTelemetry specification](https://opentelemetry.io/docs/specs/otel/)

## Rubric

Sampling/tiering maths 25; trace model completeness 20; privacy/redaction/access 20; quality/drift alerting 20; cost attribution 15.

## 60-90 second closing

"OpenTelemetry traces for every call, metrics aggregated for 100% of traffic, full payloads kept for errors, safety flags, negative feedback, and a per-feature random sample — roughly 8M of a hypothetical 100M daily calls — with PII redaction and access-controlled viewing. Dashboards join latency, versioned-price cost, judge-sampled quality, and drift so a regression alerts within the hour and a single bad answer opens as a complete span tree. Failure mining feeds the evals platform, closing the loop."
