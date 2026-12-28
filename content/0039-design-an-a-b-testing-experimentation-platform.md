---
title: Design an A/B Testing / Experimentation Platform
group: Core System Design
order: 39
---
# Design an A/B Testing / Experimentation Platform

> Hypothetical teaching numbers for case 39; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design experimentation for a consumer product: assign users to variants, log exposures and outcomes, analyse with correct statistics, guard against peeking and interference. Objective: assignment adds under 5 ms, results trustworthy enough to ship/kill on, 200 concurrent experiments without collisions. Constraints: users span devices; some experiments affect shared resources (marketplace supply, social graph) where user-level randomisation leaks; leadership wants daily readouts, statistics wants fixed horizons.

## Clarifying questions, with assumed answers

- Scale? Assume 80M MAU, 200 concurrent experiments, 10B exposure/outcome events/day.
- Randomisation unit? User by default; cluster/geo for marketplace and network effects.
- Primary metrics? Conversion, retention, revenue per user; guardrails latency, crashes, complaints.
- Decision process? Pre-registered hypothesis, MDE, duration; ship decision reviewed weekly.

## Capacity maths

```text
Assignment: hash(user_id, experiment_id) -> bucket 0..9999; stateless, cached
  config; 50k assignment checks/s peak, each <1 ms locally via SDK
Events: 10B/day = 116k/s avg; exposure logging sampled/deduped per user-day
  -> ~800M exposure rows/day stored columnar
Power: baseline conversion 5%, MDE 0.1 pp (2% relative), alpha .05, power .8
  n per arm ~= 16 x p(1-p) / delta^2 = 16 x .0475 / .000001 = 760k users/arm
  -> at 2M eligible users/day, ~1 day traffic per arm; retention metrics need weeks
Multiple testing: 200 experiments x 20 metrics -> false positives guaranteed
  without correction/FDR control on secondary metrics
```

The power calculation is a product feature: the platform should refuse to launch an experiment whose MDE is undetectable in its planned duration, or force the owner to widen MDE/duration explicitly.

## API and schema

```text
SDK: getVariant(experiment_key, user_context) -> variant (local hash, cached config)
POST /v1/experiments {key, hypothesis, primary_metric, mde, unit, layers, ramp_plan}
POST /v1/experiments/{id}/ramp {pct}   POST /v1/experiments/{id}/stop {decision}
GET  /v1/experiments/{id}/results -> effect, CI, SRM check, guardrails, segments
```

```sql
experiments(id, key, owner, unit, layer_id, status, primary_metric, mde, started_at)
allocations(experiment_id, bucket_start, bucket_end, variant, ramp_pct)
exposures(user_id, experiment_id, variant, first_exposed_ts, context)
metric_daily(experiment_id, variant, date, users, conversions, revenue_minor, ...)
```

Exposure is logged once per user per experiment (first exposure) plus daily actives; analysing per-event instead of per-user inflates significance.

## Diagram

```text
SDK: hash(user, experiment) -> bucket (offline from cached config)
Config svc --signed allocations/targeting--> SDKs (1-min refresh)
Exposures + outcomes -> warehouse join -> metric registry (one def)
Analysis: per-user aggregates -> effect + CI, CUPED, SRM checks
Launch gate: power/MDE check before an experiment may start
```

## Architecture

Assignment via deterministic hashing into layers: mutually exclusive layers for experiments that must not overlap, orthogonal layers where interaction is acceptable and measured. SDKs embed the hash and fetch signed config (allocations, targeting) every minute; assignment works offline from cache, so experimentation never blocks product rendering. Targeting (country, app version, segment) evaluated before bucketing, with eligibility logged to detect sample-ratio mismatch.

