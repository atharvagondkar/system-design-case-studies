---
title: Design Pilot-to-Production Scaling for AI Features
group: AI System Design
order: 77
---

# Design Pilot-to-Production Scaling for AI Features

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

An AI feature works in pilot with 200 users. Design pilot-to-production scaling: load, reliability, eval drift, support readiness, cost controls and staged rollout to 2M users without quality or trust collapse.

**Objective.** North-star: GA to 2M users in 12 weeks with task-success rate within 2 points of pilot (hypothetical). Guardrails: p95 latency under 2.5 s at peak, cost per user within budget envelope, rollback executable in under 30 min at any stage.

## Clarifying questions (with the answers assumed)

- **What differs between pilot and production traffic?** Long-tail inputs, adversarial users, peak concurrency, languages and edge devices pilot never saw.
- **Which metrics gate each rollout stage?** Task success, latency, error rate, cost/user, support contacts per 1k users — thresholds per stage.
- **What breaks first at 100x?** Usually rate limits, vector store hot partitions, or human review capacity — load test finds out.

## Capacity exhibit

Capacity first for “Design Pilot-to-Production Scaling for AI Features”: the numbers in this exhibit are hypothetical teaching values, but the arithmetic — peak factors, handling time, headroom — is the part to defend.

| Quantity | Value | Derivation |
|---|---|---|
| Scale jump | 200 pilot users to 2M MAU; peak 1,400 req/s (hypothetical) |  |
| Load test | 2x projected peak for 4 h soak | Includes provider throttling simulation |
| Review capacity | Human review need grows 100x unless thresholds/automation improve | Staffing plan per stage |
| Cost envelope | $0.38/user/month at GA vs $2.10 in pilot | Routing/caching must deliver the curve |

## Diagram

```text
Pilot -> shadow mode -> 1% canary -> 10% -> 50% -> GA
  each stage: metric gates, auto-halt on regression, flag rollback
Load/chaos tests: provider failure, vector latency, backpressure
  -> degradation modes (cached answers, smaller model, honest queue)
Drift monitoring (input mix, task success, slices) + cost controls
Support readiness (help content, runbooks, on-call) before 10%
```

## Architecture

Read the “Design Pilot-to-Production Scaling for AI Features” design as a flow: intake, decision, action, audit. Anything that cannot be audited does not ship.

- Staged rollout: shadow mode, 1% canary, 10%, 50%, GA — each with metric gates, automatic halt on regression, and feature-flag rollback.
- Load and chaos testing: provider failure, vector store latency injection, queue backpressure; degradation modes defined per feature (cached answers, smaller model, queue with honest wait times).
- Eval drift monitoring: production input distribution vs pilot, task-success sampling with human audit, slice dashboards for language/device/segment.
- Cost controls: per-user fair-use limits, routing tiers, cache warming for head queries, budget alarms tied to rollout stage.
- Support readiness: help-centre content, agent macros, status page, incident runbooks and on-call rota staffed before 10% stage.

## Data and model design

Pilot data is biased (enthusiasts, clean inputs); production eval sets rebuilt from canary traffic with consent and PII controls. Feedback loops (thumbs, edits, abandonment) instrumented before scale so quality signals grow with traffic. Data retention and privacy review re-run at GA scale — pilot approvals rarely cover 2M users. Model/prompt changes freeze during rollout stages except emergency fixes, so metric movements are attributable.

## Evals, safety and observability

Stage gates quantified: task success, p95 latency, error budget burn, cost/user, support rate; two consecutive days within thresholds to advance. Canary analysis compares exposed vs control cohorts, not just before/after. Post-GA: weekly quality audit sample 2,000 tasks, monthly eval-set refresh from production failures.

## Cost exhibit

Pilot unit cost $2.10/user/month falls via routing (simple tasks to small model), caching 22% hit rate, and batching async work: modelled $0.38 at GA. Infra pre-provisioning for 2x peak costs ~$46k/month; a failed GA launch with rollback and trust repair costs multiples — stage gates are cheap insurance.

## Recommendation and phased rollout

**Recommendation.** Scale through evidence gates: shadow, 1%, 10%, 50%, GA. Phase 1: load/chaos testing at 2x peak, provider quota headroom, support readiness and cost model per user. Phase 2: canary stages with task-success, latency, cost and support-rate thresholds; automatic halt on regression. Phase 3: GA with weekly quality audits and monthly eval refresh from production failures. Model/prompt freeze during stages keeps metric movements attributable. Rollback under 30 minutes is rehearsed, not assumed.

## Alternates — and when each wins

- Direct GA launch: wins on speed for low-risk features; loses when long-tail inputs or load break trust publicly.
- Permanent limited beta: wins on control; loses competitive position and pilot users' patience, and unit costs never reach scale economics.

## Scaling and failure handling

Horizontal stateless serving, sharded vector/cache tiers, queue-based smoothing for async tasks. Provider quotas negotiated ahead of each stage with headroom; multi-provider fallback tested, not assumed. Regional rollout follows data residency and language quality gates, not just demand.

## Cloud deployment (AWS / GCP / Azure)

AWS: ECS/EKS autoscaling, Bedrock provisioned throughput, CloudFront for static/help content. GCP: GKE, Agent Platform (formerly Vertex AI) endpoints with traffic splitting. Azure: AKS, Azure OpenAI PTUs, Front Door. Feature flags and canary analysis tooling cloud-neutral so rollout logic survives provider changes.

