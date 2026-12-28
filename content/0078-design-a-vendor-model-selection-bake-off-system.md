---
title: Design a Vendor / Model Selection Bake-Off System
group: AI System Design
order: 78
---

# Design a Vendor / Model Selection Bake-Off System

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

Procurement and product must choose among vendor AI models/platforms with a defensible bake-off: representative evals, blind scoring, total cost, latency, data terms, exit risk — producing a decision executives and engineers both trust.

**Objective.** North-star: selection decision in 6 weeks with measured quality/cost/latency per candidate on customer-representative tasks (hypothetical). Guardrails: eval set frozen before vendor access, blind scoring where human judgement is used, TCO includes integration and exit costs.

## Clarifying questions (with the answers assumed)

- **Which tasks define quality?** Top 5 production use cases weighted by volume and risk; generic benchmarks are context, not criteria.
- **Hard constraints first?** Data residency, retention/training terms, security certifications, deployment model — failures eliminate before scoring.
- **Decision weights agreed upfront?** Quality 40%, TCO 25%, latency/reliability 15%, terms/exit 20% (example) signed by stakeholders before results.

## Capacity exhibit

Size the system for “Design a Vendor / Model Selection Bake-Off System” before choosing components. The exhibit below uses labelled hypothetical volumes; replace them with measured traffic in a real interview and recompute the same way.

| Quantity | Value | Derivation |
|---|---|---|
| Candidates | 5 vendors/models after constraint screen (hypothetical) |  |
| Eval set | 3,200 tasks from production-like cases, frozen and hashed | Plus 400 adversarial/edge cases |
| Human scoring | Blinded pairwise on 800 outputs, 3 raters each | Inter-rater agreement reported |
| Load test | Each candidate at projected peak 900 req/s | Latency/error under sustained load, not single calls |

## Diagram

```text
Constraint screen -> 5 candidate vendors/models
Eval harness: identical prompts via adapters -> deterministic checks
  + calibrated judges + blinded human raters (agreement reported)
TCO model: usage at projected volume + integration + egress + exit
Reliability probe (sustained load, error injection) + terms review
Decision pack: weighted scorecard + sensitivity (when winner flips)
```

## Architecture

The “Design a Vendor / Model Selection Bake-Off System” architecture separates the fast path from the judgement path, so expensive or human steps only touch the traffic that needs them.

- Eval harness runs identical prompts/context through vendor adapters; outputs scored by deterministic checks, calibrated judge models and blinded human raters.
- TCO model: token/compute pricing at projected volumes with growth scenarios, integration engineering, support tiers, egress, and exit/migration cost amortised.
- Reliability probe: sustained load, error injection, rate-limit behaviour, status history review, and reference calls with two customers per finalist.
- Terms review: data retention, training use, sub-processors, IP/indemnity, price-change caps, termination and data-return clauses scored by legal/procurement.
- Decision pack: weighted scorecard with sensitivity analysis (which weight changes flip the winner), risks and mitigation, negotiation levers.

## Data and model design

Eval tasks sampled from real workflows with PII removed and consent checked; near-duplicates of public benchmarks excluded to reduce contamination advantage. Judge models calibrated per task against human labels; vendor-identifying formatting stripped before human scoring. Pricing modelled at p50/p90 volume scenarios because per-token prices mislead when tokenisers and verbosity differ — cost per completed task is the unit.

## Evals, safety and observability

Bake-off quality itself is evaluated: rater agreement kappa reported, eval-set coverage vs production mix checked, results replicated on a held-out 20% slice to detect overfitting to the visible set. Post-selection: 90-day production scorecard comparing promised vs actual quality/cost/latency, feeding renewal leverage.

## Cost exhibit

Bake-off cost ~$85k (engineering, rater time, vendor usage) against a 3-year contract modelled at $4.8M TCO spread between best and worst finalist. Sensitivity: winner flips only if quality weight drops below 25% or volume grows 3x — decision robust to reasonable disagreement, stated explicitly in the pack.

## Recommendation and phased rollout

**Recommendation.** Run the bake-off with frozen representative evals and pre-signed decision weights. Phase 1: constraint screen (residency, retention, certifications) eliminating non-compliant candidates before scoring. Phase 2: eval harness, blinded human scoring, sustained load tests and TCO modelling at volume scenarios. Phase 3: decision pack with sensitivity analysis, reference calls and negotiation using measured gaps. Contract must include model-change notification, price caps and exit/data-return terms; 90-day post-selection scorecard verifies promises.

## Alternates — and when each wins

- Benchmark-leaderboard selection: wins on speed; loses representativeness, terms review and negotiating leverage.
- Single-vendor pilot without bake-off: wins where incumbent integration dominates; loses price discipline and exit options — acceptable only with contractual price caps and termination rights.

## Scaling and failure handling

Harness parallelises across candidates; rate limits negotiated for eval windows. The framework scales to re-runs: quarterly challenger evals on refreshed production samples keep incumbent honest and catch model-version regressions. Contract includes model-change notification and re-eval rights.

## Cloud deployment (AWS / GCP / Azure)

Evaluate in the target estate: AWS Bedrock models, GCP Agent Platform (formerly Vertex AI), Azure OpenAI, plus direct APIs where allowed — deployment topology affects latency, residency and egress cost. Keep adapters thin so re-running the bake-off is days, not a new project.

## Traps that fail this case

- Vendors tuning to a leaked or shared eval set.
- Comparing per-token prices across different tokenisers and verbosity.
- Human scoring unblinded, importing brand bias.
- Ignoring exit cost until renewal leverage is gone.

