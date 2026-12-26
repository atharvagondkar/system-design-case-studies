---
title: Design an SRE / Incident-Response AI Copilot
group: AI System Design
order: 88
---

# Design an SRE / Incident-Response AI Copilot

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

An SRE incident-response copilot correlates alerts, retrieves runbooks and past incidents, proposes diagnostic steps and draft communications, and executes only approved low-risk actions — during real outages, under time pressure.

**Objective.** North-star: MTTR down 25% and time-to-first-diagnosis under 5 min for common incident classes (hypothetical). Guardrails: no unapproved production mutations, every suggestion cited to runbook/telemetry, copilot itself meets 99.9% availability during incidents.

## Clarifying questions (with the answers assumed)

- **Which services and incident classes first?** Top 10 services by incident volume; known classes (deploy regression, saturation, dependency failure) before novel ones.
- **Action autonomy?** Read-only diagnostics auto-run; mutations require named human approval; a small allowlist of reversible actions pre-approved per service.
- **Data sources?** Metrics, logs, traces, deploys, feature flags, past postmortems, runbooks with owners and freshness dates.

## Capacity exhibit

Start from demand, not from a diagram for “Design an SRE / Incident-Response AI Copilot”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Incidents | 1,450/month, 6% Sev1/2 (hypothetical) | Alert volume 92k/month before correlation |
| Telemetry | 38 TB logs/day, metrics 2.1M series | Copilot queries summarised views, not raw firehose |
| Diagnosis target | First useful hypothesis under 5 min | Vs 18 min baseline median |
| Action allowlist | 14 reversible actions (rollback, scale, flag off) | Each with blast-radius limits |

## Diagram

```text
Alerts -> correlation (topology + deploy timeline) -> one incident
Context builder: deploys, flags, saturation, similar past incidents
  -> diagnostic planner: read-only checks executed, hypotheses scored
Runbook retrieval (freshness/owner; stale flagged unverified)
Actions: allowlisted + reversible only, blast-radius limits, approval
Comms drafter -> status updates (human-approved); postmortem draft
```

## Architecture

Components for “Design an SRE / Incident-Response AI Copilot” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Alert correlation groups symptoms by service topology and deploy timeline, suppressing duplicate pages into one incident context.
- Context builder assembles recent deploys, flag changes, saturation signals, dependency health and similar past incidents into an evidence pack.
- Diagnostic planner proposes read-only checks (queries, dashboards) and executes them, updating hypotheses with results and confidence.
- Runbook retrieval with freshness/owner metadata; stale runbooks flagged, steps adapted to current architecture or marked unverified.
- Comms drafter produces status updates from incident timeline for human approval; postmortem draft auto-assembled from actions and telemetry.

## Data and model design

Past postmortems are training/eval gold: replay historical incidents to test whether copilot would surface the true cause early. Runbook quality varies wildly — ownership and last-verified dates are ranking signals, and incident usage feeds runbook improvement queue. Telemetry access is read-only scoped per service; secrets in logs redacted before LLM context. Hypothesis ranking calibrated: show evidence for and against, not single confident answer.

## Evals, safety and observability

Offline: incident replay suite (300 historical incidents) measuring time-to-correct-hypothesis and false-lead rate. Game days monthly with copilot in loop. Online: MTTR by class, suggestion acceptance, action approval/rejection, comms edit distance. Any unapproved mutation or misleading status draft triggers safety review and autonomy reduction.

## Cost exhibit

Inference/telemetry queries ~$19k/month; integration and runbook curation staffing dominates year one. Value: Sev1/2 incidents 87/month x 25% MTTR cut on 74 min median = ~27 incident-hours/month avoided, plus reduced escalation load. Price against downtime cost per service tier, not generic averages.

## Recommendation and phased rollout

**Recommendation.** Deploy the copilot read-only first, autonomy earned per action. Phase 1: alert correlation, evidence packs, runbook retrieval with freshness flags for top 10 services; replay suite on 300 historical incidents. Phase 2: diagnostic planner executing read-only checks, comms drafting, game days. Phase 3: allowlisted reversible actions with approval and blast-radius limits. Gate on time-to-correct-hypothesis, MTTR by class and suggestion acceptance. On-call trust is built by publishing copilot performance after every major incident — hypotheses offered, which proved correct, actions approved — so responders calibrate reliance on evidence rather than anecdote.

## Alternates — and when each wins

- AIOps alert-correlation vendor only: wins on noise reduction; loses runbook reasoning, diagnostics and comms drafting.
- Chatbot over runbooks: wins demo speed; loses live telemetry context, hypothesis testing and action governance — dangerous confidence during outages.

## Scaling and failure handling

Incident storms correlate across services; copilot scales read paths and caches topology/runbooks. If LLM provider fails, fall back to correlation + runbook links (still useful). Multi-region: copilot deployed per region so a regional outage does not kill the helper for that region.

## Cloud deployment (AWS / GCP / Azure)

AWS: CloudWatch/AMP, EKS, Bedrock, Systems Manager runbooks. GCP: Cloud Monitoring/Logging, GKE, Agent Platform (formerly Vertex AI). Azure: Azure Monitor, AKS, Azure OpenAI, Automation runbooks. Observability stack integration (Datadog/Grafana/PagerDuty) matters more than cloud brand.

## Traps that fail this case

- Autonomous mutations during novel incidents without approval.
- Confident single-cause answers hiding competing hypotheses.
- Stale runbooks presented as verified procedure.
- Copilot hosted in the same failure domain it must help debug.

## Interview follow-ups

**Copilot hypothesis is wrong and team follows it — mitigation?** Evidence-for/against display, competing hypotheses, cheap falsification checks first; postmortem reviews copilot influence.

**Runbook step is outdated mid-incident?** Freshness flags, owner paging option, deviation logged to runbook queue with incident link.

**Approval fatigue for low-risk actions?** Expand allowlist only with incident evidence and service-owner sign-off; audit every execution.

**How do you prove MTTR impact?** Matched incident-class comparison and replay suite, not raw MTTR trend confounded by incident mix.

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

The copilot compresses diagnosis: correlated alerts, evidence packs, tested hypotheses, cited runbooks, human-approved actions. MTTR by incident class and suggestion quality — with autonomy earned per action — define success.
