---
title: Design Insurance Claims AI (FNOL to Settlement Support)
group: AI System Design
order: 66
---

# Design Insurance Claims AI (FNOL to Settlement Support)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

An insurer wants AI support from first notice of loss (FNOL) to settlement: intake across app/phone/email, coverage verification, damage assessment from photos, fraud scoring, reserving support and adjuster copiloting. Regulated decisions and claimant trust set the limits.

**Objective.** North-star: cycle time FNOL-to-first-payment for simple claims from 9 days to 2 days (hypothetical). Guardrails: leakage (overpayment) not above baseline, fraud referral precision >=0.60, no fully automated denial — denials always human-decided with reasons.

## Clarifying questions (with the answers assumed)

- **Which lines first?** Motor and home contents — high volume, photo-rich; exclude bodily injury initially.
- **What can auto-approve?** Low-value, low-fraud-score, coverage-clear claims under a threshold (e.g. $1,500) with post-payment audit.
- **What data exists?** Policy admin, prior claims, repairer network rates, weather/event feeds.

## Capacity exhibit

Size the system for “Design Insurance Claims AI (FNOL to Settlement Support)” before choosing components. The exhibit below uses labelled hypothetical volumes; replace them with measured traffic in a real interview and recompute the same way.

| Quantity | Value | Derivation |
|---|---|---|
| Claims | 14,000/day, 62% motor (hypothetical) | Storm days spike 5x in affected regions |
| Photos | 6.2 per claim avg = 87k images/day | Damage model inference batched, 4 s/image budget |
| Auto-approve share | 38% of claims under threshold and clean | 5,320/day straight-through with audit sampling |
| Adjuster queue | Remaining 8,680/day | Copilot summary cuts handling 38 min to 24 min |

## Diagram

```text
FNOL (app/call/email) -> structured intake + missing-info prompts
  -> coverage engine (deterministic rules decide; LLM explains)
  -> damage vision (confidence per panel) + fraud score (rules+GBM)
     |- clean + under threshold -> auto-approve (audit-sampled)
     |- else -> adjuster copilot queue (never auto-deny on fraud)
Reserve recommender -> adjuster confirms -> payment via core system
```

## Architecture

The “Design Insurance Claims AI (FNOL to Settlement Support)” architecture separates the fast path from the judgement path, so expensive or human steps only touch the traffic that needs them.

- Intake normalises app forms, call transcripts and emails into a structured FNOL with entity extraction (policy, vehicle, incident time/place) and missing-info prompts.
- Coverage engine checks policy status, endorsements, excess and exclusions deterministically against policy admin — the LLM explains, rules decide.
- Damage vision model estimates repair scope from photos with confidence per panel/part; low confidence routes to human estimator or repairer inspection.
- Fraud score blends rules (velocity, prior claims, network links) with gradient-boosted model; score bands route to SIU, never auto-deny.
- Reserve recommender proposes case reserve from similar closed claims; adjuster confirms. Payment rail releases approved amounts with duplicate-payment checks.

## Data and model design

Point-in-time feature store prevents leakage (e.g. repairer invoice must not inform FNOL fraud features). Photo labels come from final repair invoices, not initial estimates, so the vision model learns true cost. Claimant communications are generated from approved templates with claim-specific facts inserted and checked; tone and vulnerability flags (bereavement, financial distress) change handling path.

## Evals, safety and observability

Offline: damage estimate MAPE <18% on held-out settled claims; fraud model AUC and precision@referral-capacity; coverage-rule test suite of 2,000 scenarios must pass 100%. Online: leakage audits on 3% of auto-approved claims, cycle time, complaint rate, overturned decisions. Fairness slices by region, age band and channel; pricing-adjacent features reviewed for proxy discrimination.

## Cost exhibit

Inference and vision ~$0.95/claim x 14k = $13.3k/day. Adjuster time saved 14 min x 8,680 x $0.85/min = $103k/day. Leakage control is the swing factor: 1% leakage on $18M daily claim payments = $180k/day, dwarfing AI cost — hence audit sampling and threshold discipline before expanding auto-approval.

## Recommendation and phased rollout

**Recommendation.** Begin with motor claims: structured FNOL, deterministic coverage, photo damage estimation, auto-approve under $1,500 with 3% leakage audit. Phase 1: shadow scoring on closed claims to validate damage MAPE and fraud precision at referral capacity. Phase 2: live auto-approval for the clean segment; gate on leakage audit and complaint rate, not cycle time alone. Phase 3: home contents and higher thresholds only if leakage stays at or below baseline for a full quarter including a storm event. Denials remain human-decided throughout, with rule-trace explanations.

## Alternates — and when each wins

- Rules-only straight-through processing: wins where claim mix is simple and photo assessment adds little; loses on unstructured intake and damage estimation.
- Outsource to a claims TPA with AI tooling: wins for surge capacity; loses data control, leakage visibility and claimant experience ownership.

## Scaling and failure handling

Storm surge: intake scales horizontally, vision fleet autoscales, but repairer capacity and adjusters do not — triage by vulnerability and habitability, proactive status messages cut inbound calls ~30%. Regional data residency for claim records; payment controls remain synchronous and strongly consistent while analytics lag.

## Cloud deployment (AWS / GCP / Azure)

AWS: Connect for calls, Rekognition/custom vision on SageMaker, Step Functions for claim workflow. GCP: Customer Engagement Suite / CCaaS, Agent Platform (formerly Vertex AI) vision, BigQuery leakage analytics. Azure: Communication Services, Document Intelligence for invoices, Azure OpenAI for summaries. Core policy/claims systems stay system-of-record; AI writes through APIs with idempotency keys.