Event pipeline joins exposures to outcomes in the warehouse; metrics are defined once in a metric registry (SQL with owner, grain, and variance-reduction eligibility) so two teams cannot compute "conversion" differently. Analysis engine computes per-user aggregates, then effect with confidence intervals, CUPED variance reduction using pre-experiment covariates (typically 20-50% variance cut, equivalent to doubling sample), sequential testing boundaries if daily peeking is allowed, and SRM chi-square check that blocks result display when allocation is broken. Guardrail metrics run on a faster path with alerting; a crash-rate regression auto-pauses ramp.

Ramp workflow: 1% -> 10% -> 50% with minimum dwell and automated checks at each step; kill switch reverts config in under a minute. Interference handling: marketplace experiments randomise by geo/cluster with switchback designs where supply is shared; social features use cluster randomisation on graph communities. Results UI shows effect, CI, power achieved, and decision recommendation, not just p-values.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Hash bucketing + layers + metric registry (recommended) | Many teams, many concurrent tests | Single team, few tests: spreadsheet suffices |
| Buy experimentation vendor | Fast start, standard web product | Custom units (geo/cluster), data residency, cost at 10B events/day |
| Feature-flag tool only, analyse manually | Flags already exist | Statistics errors, peeking, SRM undetected |

## Scaling and failure handling

Config distribution via CDN; SDK failure defaults to control variant, never to a broken experience. Event loss is monitored by comparing exposure counts to assignment expectations; a pipeline gap marks results provisional. Warehouse cost controlled by pre-aggregating metric_daily and keeping raw events in cheap columnar storage with TTL. Experiment collisions are prevented by layer allocation service with transactional bucket claims.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Config/SDK delivery | CloudFront + S3, AppConfig | Cloud CDN + GCS | Front Door + Blob |
| Event ingestion | Kinesis/MSK | Pub/Sub | Event Hubs |
| Warehouse/analysis | Redshift/Athena + EMR | BigQuery + Dataflow | Fabric (Synapse for existing estates) |
| Service tier | ECS/EKS | GKE/Cloud Run | AKS/Container Apps |

Metrics definitions and assignment hash must be portable; vendor lock-in there corrupts historical comparability.

## Traps

- Peeking daily and stopping on significance; false-positive rate balloons without sequential boundaries.
- Analysing events instead of users; heavy users dominate and CIs shrink fictitiously.
- No SRM check; a logging bug in one variant looks like a product effect.
- User-level randomisation in a marketplace where treated buyers consume control sellers' supply.
- Launching underpowered tests and calling "no significant difference" a null result.

## Follow-ups, with answers

**Result is significant on day 2, owner wants to ship.** Check pre-registered duration and sequential boundary; early effects are novelty-biased. If boundary crossed under the sequential design, shipping is legitimate; otherwise wait.

**SRM alarm fires: 52/48 split.** Stop analysis, find assignment or logging asymmetry (bot filtering, app version targeting, redirect loss); results are invalid until explained, not adjusted away.

**Experiment affects both buyers and sellers.** Switch to geo/cluster randomisation or switchbacks; accept larger variance and longer duration as the price of a clean estimate.

**Leadership asks why CUPED changed the result.** It uses pre-experiment behaviour to remove predictable variance; point estimate barely moves, CI narrows. Show both raw and adjusted.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: events and collisions, not hashing

Assignment hashing scales almost free; everything downstream does not. At $3\times$ volume the platform ingests $30$B events/day, about $350{,}000$/s on average, stores roughly $2.4$B deduplicated exposure rows/day, and fields $150{,}000$ assignment checks/s, still trivial for SDK-local hashing. If MAU also triples to $240$M, the $760{,}000$-users-per-arm requirement for a $0.1$-point MDE on $5\%$ conversion is met in hours, so statistical power stops being the constraint and experiment collisions take over: $600$ concurrent tests exhaust mutually exclusive layers, forcing either smaller allocations, longer queues for layer space, or orthogonal designs whose interactions nobody has power to estimate. At $10\times$ — $100$B events/day, $1.16$M/s average before peaks, $8$B exposure rows/day, $2{,}000$ experiments across $20$ metrics each — warehouse scan cost and false-discovery control break first. Forty thousand experiment-metric pairs guarantee impressive-looking noise; without FDR control on secondaries and pre-registered primaries, the platform manufactures wins. Pre-aggregation into `metric_daily`, CUPED, and exposure deduplication are therefore cost controls as much as statistical ones, and raw-event retention must shrink as volume grows.

