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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: the contact ledger and the nightly window

At $3\times$ — 90M customers, 15M decisions/day, peak 1,500 real-time triggers/s — naive scoring of 200 actions would need 300k model scores/s, which is why eligibility precomputation narrows to roughly 20 actions and the real-time layer scores about 30k/s. Profile storage grows from 90 GB to 270 GB, the 5% holdout to 4.5M customers, and a 0.3-point retention lift would mean 270k retained customers, about $32.4M/year at the hypothetical $120 margin. At $10\times$:

$$D_{10\times}=5{,}000\ \mathrm{triggers/s}\times20\ \mathrm{eligible}=100\mathrm{k\ scores/s},\quad \text{profile store}=300\mathrm{M}\times3\mathrm{KB}=900\mathrm{GB}$$

Compute is not the first break. The global contact ledger is: every decision checks and writes per-customer contact state inside a 200 ms budget, so hot customers, batch campaigns landing simultaneously, and cross-channel races (push and email deciding in the same second) all contend on the same strongly consistent record. Partitioning by customer helps until a campaign touches everyone at once, which is precisely the marketing behaviour this system exists to discipline; batch generation must be throttled and jittered by design. Second break is the nightly window: eligibility, consent reconciliation and uplift scoring for 300M customers against 200 actions is 60B customer-action pairs before pruning, so incremental computation (only customers whose state changed, only actions whose rules changed) stops being an optimisation and becomes the design. Third, measurement: a 15M-customer holdout detects tiny effects, but action inventory does not scale with customers — 200 actions still need randomised exploration each, and per-action uplift estimates for niche regulated actions stay data-starved while the programme-level number looks precise. Value claims must therefore be reported with per-action confidence, not just holdout totals.

### Failure drill: consent revocation races a campaign send

Scenario: a customer revokes marketing consent in the preference centre while a batch campaign file generated overnight is already with the email vendor and a push trigger fires from an app open. Detection: consent-propagation lag metric from preference write to decide-API visibility, sampled send-log reconciliation against consent state at send time, and complaint-rate monitoring per action. The drill injects revocations at controlled times relative to batch generation and measures exactly how many messages escape. Containment rules are pre-decided: consent service failure fails closed for marketing (service alerts still allowed), the decide API rechecks consent and caps in real time rather than trusting nightly eligibility, and batch files carry an expiry plus a suppression delta applied by the vendor immediately before send — a file without a fresh suppression check does not send. Kill switch per action must halt all channels within minutes, and the drill times it. Rollback in this system means reverting an action's eligibility/uplift version and purging its queued sends, not redeploying the platform; decision logs with candidate scores and reason codes identify every customer who received the action under the bad version for remediation and regulator-ready explanation. Pass criteria: zero marketing sends to revoked-consent canary customers after the propagation budget (set it at 5 minutes and defend it), kill-switch propagation under 10 minutes across email, push and in-app, fatigue cap never exceeded in reconciliation, and holdout integrity verified — no holdout customer received the campaign through a side channel.

### Rollout and operating plan

Phase 1 (decision logging and shadow arbitration, no sends changed): Data Science owns uplift methodology on randomised data, CRM/Channel teams keep sending as today; gate is shadow decisions showing how much current volume arbitration would have suppressed as do-nothing. Phase 2 (one channel, marketing offers only, permanent 5% holdout live): Lifecycle Marketing owns action registry entries, Legal/Compliance own regulated-class definitions; abort if fatigue complaints rise or holdout shows negative incrementality. Phase 3 (cross-channel arbitration with global caps): Product owns preference centre and consent propagation SLO, Channel owners accept arbitration outcomes including suppression; gate is cap compliance in reconciliation at 100%, not sampled. Phase 4 (regulated and service actions, agent-desktop next-best-action): Risk/Collections own eligibility and explainability for their classes, with human override logged. Monthly programme review reports incremental retention/revenue from holdout, saved spend from do-nothing decisions, per-action uplift confidence and fairness monitoring; a channel team bypassing arbitration is reported as an incident, not a growth hack.

### Sources

- [Gutierrez and Gérardy, Causal Inference and Uplift Modelling: A Review of the Literature](https://arxiv.org/abs/1605.03495)
- [UK Information Commissioner's Office, UK GDPR guidance and resources](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/)

## Rubric

Uplift/incrementality design 25; arbitration/fatigue/consent 25; real-time decision architecture 20; capacity maths 15; governance/explainability 15.

## 60-90 second closing

"Eligibility and consent first, uplift scoring second, arbitration last: nightly precomputation narrows 200 actions to the eligible few, the real-time layer applies context, global frequency caps, and expected incremental value, and do-nothing wins whenever no action clears the threshold. A permanent 5% holdout proves incrementality — at a hypothetical 30M customers, 0.3 points of retention is 90k customers — and every decision logs scores and reason codes so any offer can be explained."
