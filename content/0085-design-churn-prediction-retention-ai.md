---
title: Design Churn Prediction & Retention AI
group: AI System Design
order: 85
---

# Design Churn Prediction & Retention AI

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A subscription business wants churn prediction and retention AI: identify at-risk customers early, choose interventions by uplift (who can be saved), allocate a limited retention budget, and prove incremental saves with experiments.

**Objective.** North-star: incremental retained revenue from interventions measured by holdout, ROI above 3x offer cost (hypothetical). Guardrails: no dark-pattern retention flows, fairness review of targeting, contact-frequency caps respected across channels.

## Clarifying questions (with the answers assumed)

- **Churn definition and horizon?** Voluntary cancellation within 60 days; involuntary (payment failure) modelled separately with dunning fixes.
- **Intervention menu and costs?** Discount, plan change, onboarding help, content recommendation — each with margin cost and eligibility.
- **Budget and capacity?** Retention budget $1.2M/month; care team capacity for 25k proactive contacts/month.

## Capacity exhibit

Start from demand, not from a diagram for “Design Churn Prediction & Retention AI”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Base | 4.8M subscribers, monthly churn 2.1% (hypothetical) | ~101k churners/month |
| Scoring | Daily batch + real-time triggers (cancel-page visit, usage drop) |  |
| Offer economics | Avg save value $310 LTV margin; discount cost $48 | Break-even uplift ~15% on treated |
| Experiment | 10% holdout of eligible at-risk cohort | Powered to detect 1.5-point save-rate lift |

## Diagram

```text
Features (usage, support, billing; leakage-audited, point-in-time)
  -> churn propensity model (triage) + uplift model (incremental save)
  -> decision engine: allocate by uplift x LTV - offer cost
     (contact caps, eligibility, channel capacity respected)
  -> interventions (email/push/in-app/care, one offer state)
Randomised holdouts per intervention -> uplift retraining
```

## Architecture

Components for “Design Churn Prediction & Retention AI” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Feature platform: usage recency/frequency, support interactions, billing events, tenure, plan, acquisition channel — point-in-time correct, leakage-audited.
- Two models: churn propensity for triage, uplift model (T-learner/causal forest) estimating incremental save probability per intervention.
- Decision engine allocates budget by expected incremental margin (uplift x LTV - offer cost), respecting contact caps, eligibility and channel capacity.
- Intervention delivery across email/push/in-app/care with consistent offer state; cancel-flow save offers integrated, not a separate silo.
- Experimentation layer: randomised holdouts per intervention, sequential monitoring, results feed uplift retraining.

## Data and model design

Leakage traps: cancel-page visits and save-offer redemptions must be timestamped correctly or offline AUC inflates. Uplift labels require randomised treatment data — historical targeted campaigns confound who got offers with who was saveable. Fairness: protected attributes excluded, proxy review on geography/device; offers must not systematically disadvantage groups. Payment-failure churn separated because the fix is dunning/retry optimisation, not discounts.

## Evals, safety and observability

Offline: propensity AUC/PR by cohort, uplift Qini curves on randomised data. Online: holdout-measured incremental saves, ROI per intervention, contact fatigue (unsubscribe/complaint rates), fairness slices. Model refresh monthly with drift checks on usage-feature distributions after product changes.

## Cost exhibit

Platform/model run ~$31k/month; offer budget $1.2M/month is the real spend. At 3x ROI target, interventions must return $3.6M incremental margin — requiring ~11,600 incremental saves at $310. Targeting by propensity alone typically wastes 40-60% of offers on would-stay-anyway or unsaveable customers; uplift allocation is where the money is.

## Recommendation and phased rollout

**Recommendation.** Fund interventions by uplift, proven by holdout. Phase 1: leakage-audited features, propensity model, randomised treatment data collection for the intervention menu. Phase 2: uplift models and budget allocation by expected incremental margin with contact caps. Phase 3: scale winning interventions, retire losers, quarterly fairness review. Report incremental saves and ROI per intervention from holdouts; propensity AUC is a diagnostic, not the result. Exploration allocation of roughly 5% of budget keeps testing new interventions and segments so the uplift model does not freeze around last quarter's winners while customer behaviour shifts underneath it. Finance reviews holdout-measured ROI monthly with the same rigour as marketing spend.

## Alternates — and when each wins

- Propensity-only targeting with blanket discounts: wins on simplicity; loses budget efficiency and trains customers to threaten cancellation.
- Rules-based save offers in cancel flow only: wins for late-stage saves; loses early intervention window where usage decline is reversible.

## Scaling and failure handling

Daily scoring trivially scales; real-time triggers on cancel intent need streaming features with minute freshness. Care capacity is the bottleneck — decision engine ranks by expected margin so human contacts go to highest-value saveable customers. Multi-brand/region rollout reuses features with local calibration.

## Cloud deployment (AWS / GCP / Azure)

AWS: SageMaker, AWS End User Messaging/SES engagement, Redshift features. GCP: Agent Platform (formerly Vertex AI), BigQuery, Firebase messaging. Azure: Azure ML, Dynamics/engagement tools. CRM and billing integration quality matters more than model platform; offer state must be consistent everywhere.

## Traps that fail this case

- Targeting highest churn probability instead of highest uplift.
- Training uplift on historically targeted campaign data.
- Counting all retained treated customers as saves without holdout.
- Discounting customers who would have stayed, training deal-seeking behaviour.

