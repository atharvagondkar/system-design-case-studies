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