## Traps that fail this case

- Auto-denying on a fraud score — legally and reputationally toxic.
- Training damage models on estimates instead of settled invoices.
- Leakage features that peek at post-FNOL data, inflating offline fraud AUC.
- Optimising cycle time by under-reserving, then suffering reserve strengthening later.

## Interview follow-ups

**Photos are staged or recycled — detection?** Perceptual hash against prior claims, EXIF/time consistency, and damage-geometry plausibility; suspicion routes to SIU with evidence, claimant sees a neutral request for more info.

**How do you explain a coverage decision?** Rule trace rendered in plain language with policy clause references; adjuster approves wording for adverse outcomes.

**What if the fraud model drifts after a storm?** Segment metrics by event vs attritional claims; thresholds frozen during declared events, reviewed after.

**How are vulnerable claimants handled?** Vulnerability signals switch to human-led path, longer deadlines, no automated chasing messages.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: leakage and adjuster hours dwarf inference at any scale

Hold the mix constant — 62% motor, 6.2 photos per claim, 38% auto-approved under the \$1,500 threshold, \$0.95 inference per claim — and scale intake. At $3\times$ the insurer sees 42,000 claims/day, about 261,000 photos/day, 15,960 straight-through approvals and 26,040 claims/day entering the adjuster queue. At $10\times$: 140,000 claims/day, roughly 870,000 photos/day, 53,200 auto-approvals and 86,800 queued claims. Inference grows politely, to about \$39.9k/day and \$133k/day. The adjuster queue does not: at the copilot-assisted 24 minutes per queued claim,

$$\text{adjuster-hours/day}=\frac{\text{queued claims}\times24}{60}$$

which is already about 3,472 hours/day at baseline, roughly 10,416 at $3\times$ and 34,720 at $10\times$. No hiring plan closes that gap; the only levers are raising the auto-approve threshold or share, deflecting missing-information chasing, or accepting cycle-time blowout — and each lever trades directly against leakage.

Leakage is the real sensitivity. Daily claim payments of \$18M at baseline imply about \$54M at $3\times$ and \$180M at $10\times$ if average severity holds, so each 1% of leakage costs roughly \$540k/day and \$1.8M/day respectively, versus inference bills an order of magnitude smaller. A threshold increase that lifts auto-approval from 38% to, say, 50% relieves the queue but puts more payment volume beyond pre-payment human eyes, so the 3% leakage audit sample must grow in absolute terms and stay stratified by repairer, region and claim type. Fraud referral capacity breaks in parallel: precision $\ge 0.60$ at referral capacity is meaningless if SIU can only work a fixed number of referrals while scored volume rises tenfold, because either the referral threshold rises (missing fraud) or the queue ages (paying first, investigating later). Vision throughput, by contrast, is a purchasable commodity: 870,000 images/day at a 4-second budget is about 967 image-seconds per second of wall time, an autoscaling problem, not a staffing one. Storm surge compounds everything, since the $5\times$ regional spike now lands on a much larger base.

### Failure drill: recycled photos pass during a storm surge

Scenario: during a declared storm event, an organised group resubmits damage photos from prior claims with cropped borders and stripped EXIF, timed to coincide with the surge when thresholds are frozen and adjusters are triaging by habitability. Detection signals: perceptual-hash near-duplicates against the prior-claims corpus, damage-geometry inconsistency with the claimed vehicle panel, velocity clustering by bank account, device and repairer, and a sudden rise in auto-approval rate within the affected postcodes relative to the event baseline. The drill seeds recycled-photo claims into a simulated surge and measures time-to-flag. Response: auto-approval is suspended for the implicated segment only (postcode cluster plus repairer network), those claims route to SIU with the hash evidence attached, claimants receive a neutral request for additional photos rather than an accusation, and payments already released enter post-payment recovery review. The rest of the storm queue keeps flowing so genuine claimants are not punished for the attack. Pass criteria: at least 95% of seeded recycled sets flagged before payment, false-flag rate on genuine storm claims under 2%, segment suspension executed within one hour of confirmation, and no automated denial issued at any point.

### Operating plan: threshold changes are capital decisions

The claims director owns auto-approve thresholds and cycle-time targets; the chief actuary owns reserving and leakage measurement; SIU owns fraud referral capacity and precision; the ML platform lead owns damage/fraud model versions; compliance owns denial wording and vulnerable-claimant handling. Sequence expansion by line and threshold step, never both at once: motor first, then home contents, then threshold increases in small increments, each held for a full quarter including a storm event before the next step. Gates: leakage audit at or below baseline, damage MAPE under 18% on settled claims, fraud precision at least $0.60$ at actual SIU capacity, complaint and overturn rates not worse than the human-only baseline, fairness slices by region, age band and channel within tolerance. Abort and roll back the last threshold step if leakage exceeds baseline for two consecutive audit cycles, if reserve strengthening traces to copilot recommendations, or if complaint rates rise in any vulnerability segment. Weekly operations review reports cycle time and leakage together; reporting speed without leakage is treated as a reporting defect.

### Sources

- [National Association of Insurance Commissioners, Artificial Intelligence topic page](https://content.naic.org/insurance-topics/artificial-intelligence)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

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

Rules decide coverage, models estimate and prioritise, humans own denials and complex settlements. The economics hinge on leakage and cycle time, not inference cost, so audit sampling and threshold governance are first-class parts of the architecture.