## Interview follow-ups

**Uplift model says discount works but care calls don't — trust it?** Check randomised evidence per intervention and segment; reallocate budget, keep small exploration allocation to detect change.

**Churn spikes after price rise?** Cohort analysis by tenure/plan, intervention menu shifts to plan-change/value messaging; models recalibrated on new regime.

**Fairness concern in targeting?** Slice save rates and offer values by available demographic proxies; adjust constraints and document review.

**How do you stop save-offer gaming?** Eligibility cooldowns, offer value tied to tenure/value, monitor repeat-threat patterns.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: budget and care capacity bind before compute

Baseline: 4.8M subscribers churning at 2.1%/month is about 101k churners/month, against a \$1.2M/month retention budget and 25k proactive care contacts/month. With average save value \$310 of LTV margin and discount cost \$48, an intervention only pays when its incremental save probability $\tau(x)$ clears

$$\tau(x) \times \$310 - \$48 > 0 \quad\Longleftrightarrow\quad \tau(x) > 15.5\%$$

and hitting the $3\times$ ROI target means returning \$3.6M of incremental margin, roughly 11,600 incremental saves. Now scale the base. At $3\times$ (14.4M subscribers) monthly churners reach about 302k; at $10\times$ (48M) about 1.01M. Scoring cost is trivial at every scale — the \$31k/month platform extrapolates to \$93k and \$310k — but if budget and care capacity scale in proportion they must reach \$3.6M/month with 75k contacts, and \$12M/month with 250k contacts respectively. If they do not scale, coverage collapses: a fixed \$1.2M budget spread over a $10\times$ base funds one-tenth the treatment intensity per at-risk customer.

The subtler break is diminishing uplift. The pool of genuinely saveable customers — high $\tau(x)$, not merely high churn propensity — does not grow in proportion to spend: the first dollars buy the most persuadable segment, and each expansion of eligibility reaches customers who would have stayed anyway or cannot be saved at any reasonable offer. So marginal ROI falls as budget grows, and a $10\times$ programme that naively multiplies the baseline playbook will report rising gross saves while incremental ROI quietly drops below 1. Experimentation, conversely, gets easier with scale: the 10% holdout powered to detect a 1.5-point save-rate lift becomes overpowered at $10\times$, allowing smaller holdouts or faster reads per intervention — provided contact-frequency caps and fairness slices are still enforced per segment rather than in aggregate, where harm to a small group can hide inside a healthy average.

### Failure drill: the model learns to reward cancellation threats

Scenario: after a price rise, the uplift model — retrained on data where save offers were disproportionately given to customers who visited the cancel page — starts concentrating discounts on repeat threateners; treated retention looks excellent, but the randomised holdout shows incremental saves near zero and full-price renewals among the untreated fall as word spreads. Detection: holdout-measured ROI per intervention drops below 1 for two consecutive monthly reads while propensity AUC stays healthy (the classic leakage signature); repeat-threat rate and discount share of renewals breach control limits; complaint and unsubscribe rates rise in treated cohorts. Response: freeze discount allocation from the suspect model version, revert to the previous allocation policy with eligibility cooldowns enforced, and shift spend toward non-price interventions (plan change, onboarding help) whose uplift is holdout-verified. Degradation keeps care contacts running on human judgement for the highest-value accounts. Pass criteria: the drill's injected leakage is caught by the holdout read rather than by finance at quarter-end, no customer receives a second save discount inside the cooldown window, and retraining data is rebuilt with cancel-page features timestamp-audited before the model returns to allocation duty.

### Rollout and operating plan

Phase 1 (leakage-audited features, propensity triage, randomised treatment collection): data-science owner accountable for point-in-time correctness, lifecycle-marketing owner for the intervention menu and contact caps. Gate: randomised data exists for every intervention before any uplift claim is made. Phase 2 (uplift allocation by expected incremental margin): retention GM owns budget allocation, finance owns holdout-measured ROI reporting monthly with marketing-spend rigour. Abort: ROI below 1 on holdout for two reads, or fairness slices showing systematically worse offer value for a protected-proxy group, pauses scaled spend. Phase 3 (scale winners, retire losers, about 5% exploration allocation): care-operations owner rations the 25k monthly contacts by expected margin; quarterly fairness review and gaming-pattern audit are standing items. Success is incremental retained revenue against randomised controls — a rising save rate among the treated, on its own, is treated as a warning sign, not a result.

### Sources

- [Microsoft Research, EconML (heterogeneous treatment-effect estimation)](https://github.com/py-why/EconML)
- [Wager & Athey, Estimation and Inference of Heterogeneous Treatment Effects using Random Forests](https://arxiv.org/abs/1510.04342)

## Scoring rubric

| Dimension | What earns full marks |
|---|---|
| Framing | Objective plus guardrail metrics quantified up front |
| Sizing | Exhibit arithmetic survives peak-factor and headroom checks |
| Design | Data flow, stores and decision rights unambiguous |
| Quality | Eval gates, drift/audit loops and rollback defined |
| Cost | Unit economics tied to outcome, not raw usage |
| Judgement | Alternates and failure handling argued with conditions |

## 60–90 second closing

Retention AI is a causal allocation problem: propensity finds risk, uplift finds saveability, holdouts prove incrementality. ROI per intervention, measured against randomised controls, decides budget — not model AUC.
