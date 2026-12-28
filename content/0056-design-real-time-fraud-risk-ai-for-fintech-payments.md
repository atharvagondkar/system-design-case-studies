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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: analysts and the identity graph break before scoring

Scoring is the easy axis. At $3\times$ volume — 6M payments/day, 150k openings/day — peak scoring rises from 300/s to about 900/s and the roughly 60 feature reads per payment become 54k reads/s; at $10\times$ those figures are 20M payments/day, 3,000/s peak and 180k reads/s. Stateless scorers and sharded in-memory features absorb that, provided hot payees and velocity counters are partitioned by user rather than by payee, otherwise a viral merchant or mule hub creates a single-key hotspot. Money at risk scales linearly if mix is unchanged:

$$L_{10\times}=20\mathrm{M}\times \$60\times 0.0014=\$1.68\mathrm{M/day\ at\ 14\ bps},\quad \text{target saving}= \$480\mathrm{k/day}$$

At $3\times$, daily value is $360M, 14 bps is $504k/day, and hitting 10 bps saves $144k/day versus $48k/day in the base case. Friction scales just as unkindly: challenging 1% of good payments with 30% abandonment loses 18k payments/day at $3\times$ and 60k/day at $10\times$, so a threshold that looks cheap in bps can still destroy more margin than it saves. The first hard break is human capacity. If alert rates hold, 600 reviewable cases/day becomes 1,800 at $3\times$ and 6,000 at $10\times$ — 120 and 400 analysts respectively at 15 cases/day, before supervision, QA and language coverage. Hiring cannot be the scaling plan; expected-loss ranking must get sharper, cluster-level disposition must clear whole mule networks in one action, and auto-restriction bands must widen only where precision is audited. Second break is graph state: 40M edges becomes roughly 120M and 400M, and fan-in/pass-through features for hub accounts stop being cheap streaming aggregates. Pre-aggregate per entity with decayed counters, sample low-value edges for visualisation, and keep exact traversal for investigations. Onboarding document/liveness at 500k/day ($10\times$) is a vendor-capacity and unit-cost problem, not a latency one, because 5–20 s async checks parallelise.

### Failure drill: a mule farm rides a feature-store outage

Scenario: on a payday peak, the velocity feature store lags by 12 minutes while a farm opens accounts and fans funds through them; scores look artificially clean because fan-in and pass-through features are stale. Detection: feature-freshness p99 above 60 s, new-account payment approval rate up more than 3 percentage points versus the trailing 7-day same-hour baseline, and median time-to-first-outbound-transfer for accounts under 24 hours old halving. Any two firing pages the risk on-call and freezes threshold auto-tuning. Degradation path, in order: (1) switch new accounts to the pre-approved low-limit tier and require step-up for first payee addition; (2) fall back to rules plus account-age/amount limits for payments above a set value while trusted-payee small payments continue; (3) bulk-hold the suspicious cluster identified by shared device/document signals for analyst review, with customer notices that state a review is under way without tipping off detection logic. Rollback is not model rollback here — the model is fine, its inputs are not — so the drill explicitly forbids retraining or threshold loosening during the incident. Pass criteria: drill traffic (synthetic mule pattern injected in shadow, then a capped live canary segment) is contained within 30 minutes, good-user challenge rate stays under 2% during degradation, no payment decision exceeds the 150 ms p99 budget by more than 20%, and every held account has reason codes an analyst can reconstruct afterwards.

### Rollout and operating plan

Phase 0 (shadow, 4 weeks): score onboarding and payments without acting; Risk Analytics owns loss/friction backtesting on matured labels, ML Engineering owns feature-freshness SLOs. Gate: shadow decisions would have held fraud at or below 10 bps with challenges under 1%. Phase 1 (onboarding tiers only, 10% of openings): Product and Compliance jointly own limit tiers and adverse-action wording; abort if manual-review queue exceeds 600 cases/day for three consecutive days or bias monitoring shows a segment challenge-rate gap that cannot be explained by risk features. Phase 2 (payment policy, 1% then 25% then 100% of traffic): Payments Engineering owns the 150 ms budget, Fraud Operations owns analyst staffing against expected-loss queues. Success gates per step: fraud bps, challenge rate, abandonment, case SLA and appeal overturn rate all inside guardrails for two weeks; any gate breach returns traffic to the previous percentage, not to zero, so learning continues. Steady state: weekly threshold review with Growth present, quarterly adversarial simulation, and a standing rule that analyst capacity is budgeted as a product constraint, not discovered as a surprise.

### Sources

- [Federal Reserve, synthetic identity payments fraud white paper announcement](https://www.federalreserve.gov/newsevents/pressreleases/other20190709a.htm)
- [NIST SP 800-63B, Digital Identity Guidelines — Authentication and Lifecycle Management](https://pages.nist.gov/800-63-3/sp800-63b.html)

## Rubric

Layered defence across lifecycle 25; expected-loss policy and friction maths 20; graph/mule detection 20; case capacity prioritisation 15; explainability/bias governance 20.

## 60-90 second closing

"Defence in layers: onboarding document, liveness, and identity-graph checks with risk-tiered limits; session and payment scoring over in-memory velocity features inside 150 ms; graph behaviour for mule networks; and case management prioritised by expected loss to fit analyst capacity. Policy converts score and amount into allow, challenge, review, or block, counting friction cost alongside fraud loss — at a hypothetical $120M a day, moving 14 to 10 bps is worth $48k daily, but only if good-user challenges stay under 1%."
