---
title: Design a Multi-Cloud LLM Gateway (Routing, Fallback, Governance)
group: AI System Design
order: 68
---

# Design a Multi-Cloud LLM Gateway (Routing, Fallback, Governance)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A company uses models from several providers and clouds and wants one LLM gateway: unified API, routing by cost/latency/quality, fallback on provider failure, rate limits, caching and governance (budgets, audit, data policies) for dozens of internal teams.

**Objective.** North-star: 99.95% gateway availability and cost per successful task down 25% via routing/caching (hypothetical). Guardrails: added p95 latency under 25 ms, zero requests routed to providers violating a team's data policy, budget overruns blocked before month-end surprise.

## Clarifying questions (with the answers assumed)

- **Which providers and data classes?** Two frontier APIs, one cloud-hosted open model, one in-VPC model for restricted data; policy tags travel with each request.
- **Routing objective order?** Hard constraints first (data, region), then quality floor per use case, then cost/latency optimisation.
- **Who owns budgets?** Teams get monthly token budgets with alerts at 50/80/100% and hard caps for non-prod.

## Capacity exhibit

Capacity first for “Design a Multi-Cloud LLM Gateway (Routing, Fallback, Governance)”: the numbers in this exhibit are hypothetical teaching values, but the arithmetic — peak factors, handling time, headroom — is the part to defend.

| Quantity | Value | Derivation |
|---|---|---|
| Traffic | 38M requests/day across 60 teams (hypothetical) | Peak 1,900 req/s |
| Tokens | Avg 1.8k in / 450 out = 85B tokens/day | Blended $4.10/M tokens before optimisation |
| Cache potential | 18% near-duplicate prompts in support/search | Semantic cache target hit rate 12% |
| Fallback need | Provider 5xx/throttling ~0.4% of requests | Retry budget capped to avoid storms |

## Diagram

```text
Team app -> gateway (auth, rate limits, policy tags: data class,
  region, retention) -> semantic/exact cache check
  -> router: constraints filter, then score (quality/latency/price)
  -> provider adapters (normalised APIs, circuit breakers, fallback)
Metering per request (tokens/cost/cache/fallback) -> billing/alerts
```

## Architecture

Read the “Design a Multi-Cloud LLM Gateway (Routing, Fallback, Governance)” design as a flow: intake, decision, action, audit. Anything that cannot be audited does not ship.

- Edge gateway authenticates team keys, enforces rate limits (token bucket per team/model) and stamps policy tags (data class, region, retention).
- Router scores candidate deployments on predicted quality for the task type, current latency, price and health; constraints filter before scoring.
- Provider adapters normalise APIs (streaming, tool calls, embeddings) and translate error codes into a common retry/fallback policy with circuit breakers.
- Semantic cache checks embedding similarity plus policy scope; exact cache for deterministic temperature-0 calls. Cache keys include model/policy version.
- Metering pipeline emits per-request usage (tokens, cost, latency, cache hit, fallback) to billing and observability within 60 s.

## Data and model design

Routing quality priors come from offline evals per task family (summarisation, code, extraction) refreshed monthly and from online signals (user thumbs, task success, edit rate). Prompt/response logging is opt-in per data class with redaction; restricted class logs metadata only. Provider data terms (retention, training use, region) encoded as machine-checked policy, reviewed when contracts change.

## Evals, safety and observability

Gateway evals: routing regret measured by sampling 0.5% of traffic to shadow-score alternative models; quality floor breaches alert per use case. Reliability: chaos drills kill a provider weekly in staging, monthly game-day in prod with fallback success >=99% of affected requests. Cost eval: weekly report of cost per successful task by team, not cost per token alone.

## Cost exhibit

Baseline spend 85B tokens/day at blended $4.10/M = $348k/day. Routing 35% of simple tasks to a model at 1/6 price saves ~$88k/day; 12% cache hit saves ~$34k/day after cache infra; total ~$226k/day, a 35% cut, before quality guardrails trim it to the 25% target. Gateway infra itself ~$9k/day at peak provisioning.

## Recommendation and phased rollout

**Recommendation.** Build the gateway with policy-tagged routing, fallback and metering before optimising price. Phase 1: onboard top 10 teams by spend, enforce data-policy constraints and budgets in observe mode. Phase 2: enable cost routing and semantic cache for eligible use cases with quality floors from eval suites; shadow-score alternatives on 0.5% of traffic. Phase 3: all teams, hard budget caps for non-prod, weekly cost-per-successful-task reporting. Gate routing expansion on quality-floor adherence per use case; savings that breach floors are reversed automatically.

## Alternates — and when each wins

- Single-provider direct integration per team: wins for a two-team company; loses governance, fallback and negotiating leverage at 60 teams.
- Open-source gateway (LiteLLM-style) self-hosted: wins on control and licence cost; loses managed policy, billing and support — budget 1-2 engineers to run it well.

## Scaling and failure handling

Stateless gateway scales horizontally; the hot spots are rate-limit counters and cache, both sharded by team/key. Provider throttling handled by queueing low-priority batch traffic and shedding with clear 429 semantics. Multi-region active-active with policy config replicated; metering tolerates minutes of lag, enforcement does not.

## Cloud deployment (AWS / GCP / Azure)

AWS: ALB + ECS/EKS gateway, Bedrock as one provider, ElastiCache for limits/cache. GCP: GKE + Apigee front door, Agent Platform (formerly Vertex AI) models. Azure: APIM + AKS, Azure OpenAI deployments. Keep gateway cloud-neutral so provider mix, not gateway hosting, drives cloud choice; egress costs modelled per route.

## Traps that fail this case

- Routing purely on price and silently degrading quality floors.
- Semantic cache serving answers across data-policy boundaries.
- Retry storms multiplying provider outages into self-inflicted DDoS.
- Logging full prompts by default and creating a new sensitive-data store.

## Interview follow-ups

**A provider deprecates a model with 30 days' notice — response?** Model registry with deprecation dates, automated eval of successor on golden sets, staged traffic shift with quality gates.

**How do teams debug a bad answer?** Request ID traces route decision, model version, cache status and policy tags; prompt visible only to owning team.

**Streaming and tool calls across providers?** Adapter conformance test suite per provider; features not uniformly supported are capability-flagged, not faked.

**How is budget enforcement fair during incidents?** Incident mode raises caps for on-call use cases with post-hoc review; non-prod sheds first.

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

The gateway earns its keep three ways: constraint-safe routing, fallback that turns provider outages into latency blips, and metering that makes cost per successful task visible per team. Quality floors and policy tags are what separate it from a dumb proxy.