## Traps that fail this case

- Extrapolating pilot task-success to long-tail production inputs.
- Freezing nothing during rollout, so regressions cannot be attributed.
- Support team learning about GA from users.
- Cost per user discovered at GA invoice instead of modelled per stage.

## Interview follow-ups

**Canary shows success drop in one language — advance?** Hold stage, slice analysis, fix or gate that language separately; aggregate green does not override slice red.

**Provider throttles at 50% stage?** Fallback routing and queueing engage; quota escalation path pre-agreed; stage holds until headroom proven.

**Support contacts spike but metrics green?** Treat as signal: sample tickets, likely expectation or UX issue metrics miss; gate includes support rate for this reason.

**When do you roll back vs fix forward?** Predefined: safety/privacy or >5-point success drop rolls back immediately; minor issues fix forward within error budget.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: unit cost is a promise that scale must keep

At GA the envelope is $0.38/user/month for 2M users, about $760k/month, with peak load of 1,400 req/s. At $3\times$ (6M users) peak is roughly 4,200 req/s and the envelope $2.28M/month; at $10\times$ (20M users) peak is about 14,000 req/s and $7.6M/month — if the unit cost holds. It holds only through the modelled levers: routing simple tasks to a small model, 22% cache hit rate, and batching async work. Each lever is mix-dependent, and production mix at 20M users includes languages, devices and adversarial inputs the 200-user pilot never saw.

$$C_{\text{month}} = U \times c_{\text{user}},\qquad \frac{\partial C}{\partial h} \approx -U \times c_{\text{uncached}}$$

Concretely, if cache hit rate falls from 22% to 12% because long-tail questions dominate, roughly a tenth of previously cached traffic returns to full-price generation; on a $7.6M/month envelope that is the difference between meeting budget and explaining an overrun. Load testing must scale too: the 2$\times$-peak, 4-hour soak becomes 8,400 req/s at $3\times$ and 28,000 req/s at $10\times$, including provider-throttling simulation, and pre-provisioning for 2$\times$ peak at $46k/month today becomes a serious capacity negotiation rather than a line item. What breaks first is provider quota: rate limits negotiated for 1,400 req/s peak do not stretch to 14,000, and multi-provider fallback must be load-proven, not contractual. Second, human review and support scale with users while quality sampling does not need to: the weekly 2,000-task audit gives roughly $\pm1.3$ percentage points precision near 90% success, adequate globally but useless per language slice, so slice audits multiply. Support is the quiet multiplier — every 1 contact per 1,000 users per month is 2,000 contacts at GA, 6,000 at $3\times$ and 20,000 at $10\times$, which must be staffed before the stage that creates them.

### Failure drill: provider throttling at the 50% stage

Scenario: during the 50% rollout stage the primary provider begins returning 429s at peak; fallback routing sends traffic to a smaller model, and task success in one language slice drops 6 points while the aggregate stays within 2 points of pilot. Detection: provider error rate and p95 latency against the 2.5 s guardrail, canary-versus-control success by language/device slice, and cost-per-user drift as retries multiply. Thresholds are pre-agreed: slice success down more than 5 points, or p95 above 2.5 s for 30 minutes, halts the stage automatically. Response: rollout freezes at 50%, the affected language is gated back to the previous stage, degradation modes engage (cached answers for head queries, honest queueing for async tasks), and the quota-escalation path agreed with the provider is invoked. Rollback of the feature flag to the prior stage must complete inside 30 minutes, rehearsed. Pass criteria: halt triggered by automation rather than a human noticing, no stage advancement until two consecutive days inside thresholds including the damaged slice, and the post-incident review produces a quota headroom requirement per stage before 50% is re-attempted.

### Rollout and operating plan

Stage 0 (SRE + ML lead): load and chaos tests at 2$\times$ projected peak, provider quota headroom confirmed, degradation modes defined per feature, model/prompt freeze declared. Shadow mode (product + eval owner): production traffic mirrored, task-success sampling against pilot baselines, drift dashboards by slice. Canary 1% then 10% (release manager): metric gates on task success, p95 latency, error-budget burn, cost/user and support contacts per 1,000 users; support content, agent macros and on-call rota staffed before 10%, owned by support lead. Stages 50% and GA (PM + FinOps): cost envelope verified per stage, fair-use limits live, weekly 2,000-task quality audit and monthly eval refresh from production failures. Advancement requires two consecutive days within thresholds at each stage, comparing exposed versus control cohorts. Abort triggers: safety or privacy regression, or success drop over 5 points, rolls back immediately; support-rate breach holds the stage even if product metrics are green. The 12-week GA target is subordinate to gates — the schedule slips, the thresholds do not.

### Sources

- [Google SRE Workbook, Canarying Releases](https://sre.google/workbook/canarying-releases/)
- [Kubernetes documentation, Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)

## Scoring rubric

| Dimension | What earns full marks |
|---|---|
| Scope | Clarifying answers converted into hard constraints |
| Numbers | Volumes, latency budgets and staffing computed step by step |
| System | Components separated by trust and latency; audit everywhere |
| Assurance | Offline/online evals with thresholds and slice checks |
| Value | Dominant cost named; savings measured, not claimed |
| Defence | Follow-ups answered with mechanisms, not slogans |

## 60–90 second closing

Scaling is a sequence of evidence gates, not a launch date: shadow, canary, staged percentages, each with quality, latency, cost and support thresholds. Pilot success earns the right to test at scale, nothing more.
