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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: when $410k a day becomes $4.1M a day

The blended price implied by the exhibit is the anchor: $410k over 85B tokens is about $4.82 per million tokens, before separating input, output, cached and batch rates. Holding mix and prices fixed, $3\times$ scale means 255B tokens/day and roughly $1.23M/day; $10\times$ means 850B tokens/day and $4.1M/day. Metering events rise from 40M/day to 120M and 400M/day respectively — 463 events/s on average at $10\times$, before diurnal peaks — which is routine streaming volume, so raw ingestion is not the first casualty.

$$C_{\text{success}}=\frac{\sum_m T_m p_m + C_{\text{embed}}+C_{\text{eval}}+C_{\text{review}}}{N_{\text{successful tasks}}}$$

What breaks first is the savings pool's composition. The identified levers total $186k/day (routing $88k, context trimming $41k, cache $34k, batching $23k), about 45% of spend. Naively scaling gives $558k/day at $3\times$ and $1.86M/day at $10\times$, but each lever saturates differently: batching is capped by the 22% async share, cache savings by repeated-prefix overlap, and routing by the fraction of tasks a smaller model passes quality floors on. If growth comes from new agentic workloads with long contexts, oversized-context waste (18% of input tokens today) can grow faster than volume, while retry duplication at 4% compounds multiplicatively through agent loops. The second break is governance cardinality: untagged spend at today's 31% is $127k/day; even hitting the 2% target at $10\times$ leaves $82k/day unattributed, more than half of today's untagged absolute amount. Third, provider quotas and committed-use tiers, not the budget service, become binding: local budget counters tolerate eventual reconciliation, but a $10\times$ tenant hits per-model rate limits and must pre-negotiate capacity, changing the blended $p_m$ itself. Platform cost, by contrast, scales sublinearly: $28k/month against $12.3M/month of spend today is 0.23%, and even tripling platform cost at $10\times$ keeps it near 0.07% of the $123M monthly bill — the argument for the platform strengthens, provided savings are measured per successful task rather than extrapolated.

### Failure drill: a price-table error exhausts budgets

Scenario: a new model's price is entered per thousand tokens instead of per million in the versioned price table, inflating metered cost $1000\times$ for that model; hard caps trip within minutes and block a production incident response. Detection: cap-rejection rate spikes above 1% of requests for one model class, spend velocity per key exceeds its streaming baseline by $10\times$, and the daily invoice reconciliation diverges beyond the 1% gate — but the drill requires the first two signals to fire within five minutes, not at reconciliation. Response: the on-call platform engineer freezes hard-cap enforcement to soft-alert mode (incident override, audited), rolls the price table back to the prior version, and replays metering events to restate team balances; chargeback entries for the window are reversed as a compensating ledger entry, never edited in place. Degradation path: routing and cache advisors keep running, since they do not depend on the corrupted price row, but savings claims for the window are voided. Pass criteria: detection under five minutes, enforcement restored within one hour, restated totals within 1% of provider invoices, and a pre-production price-table validation (unit checks plus a canary key with synthetic traffic) added before hard caps re-enable.

### Rollout and operating plan

Weeks 1–8 (platform lead + FinOps analyst): tagging enforcement in the gateway, showback dashboards, reconciliation gate at 1%; abort chargeback planning if tagging coverage is below 95% by week 6. Weeks 9–16 (optimisation engineer + use-case product owners): routing, trimming, batching and cache experiments at 10% traffic each, promoted only when task success stays inside the quality floor and measured saving exceeds half the advisor estimate. Quarter 2 (finance partner + platform lead): chargeback with soft-then-hard caps, incident override rehearsed monthly. Success gates: cost per successful task down 30% over two quarters, forecast error under 10% monthly, untagged spend under 2%. Abort/rollback triggers: any optimisation cohort breaching its quality floor for two consecutive days reverts automatically; cap rejections affecting incident traffic suspend hard caps pending review. The weekly finance pack remains the operating rhythm, with price effects and engineering effects reported separately so a provider price cut is never booked as platform savings.

### Sources

- [OpenAI, Batch API guide (asynchronous processing at reduced cost)](https://platform.openai.com/docs/guides/batch)
- [Anthropic, Prompt caching documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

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
