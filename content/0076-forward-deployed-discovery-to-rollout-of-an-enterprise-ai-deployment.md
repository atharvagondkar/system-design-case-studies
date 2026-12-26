---
title: Forward-Deployed: Discovery to Rollout of an Enterprise AI Deployment
group: AI System Design
order: 76
---

# Forward-Deployed: Discovery to Rollout of an Enterprise AI Deployment

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A forward-deployed team must take an enterprise AI deployment from discovery to rollout: stakeholder mapping, use-case selection, data access, pilot design, integration, change management and scale-up across business units.

**Objective.** North-star: pilot proves agreed outcome metric in 10 weeks; rollout to 3 business units in 6 months with adoption above 70% of target users (hypothetical). Guardrails: security review passed before production data access; success criteria signed before pilot starts.

## Clarifying questions (with the answers assumed)

- **Who owns the outcome and budget?** Named business sponsor with P&L metric; IT/security as partners, not gatekeepers discovered late.
- **What data and systems are in scope?** Inventory sources, owners, access path and classification in week 1-2; data access is the usual critical path.
- **What does the pilot have to prove, to whom?** Metric, threshold, sample size and decision date agreed in writing before building.

## Capacity exhibit

Start from demand, not from a diagram for “Forward-Deployed: Discovery to Rollout of an Enterprise AI Deployment”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Discovery | Weeks 1-3: 25 stakeholder interviews, process mining on 6 candidate workflows (hypothetical) |  |
| Pilot | 120 users, 1 business unit, 6 weeks live | Baseline metric measured 4 weeks prior |
| Integration | 4 systems: IdP, CRM, document store, data warehouse | SSO + ACL mirroring mandatory |
| Rollout | 3 BUs, 2,400 users by month 6 | Support model: champions per BU + vendor office hours |

## Diagram

```text
Discovery (wks 1-3): observe workflows, baseline volume/error/cost
  -> score use cases (value x feasibility x data readiness) -> pick 1
Blueprint: customer-cloud architecture, data flows, eval + rollback
  -> security review in week 3
Pilot: thin slice, 120 users, real data, outcome+adoption metrics
Scale factory: onboarding pack per BU (data, security, training)
```

## Architecture

Components for “Forward-Deployed: Discovery to Rollout of an Enterprise AI Deployment” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Discovery kit: workflow observation, volume/error/cost baseline per candidate use case, scored by value x feasibility x data readiness; pick one pilot, park the rest visibly.
- Solution blueprint: architecture within customer cloud/VPC, data flows with classification, integration points, eval plan, and rollback — reviewed with security in week 3, not week 9.
- Pilot build: thin vertical slice on real data for the 120-user cohort, instrumentation for outcome metric and adoption from day one.
- Enablement: role-based training, champion network, in-workflow help, feedback channel with 48 h response SLA during pilot.
- Scale factory: repeatable onboarding pack (data checklist, security pack, training, comms) so BU 2 and 3 take weeks, not quarters.

## Data and model design

Eval set built from customer examples during discovery — the pilot is judged on their cases, not vendor demos. Baseline measurement uses existing system data where possible to avoid survey bias. Data access requests filed in week 1 with classification and retention terms; synthetic/masked data unblocks build while approvals run. Adoption telemetry (active users, task completion, override rate) treated as product data with customer ownership.

## Evals, safety and observability

Pilot gates: outcome metric vs baseline with pre-agreed threshold, user adoption and satisfaction, eval quality on customer golden set, security/ops readiness. Go/no-go meeting with sponsor on the decision date; a failed gate triggers fix-or-stop, not silent extension. Rollout waves gated on support ticket rates and champion readiness per BU.

## Cost exhibit

FDE team: 2 engineers + 1 PM/DS for pilot quarter ~$210k loaded; customer internal time budgeted explicitly (sponsor 2 h/week, SMEs 4 h/week, security review). Pilot value case: workflow saves 11 min x 9,000 tasks/month x $0.95/min = $94k/month at full BU scale; payback inside rollout quarter if adoption holds.

## Recommendation and phased rollout

**Recommendation.** Run discovery-to-rollout as an outcome programme with signed success criteria. Phase 1 (weeks 1-3): stakeholder map, workflow baselines, use-case scoring, security engagement and data-access requests filed. Phase 2: 120-user pilot on real data with adoption and outcome instrumentation; go/no-go on the agreed date. Phase 3: scale factory onboarding for further business units with champions and support model. A pilot that misses its gate is fixed or stopped explicitly — silent extension destroys credibility for rollout.

## Alternates — and when each wins

- Big-bang enterprise rollout: wins on licence economics; loses on adoption, security surprises and unproven value at scale.
- Customer self-serve deployment with docs only: wins on vendor cost; loses where integration, data access and change management are the real work — which is most enterprise AI.

## Scaling and failure handling

Scaling constraint is organisational: data access per BU, local process variants, training capacity. Technical scale pre-provisioned; rollout waves sized by support capacity (1 champion per 150 users). Localisation and works-council/union consultation scheduled per region where employee monitoring concerns apply.

## Cloud deployment (AWS / GCP / Azure)

Deploy in customer cloud: AWS (Bedrock/SageMaker in their VPC), GCP (Agent Platform (formerly Vertex AI), VPC-SC), or Azure (Azure OpenAI, Private Endpoints) following customer estate. Artefacts, evals and runbooks handed over in customer repos; no vendor-side data retention by default.

## Traps that fail this case

- Pilot on cherry-picked easy cases that cannot scale to real mix.
- Success criteria negotiated after results arrive.
- Security engaged at week 9, discovering a data-classification blocker.
- Training treated as a launch email instead of workflow change.

## Interview follow-ups

**Sponsor leaves mid-pilot?** Steering group with deputy sponsor and written success criteria survives personnel change; re-confirm metric with successor in week one.

**Data access delayed 6 weeks?** Masked/synthetic data keeps build moving; pilot clock and gates renegotiated transparently, not compressed silently.

**Users route around the tool?** Adoption telemetry plus champion interviews; usually workflow fit or trust — fix the step that adds work, publish override-rate improvements.

**Pilot succeeds but BU2 process differs?** Variant analysis in scale factory; configure, don't fork — forks kill upgrade path.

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

Forward deployment is outcome engineering: baseline first, signed success criteria, security early, thin pilot on real data, then a repeatable scale pack. Adoption and outcome metric, not licences deployed, define rollout progress.
