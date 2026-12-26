---
title: Design a Personalisation Engine (Next-Best-Action)
group: AI System Design
order: 62
---
# Design a Personalisation Engine (Next-Best-Action)

> Hypothetical teaching numbers for case 62; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a next-best-action engine deciding, per customer and moment, the single best action across channels: offer, message, content, service nudge, or deliberately nothing. Objective: incremental revenue/retention per customer measured by holdout, contact fatigue capped, decisions explainable to marketing, service, and regulators. Constraints: channels compete (email, push, in-app, agent desktop) and historically spam independently; some actions are regulated (credit offers, collections); customer consent and preferences are hard constraints; uplift, not propensity, is the goal.

## Clarifying questions, with assumed answers

- Scale? Assume 30M customers, 5M decisions/day across channels, 200 candidate actions.
- Actions? Offers, education content, service alerts, retention saves, collections reminders, do-nothing.
- Decision latency? In-app/push triggers under 200 ms; batch campaigns daily.
- Measurement? Permanent 5% holdout for incrementality; per-action experiments.

## Capacity maths

```text
Decisions: 5M/day, peak 500/s real-time triggers; score 200 actions/customer
  naive = 100k model scores/s -> precompute eligibility + propensity nightly,
  real-time layer applies context, caps, and ranking over ~20 eligible actions
Features: customer profile 300 features, materialised vector per customer
  30M x 3 KB = 90 GB online store
Fatigue: cap 3 marketing contacts/week/customer across channels
  -> global contact ledger checked in real-time path (<10 ms)
Holdout: 5% of 30M = 1.5M customers; detects 0.2 pp retention delta
  at 80% power roughly (baseline 80% retention, paired design helps)
Value: if NBA lifts retention 0.3 pp on 30M = 90k customers retained;
  at hypothetical $120 margin/customer-year = $10.8M/year
```

Eligibility precomputation plus a thin real-time decision layer is what makes 200 actions scoreable inside 200 ms.

## API and schema

```text
POST /v1/decide {customer_id, channel, context} 
  -> {action_id|null, reason_codes[], expires_at, holdout: bool}
POST /v1/actions {name, channel, eligibility_rules, creative_ref, cost, priority_class}
POST /v1/outcomes {customer_id, action_id, outcome, value, ts}
GET  /v1/customers/{id}/contact-history
PUT  /v1/customers/{id}/preferences {consent, channel_opt_outs, frequency_cap}
```

```sql
customers(customer_id, segment, consent_state, preferences JSONB, value_tier)
actions(action_id, name, channel, eligibility JSONB, cost_minor, regulated_class, state)
decisions(decision_id, customer_id, channel, action_id, scores JSONB, reason_codes, ts, holdout)
contact_ledger(customer_id, channel, action_id, sent_at, outcome)
propensities(customer_id, action_id, uplift_score, model_version, computed_at)
```

Every decision logs candidate scores and reason codes, including do-nothing, so "why did she get this offer?" is answerable.

## Architecture

Three layers. Eligibility and consent layer: hard rules (consent, opt-outs, regulated-action criteria, frequency caps, suppression lists) evaluated nightly into eligible action sets and rechecked real-time for consent/caps. Scoring layer: uplift models per action family estimate incremental effect versus do-nothing (trained on randomised campaign/holdout data, not observational propensity), combined with action cost and customer value into expected incremental value; service/retention actions scored on save probability times margin. Arbitration layer: channel/context-aware ranking with priority classes (service alerts beat marketing), fatigue caps via global contact ledger, diversity/cooldown rules, and do-nothing when expected value below threshold.

Real-time triggers (app open, transaction, support call) call decide API; batch channels consume ranked lists generated nightly with same arbitration logic. Creative/content personalisation fills templates with customer data under brand/compliance approval; LLM-generated variants only within approved claims library, human-approved for regulated actions. Feedback: outcomes joined to decisions, uplift models retrained on experiment data, permanent holdout measures total programme incrementality, per-action A/B for new actions before entering arbitration pool.