## Interview follow-ups

**Top two candidates within noise on quality — decide how?** Weight TCO, terms and reliability; run held-out slice and reference calls; consider dual-vendor for critical path.

**Vendor offers steep discount for 3-year lock-in?** Price the option value of exit; require price caps, model-change rights and termination for convenience thresholds.

**Eval winner fails security review late?** Constraint screen runs first precisely to prevent this; finalist backup kept warm until contract signature.

**How often re-run?** Quarterly challenger checks on refreshed samples; full bake-off at renewal or after major model releases.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: volume flips winners, raters cap rigour

Two different things can scale. First, production volume: the load test is 900 req/s peak per candidate, so $3\times$ growth means proving 2,700 req/s and $10\times$ means 9,000 req/s sustained, where rate-limit behaviour and provisioned-throughput pricing — not per-token list price — decide cost per completed task. The case already states the winner flips if volume grows $3\times$ or quality weight drops below 25%; at $10\times$ volume the 3-year TCO spread, $4.8M between best and worst finalist today, widens roughly in proportion to the usage component, dwarfing the $85k bake-off cost and justifying a re-run rather than a renewal signature.

$$\text{SE}_{\Delta} \approx \sqrt{\frac{2\,p(1-p)}{n}} = \sqrt{\frac{2(0.8)(0.2)}{3200}} \approx 1.0\%$$

Second, evaluation rigour: with 3,200 tasks, a quality gap under about 2 percentage points between finalists is within noise at 95% confidence, which is why the held-out 20% slice and blinded human scoring exist. Scaling the eval set $3\times$ to 9,600 tasks halves that uncertainty band only by $\sqrt{3}$, while human scoring grows linearly: 800 outputs $\times$ 3 raters is 2,400 judgements today, 7,200 at $3\times$ and 24,000 at $10\times$, at which point rater calibration and kappa maintenance — not vendor usage fees — dominate cost and schedule. Candidates scale worst of all: 15 vendors instead of 5 triples adapter work, load-test windows and terms review, for diminishing decision value after the constraint screen. What breaks first is therefore the human layer and the calendar: a 6-week decision with 24,000 blinded judgements needs a standing rater pool, and any vendor whose rate limits cannot sustain the load test must be eliminated on reliability evidence rather than given a gentler test.

### Failure drill: a vendor silently updates its model mid-bake-off

Scenario: in week 4, one candidate's scores on deterministic checks jump 4 points overnight with no version announcement; output formatting also shifts, threatening blind scoring. Detection: daily canary tasks with known expected outputs run against every candidate, score-drift alarms per candidate, and response-metadata fingerprinting (model identifier, tokeniser behaviour on probe strings, latency profile). Threshold: canary deviation beyond the pre-registered noise band freezes that candidate's results. Response: the bake-off lead invokes the model-change clause being negotiated, demands version pinning or a changelog, and re-runs the candidate on the held-out 20% slice plus a refreshed production sample; if the vendor cannot pin versions, that fact is scored under terms/exit risk and the decision pack states the evaluated artefact no longer exists. Rollback path: revert to the prior frozen results only if the old version is restored and re-verified; otherwise the candidate restarts evaluation or is eliminated, with the runner-up kept warm. Pass criteria: drift detected within one day, no decision taken on mixed-version data, and the final contract contains model-change notification, re-eval rights and price caps as a direct consequence.

### Rollout and operating plan

Weeks 1–2 (procurement + legal + security): constraint screen on residency, retention/training terms and certifications; decision weights (quality 40%, TCO 25%, latency/reliability 15%, terms/exit 20%) signed before results exist; eval set of 3,200 tasks plus 400 adversarial cases frozen and hashed. Weeks 3–5 (ML platform + product): identical prompts through vendor adapters, deterministic checks, calibrated judges, blinded human scoring on 800 outputs with kappa reported, sustained load tests at 900 req/s, TCO modelled at p50/p90 volumes including integration, egress and exit. Week 6 (decision owner + finance): weighted scorecard with sensitivity analysis showing when the winner flips, reference calls with two customers per finalist, negotiation using measured gaps. Post-selection (platform + procurement): 90-day production scorecard comparing promised versus actual quality, cost and latency; quarterly challenger evals on refreshed samples. Abort triggers: eval-set leakage, kappa below the agreed floor, or a finalist failing security review late — each pauses the decision rather than forcing a choice on compromised evidence, because a defensible delay beats an indefensible $4.8M commitment.

### Sources

- [Liang et al., Holistic Evaluation of Language Models (HELM), arXiv:2211.09110](https://arxiv.org/abs/2211.09110)
- [NIST, AI Risk Management Framework (AI RMF)](https://www.nist.gov/itl/ai-risk-management-framework)

## Scoring rubric

| Dimension | What earns full marks |
|---|---|
| Problem framing | Constraints, objective and guardrails stated with numbers before components |
| Capacity maths | Peak load, storage and human capacity derived, not asserted |
| Architecture | Trust/latency boundaries clear; failure modes per component named |
| Evals and safety | Offline gates, online audits and slice metrics defined |
| Economics | Cost per successful outcome with the dominant cost identified |
| Trade-offs | Alternates with explicit win conditions; traps avoided |

## 60–90 second closing

A bake-off is an evidence machine: frozen representative evals, blind scoring, cost per completed task, terms and exit priced in. Sensitivity analysis shows whether the decision is robust or a coin flip — executives deserve to know which.
