---
title: Design Real-Time Fraud & Risk AI for Fintech Payments
group: AI System Design
order: 56
---
# Design Real-Time Fraud & Risk AI for Fintech Payments

> Hypothetical teaching numbers for case 56; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design AI fraud and risk for a fintech: account opening (KYC/synthetic identity), payments, card spending, account takeover, money-mule detection, with real-time decisions and analyst case management. Objective: fraud losses under 10 bps of volume, good-user friction (challenges/declines) under 1%, decisions in 150 ms p99 for payments, every adverse decision explainable. Constraints: attackers use AI-generated documents and deepfake liveness bypass attempts; labels delayed and partial; regulators require fair-lending-style bias testing even for fraud models; growth team wants instant onboarding.

## Clarifying questions, with assumed answers

- Scale? Assume 5M users, 2M payments/day, 50k account openings/day, avg payment $60.
- Loss/friction today? Assume fraud 14 bps, challenge rate 2.5%, manual review 3% of openings.
- Products? Wallet/UPI-style payments plus cards; mule accounts are a known abuse.
- Decision points? Onboarding, login/device change, payee addition, payment, withdrawal.

## Capacity maths

```text
Payments scoring: 2M/day = 23/s avg, peak 300/s; budget 150 ms p99
  feature reads per payment ~60 -> 18k reads/s peak (in-memory)
Onboarding: 50k/day, document+liveness checks 5-20 s async acceptable,
  decision synchronous where possible, review queue for grey zone
Value: 2M x $60 = $120M/day; fraud 14 bps = $168k/day; target 10 bps
  saves $48k/day; challenge friction: 1% of good payments challenged,
  30% abandon -> 6k lost payments/day, margin cost must be counted
Graph: 5M users, devices/payees edges ~40M; mule detection on streaming
  graph features (fan-in/fan-out, account age, pass-through ratio)
Review capacity: analysts 40, cases 15/day each = 600 cases/day;
  alert generation must prioritise by expected loss, not score alone
```

Analyst capacity is a hard constraint in the design: alert thresholds are set so expected-loss-ranked cases fit 600/day, with auto-actions for the clear tail.

## API and schema

```text
POST /v1/risk/evaluate {event_type, user_id, device_id, amount, payee_id, context}
  -> {decision: allow|challenge|review|block, score, reason_codes[], case_id?}
POST /v1/onboarding/verify {documents[], liveness_ref, device_id} -> risk tier
GET  /v1/cases?queue=&priority=   POST /v1/cases/{id}/disposition {label, action}
POST /v1/labels {entity, label, source, ts}  -- chargebacks, analyst, law-enforcement
```

```sql
risk_events(event_id, user_id, type, amount_minor, score, decision, reasons, ts)
entities(user_id, kyc_tier, account_age_days, risk_tier, device_ids[], status)
graph_edges(src_type, src_id, dst_type, dst_id, relation, first_seen, last_seen, count)
cases(case_id, entity, priority_expected_loss, state, assignee, disposition, sla_due)
labels(entity_type, entity_id, label, source, labelled_at)
```

Reason codes are generated from top contributing features mapped to plain language, stored with the decision for support and regulators.

## Diagram

```text
Onboarding: doc/liveness checks + identity graph -> risk-tier limits
Session: device/behaviour signals -> step-up auth when risky
Payment -> feature store (velocity, payee age) -> rules + ML score
  -> allow / challenge / review / block (expected-loss policy)
Graph stream: fan-in, pass-through, dormancy-burst -> analyst cases
```

## Architecture

Layered defence by decision point. Onboarding: document authenticity (template/forgery models), liveness with deepfake detection, identity graph checks (same document/device/address across accounts), bureau/watchlist screening, risk-tiered limits for new accounts (low initial caps rising with good behaviour). Session risk: device fingerprint, behavioural biometrics, impossible travel, credential-stuffing signals feed step-up auth. Payment risk: real-time feature store (velocity, payee age, amount anomaly versus user history), gradient-boosted model plus rules for known attack patterns, policy layer converting score/amount/tier to allow/challenge/review/block using expected-loss maths.