Governance: action registry with owner, eligibility, cost, regulated class, expiry; fairness monitoring (offer distribution by protected-class proxies where legally required), explainability reason codes, customer preference centre honoured across channels within minutes.

## Diagram

```text
[Nightly: 30M profiles, 200 actions] -> [Eligibility + consent rules]
                                            |
                                            v
                                  [Uplift scores per action family]
                                            |
[Trigger: app open/txn/call] -> [Decide API <200 ms]
                                            |
                          recheck consent + global contact ledger
                          (cap 3 marketing contacts/week)
                                            |
                          [Arbitration: expected incremental value,
                           priority class, cooldowns, do-nothing]
                                            |
              +-----------------------------+----------------------+
              v                             v                      v
        [Email/push/in-app]         [Agent desktop]        [No contact]
[5% permanent holdout] -> [Incrementality]   [Outcomes -> retrain uplift]
```

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Central NBA arbitration + uplift (recommended) | Many channels/actions competing | One channel, few campaigns |
| Per-channel campaign tools | Team autonomy, speed | Fatigue, cannibalisation, no incrementality |
| Propensity targeting only | No experiment data yet | Targets people who would buy anyway; wasted spend |

## Scaling and failure handling

Decide API stateless with cached profiles/eligibility; contact ledger strongly consistent per customer via partitioned store. Scoring pipeline failure: serve last night's propensities with freshness flag; consent service failure: fail closed for marketing, service alerts still allowed. Campaign surge: batch generation throttled, real-time protected. Bad action creative: kill switch per action across channels in minutes.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Decide API | ECS/EKS + ElastiCache | GKE/Cloud Run + Memorystore | AKS/Container Apps + Azure Managed Redis |
| Scoring/batch | EMR/Amazon SageMaker AI | BigQuery/Vertex AI | Synapse/Azure ML |
| Profile/ledger | DynamoDB/RDS | Bigtable/Cloud SQL | Cosmos DB/Azure Database for PostgreSQL |
| Channels | SES, AWS End User Messaging, in-app API | SendGrid/partner, FCM, in-app API | Communication Services, Notification Hubs |

Consent and contact ledger are the system of record; channel vendors are interchangeable.

Service check: Amazon Pinpoint support ended on 30 October 2026, with messaging APIs continuing under AWS End User Messaging (AWS docs, https://docs.aws.amazon.com/pinpoint/latest/userguide/migrate.html) — hence SES/AWS End User Messaging in the channels row.

## Traps

- Propensity instead of uplift: discounts to customers who would have paid full price.
- Per-channel frequency caps that sum to spam.
- No holdout: programme value asserted, never measured.
- Consent checked nightly only; opt-out ignored for a day across channels.
- Regulated actions arbitrated like marketing offers without eligibility/explainability.

## Follow-ups, with answers

**Marketing wants to blast a campaign bypassing arbitration.** Priority-class exception with expiry, still subject to consent/caps, measured against holdout; bypasses logged and reported.

**Uplift model says best action is do-nothing for 60% of customers.** That is the point: contact only where incremental value exceeds cost/fatigue; show saved spend and holdout retention to prove it.

**Customer complains about too many messages.** Contact ledger shows every channel touch; preference centre and caps enforced real-time; complaint triggers suppression review.

**New action has no uplift data.** Enters via randomised exploration allocation with capped volume, graduates to arbitration when uplift estimate is credible.

## Rubric

Uplift/incrementality design 25; arbitration/fatigue/consent 25; real-time decision architecture 20; capacity maths 15; governance/explainability 15.

## 60-90 second closing

"Eligibility and consent first, uplift scoring second, arbitration last: nightly precomputation narrows 200 actions to the eligible few, the real-time layer applies context, global frequency caps, and expected incremental value, and do-nothing wins whenever no action clears the threshold. A permanent 5% holdout proves incrementality — at a hypothetical 30M customers, 0.3 points of retention is 90k customers — and every decision logs scores and reason codes so any offer can be explained."
