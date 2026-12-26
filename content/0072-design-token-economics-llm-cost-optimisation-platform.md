---
title: Design Token Economics & LLM Cost Optimisation Platform
group: AI System Design
order: 72
---

# Design Token Economics & LLM Cost Optimisation Platform

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

LLM spend is growing 20% month-on-month across teams with no attribution. Build a token-economics platform: metering, budgets, routing and prompt optimisation, chargeback, and anomaly detection so cost per successful task falls without quality loss.

**Objective.** North-star: cost per successful task down 30% in two quarters (hypothetical). Guardrails: quality metrics per use case held within agreed floors; finance forecast error under 10% monthly; no team blocked mid-incident by budget caps.

## Clarifying questions (with the answers assumed)

- **What counts as a successful task?** Per use case: resolved ticket, accepted summary, merged code suggestion — defined with product owners, not platform alone.
- **Chargeback or showback?** Showback first quarter, chargeback after metering trust is established.
- **Where can optimisation act?** Model routing, caching, prompt compression, output-length control, batching for async work.

## Capacity exhibit

Size the system for “Design Token Economics & LLM Cost Optimisation Platform” before choosing components. The exhibit below uses labelled hypothetical volumes; replace them with measured traffic in a real interview and recompute the same way.

| Quantity | Value | Derivation |
|---|---|---|
| Spend | ~$410k/day across providers (hypothetical) | 85B tokens/day blended |
| Attribution gap | 31% of spend untagged today | Target under 2% in 60 days |
| Waste signals | Retry duplication 4%, oversized context 18% of input tokens | From sampled trace analysis |
| Async share | 22% of requests are batchable | Batch APIs price ~50% below realtime |

## Diagram

```text
Gateway metering: team/use-case tags, tokens, provider cost
  -> daily reconciliation vs provider invoices (price vs usage)
Budget service: soft alerts + hard caps per team/model class
Advisors: route-down, trim context, cap output, cache (saving est.)
Anomaly detector: spend velocity per key -> leaked-key/retry alarms
```

## Architecture

The “Design Token Economics & LLM Cost Optimisation Platform” architecture separates the fast path from the judgement path, so expensive or human steps only touch the traffic that needs them.

- Metering at the gateway: every request tagged team/use-case/environment, tokens and provider cost recorded, reconciled daily against provider invoices.
- Budget service with soft alerts and hard caps per team/model class; incident-mode override with audit.
- Optimisation advisors: per-use-case recommendations (route simple tasks down, trim retrieved context, cap output tokens, enable cache) with estimated savings and quality risk.
- Prompt/context analytics flag bloated system prompts, duplicated few-shots and stale retrieved chunks; A/B harness verifies quality before rollout.
- Anomaly detector on spend velocity per key/team catches leaked keys, retry storms and runaway agents within minutes, auto-throttling non-prod first.

## Data and model design

Cost model includes hidden lines: embeddings, guardrails, evals, human review and retry multiplication — cost per successful task, not per token. Quality floors come from each use case's eval suite; optimiser proposals must pass the suite in shadow before applying. Price tables versioned per provider/model with effective dates so historical reports stay correct after price changes.

## Evals, safety and observability

Weekly finance pack: spend vs forecast, savings realised vs projected per optimisation, quality floor status. Optimisation experiments run as controlled rollouts (10% traffic) measuring task success and cost jointly; savings claimed only from measured deltas. Metering accuracy gate: gateway totals within 1% of provider invoices monthly.

## Cost exhibit

Platform run cost ~$28k/month (infra + 1.5 engineers amortised). Identified savings: routing $88k/day potential, context trimming $41k/day, batching $23k/day, cache $34k/day — capturing even one-third pays back 60x. The report separates price effects (provider cuts) from engineering effects so teams get credit correctly.

## Recommendation and phased rollout

**Recommendation.** Meter first, optimise second, charge back third. Phase 1 (60 days): tagging coverage from 69% to above 98%, invoice reconciliation within 1%, showback dashboards per team. Phase 2: routing, context trimming, batching and cache optimisations rolled out as controlled experiments against quality floors. Phase 3: chargeback with budget caps and incident overrides. Report savings split into price effects versus engineering effects, and cost per successful task per use case — never token spend alone.

## Alternates — and when each wins

- Finance-led caps without tooling: wins for one quarter of cost control; loses quality visibility and drives shadow AI spend.
- Provider-native billing dashboards only: win for single-provider shops; lose cross-provider attribution, task-level success and optimisation advice.

## Scaling and failure handling

Metering pipeline handles 40M events/day with minute-level aggregation; enforcement path (budget checks) uses local counters with eventual reconciliation to avoid adding latency. Price or model changes propagate as config; anomaly detection scales per key with streaming baselines.

## Cloud deployment (AWS / GCP / Azure)

AWS: Cost Explorer + Bedrock usage, Athena over gateway logs. GCP: Billing export to BigQuery, Agent Platform (formerly Vertex AI) usage. Azure: Cost Management, Azure OpenAI metrics. The metering schema stays provider-neutral in the warehouse; cloud billing tools reconcile, they do not define the model.

## Traps that fail this case

- Celebrating cost-per-token cuts while task success quietly falls.
- Hard caps blocking incident response or a launch spike.
- Attribution tags optional, so 31% untagged becomes permanent.
- Optimising prompts without eval gates and breaking edge cases.

## Interview follow-ups

**A team's spend triples overnight — first moves?** Anomaly alert with top keys/use cases, check retry/agent loops, throttle non-prod, page owner with trace samples.

**How do you price internal shared models?** Fully loaded GPU cost per token at target utilisation, published monthly; teams compare honestly vs APIs.

**Quality floor vs savings conflict — who decides?** Product owner signs the trade-off with eval evidence; platform never silently degrades.

**Forecasting next quarter?** Usage growth by use case x committed price changes, with scenario bands; error tracked and explained monthly.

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

Token economics works when success, not tokens, is the denominator and every optimisation passes a quality gate. Metering trust first, then routing/caching/context savings, with anomaly detection catching the expensive surprises early.