$$n_{arm} \approx \frac{16\,p(1-p)}{\delta^2} = \frac{16 \times 0.0475}{0.001^2} \approx 760{,}000$$

Halving the MDE $\delta$ quadruples $n_{arm}$; no pipeline optimisation rescues an experiment whose detectable effect was never affordable.

### Failure drill: SRM from a variant-specific logging bug

Inject, in a staging experiment, a redirect that drops $4\%$ of treatment exposures, producing a $52/48$ split. The SRM chi-square check must block result display within one analysis cycle, guardrail dashboards must show exposure counts diverging from assignment expectations by more than $0.5\%$, and the owner must receive a provisional-results banner rather than a clean readout. Response is to pause ramp, keep assignment running only if user experience is unaffected, and hunt asymmetry across app versions, bot filtering and redirect paths; results are never repaired by reweighting away an unexplained split. Rollback means reverting the faulty client or logging change, discarding the contaminated window, and restarting the experiment clock with a new allocation epoch so pre- and post-fix users are not pooled. The drill passes if no ship decision can be taken from the UI while SRM is red and if time-to-explanation is under one working day. A platform that lets an owner override SRM with a comment has a social failure mode, so override requires experimentation-team approval recorded on the experiment.

### Rollout and ownership

Introduce the platform behind existing flags: first mirror assignment and exposure logging for ten running experiments and reconcile counts, then enforce power checks at launch, then move analysis to the metric registry, and only then grant ramp and kill-switch control. The experimentation team owns assignment, layers and statistical methods; product teams own hypotheses, MDEs and decisions; data engineering owns event pipelines and warehouse cost. Success metrics are assignment latency under $5$ ms added, config propagation under one minute, SRM checks on every readout, and a falling share of experiments launched underpowered. Abort criteria for a migration wave include exposure reconciliation differing by more than $0.1\%$, guardrail alerting delayed beyond fifteen minutes, or metric-registry definitions disagreeing with legacy queries beyond rounding. Kill-switch drills run monthly, because a one-minute revert that has never been exercised is a hope, and leadership readouts keep showing confidence intervals and achieved power so daily peeking stays honest.

Layer capacity deserves the same forward planning as event volume. If each mutually exclusive layer supports a fixed bucket budget, the queue for experiment slots becomes a product bottleneck that teams route around with unregistered flags, destroying the very controls the platform exists to provide. Publishing layer occupancy, expected wait and interaction risk by surface lets owners choose smaller allocations or orthogonal designs deliberately instead of discovering collisions at launch review.

### Sources

- [Deng et al., CUPED variance reduction (WSDM 2013)](https://www.exp-platform.com/Documents/2013-02-CUPED-ImprovingSensitivityOfControlledExperiments.pdf)
- [Microsoft Research, deep dive into variance reduction](https://www.microsoft.com/en-us/research/articles/deep-dive-into-variance-reduction/)

## Rubric

Assignment and layering design 20; power/MDE maths 20; analysis correctness (SRM, peeking, CUPED) 25; interference handling 20; ramp/kill safety 15.

## 60-90 second closing

"Deterministic hash assignment in mutually exclusive layers, SDKs that never block rendering, exposures logged per user, and metrics defined once in a registry. The platform enforces power at launch — a 0.1-point MDE on 5% conversion needs roughly 760k users per arm — and analysis uses CUPED, SRM checks, and sequential boundaries so daily readouts do not manufacture false wins. Marketplace and social experiments randomise by cluster or geo because user-level assignment leaks. Ramps are staged with guardrail auto-pause and a one-minute kill switch."