Mule/AML detection is graph-and-behaviour: streaming features for fan-in from many senders, rapid pass-through (in-out within minutes, balance near zero), dormancy then burst; cases generated with network visualisation for analysts, account restrictions graduated (limit, freeze, exit) with due-process notices. Model lifecycle: training on matured labels, champion/challenger, drift and bias monitoring by segment (age, region, device class) with fairness reports; adversarial testing with synthetic attack simulations quarterly.

Case management prioritises by expected loss and SLA; analyst dispositions become labels; automation handles clear fraud (confirmed mule network) and clear good (trusted payee, normal pattern) so humans see the ambiguous middle. Feedback to product: friction metrics by segment reviewed jointly with growth, threshold changes are experiments with loss/friction readout.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Layered models + rules + graph + cases (recommended) | Multiple attack types, regulated | Tiny fintech: vendor suite first |
| Vendor risk suite end-to-end | Speed, shared fraud signals | Cost, control, data sharing terms |
| Rules only | Very low volume, simple product | Adaptive attackers, mule networks invisible |

Shared consortium signals (device/account reputation) complement internal models in all options.

## Scaling and failure handling

Scoring stateless in-region; feature store replicated; timeout policy by amount/tier (small trusted allow, large/new challenge). Attack surge: emergency rules, tightened new-account limits, challenge threshold lowered for affected segment, analyst surge queue by expected loss. Model service outage degrades to rules plus limits, alarmed. Label pipeline delay monitored; stale labels freeze threshold auto-tuning.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Scoring/features | EKS + ElastiCache/DynamoDB | GKE + Memorystore/Bigtable | AKS + Redis/Cosmos DB |
| Graph/stream | MSK + Neptune/custom | Pub/Sub + Dataflow, graph on BigQuery/custom | Event Hubs + Cosmos Gremlin/custom |
| Document/liveness AI | Rekognition + custom models | Document AI + custom | AI Vision/Document Intelligence + custom |
| Cases | ECS + RDS | Cloud Run + Cloud SQL | Container Apps + Azure Postgres |

Keep scoring in-region with payments; document images processed in residency boundary.

## Traps

- Optimising fraud bps while friction quietly kills growth; joint loss-plus-friction objective.
- New-account instant high limits; mule farms monetise before labels arrive.
- Alerts generated by score alone, drowning 600-case/day analyst capacity.
- Bias testing skipped because "it is only fraud"; proxy discrimination still harms and regulators ask.
- Deepfake/document checks as single gate without graph and behaviour layers.

## Follow-ups, with answers

**Mule network onboarding 5k accounts/week.** Graph signals: shared devices/addresses, document template clusters, immediate fan-in behaviour; tighten new-account limits, bulk-review cluster, share signals to consortium.

**Challenge rate doubled after model release.** Segment by reason codes and user cohort; check feature pipeline break versus true risk; rollback challenger if friction without loss benefit.

**Regulator asks why a user was blocked.** Reason codes, feature snapshot, model version, and case notes reconstruct the decision; appeal path with human review exists.

**Growth wants onboarding under 2 minutes for all.** Risk-tiered: low-risk instant with limits, grey zone step-up/review; show loss/friction trade-off by tier with experiment data.

## Rubric

Layered defence across lifecycle 25; expected-loss policy and friction maths 20; graph/mule detection 20; case capacity prioritisation 15; explainability/bias governance 20.

## 60-90 second closing

"Defence in layers: onboarding document, liveness, and identity-graph checks with risk-tiered limits; session and payment scoring over in-memory velocity features inside 150 ms; graph behaviour for mule networks; and case management prioritised by expected loss to fit analyst capacity. Policy converts score and amount into allow, challenge, review, or block, counting friction cost alongside fraud loss — at a hypothetical $120M a day, moving 14 to 10 bps is worth $48k daily, but only if good-user challenges stay under 1%."
