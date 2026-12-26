---
title: Design an AI Analytics / BI Copilot (Text-to-SQL with Trust)
group: AI System Design
order: 79
---

# Design an AI Analytics / BI Copilot (Text-to-SQL with Trust)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

Business users want a text-to-SQL analytics copilot over the warehouse: natural-language questions, trustworthy SQL, charts and explanations — without wrong numbers reaching decisions or row-level security being bypassed.

**Objective.** North-star: 80% of common questions answered correctly first try on the golden set; analyst ad-hoc request queue down 50% (hypothetical). Guardrails: zero row-level-security bypasses, every answer shows SQL and data freshness, ambiguous questions ask rather than guess.

## Clarifying questions (with the answers assumed)

- **Which data domains first?** Sales and product usage with mature semantic models; finance joins later after reconciliation tests.
- **Who can ask what?** Warehouse RBAC and row-level security inherited per user; the copilot never uses a superuser connection.
- **What counts as correct?** Result-set match on golden questions plus definition match (e.g. 'active user' per semantic layer).

## Capacity exhibit

Start from demand, not from a diagram for “Design an AI Analytics / BI Copilot (Text-to-SQL with Trust)”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Users | 3,800 business users, 42k questions/day peak (hypothetical) |  |
| Warehouse | 1,900 tables, 140 certified semantic models | Copilot restricted to certified layer initially |
| Latency | p95 answer under 20 s incl. query execution | SQL generation under 4 s |
| Query cost | Guardrail: estimated scan cap 2 TB/question | Result cache for repeated dashboard-style asks |

## Diagram

```text
Question -> schema linking (semantic models + glossary synonyms)
  -> ambiguous metric? clarifying question with options
  -> LLM writes SQL vs certified semantic layer (not raw tables)
  -> validator: read-only, allowed tables, dry-run cost (scan cap)
  -> execute under user's warehouse identity (RBAC/RLS native)
Answer: chart + SQL + definitions + freshness; feedback triaged
```

## Architecture

Components for “Design an AI Analytics / BI Copilot (Text-to-SQL with Trust)” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Semantic layer first: certified metrics/dimensions with definitions, owners and freshness; LLM generates SQL against semantic models, not raw tables.
- Schema linking retrieves relevant models/columns via embeddings plus business glossary synonyms; ambiguous metric matches trigger clarifying question with options.
- SQL validator: parse tree checks (read-only, allowed tables, mandatory filters), cost estimation via dry-run, and result sanity checks (row counts, null spikes, period comparisons).
- Execution under user's own warehouse identity so RBAC/RLS enforce natively; results rendered with chart, SQL, definitions used and freshness timestamp.
- Feedback loop: thumbs/edits captured, failed questions triaged weekly into semantic-model gaps vs generation errors.

## Data and model design

Golden set of 1,200 questions with verified SQL/results, refreshed as definitions change; definition drift (metric redefined) versions semantic models and invalidates cached answers. Few-shot examples drawn from certified query history, deduplicated and PII-screened. Join-path correctness is the dominant error class, so certified join graphs constrain generation rather than hoping the model infers keys.

## Evals, safety and observability

Offline: execution accuracy and result-match on golden set by domain; gate 80% overall, 90% for finance-adjacent. Safety tests: prompt-injection attempts to bypass RLS or exfiltrate, must fail 100%. Online: answer acceptance rate, clarification rate, analyst override rate, warehouse cost per question. Wrong-answer incident review like a data-quality incident, with definition fixes tracked.

## Cost exhibit

LLM generation ~$0.02/question x 42k = $840/day; warehouse compute dominates at ~$0.11/question average after caching and scan caps = $4.6k/day. Analyst time released: 50% of 900 ad-hoc requests/week x 2.5 h = 1,125 h/week. Scan-cap and cache discipline decide whether the copilot is cheaper than the analysts it assists.

## Recommendation and phased rollout

**Recommendation.** Build on the semantic layer with identity passthrough; raw-table generation is out of scope. Phase 1: certify sales and product-usage semantic models, golden set of 1,200 questions, SQL validator and scan caps. Phase 2: pilot with 300 users, acceptance and analyst-override telemetry, weekly failure triage into semantic gaps versus generation errors. Phase 3: expand domains only as their semantic models certify and execution accuracy gates pass. Every answer shows SQL, definitions and freshness.

## Alternates — and when each wins

- Dashboard/BI only with more analyst capacity: wins for stable recurring questions; loses on ad-hoc long tail and queue latency.
- LLM over raw schema without semantic layer: wins on demo speed; loses on definition consistency, join errors and security review — the usual production failure.

## Scaling and failure handling

Question peaks align with Monday reporting; result cache and pre-aggregation for head questions flatten warehouse load. Concurrency governed by warehouse workload management per user group; expensive questions queue with honest ETAs. New domains onboard by certifying semantic models, not by prompt tweaks.

## Cloud deployment (AWS / GCP / Azure)

AWS: Redshift + QuickSight ecosystem, Bedrock for generation, Lake Formation permissions. GCP: BigQuery with row-level security, Looker semantic layer, Agent Platform (formerly Vertex AI). Azure: Fabric (Synapse for existing estates), Power BI semantic models, Azure OpenAI. The semantic layer and identity passthrough matter more than which LLM writes the SQL.

## Traps that fail this case

- Generating SQL against raw tables with three definitions of revenue.
- Superuser warehouse connection bypassing row-level security.
- Confident answers to ambiguous questions instead of clarifying.
- No scan-cost guardrails — one question, one enormous bill.

## Interview follow-ups

**User disputes a number — resolution path?** Show SQL, definitions, freshness and lineage; one-click analyst review; confirmed errors fix semantic model and golden set, not just the answer.

**Metric definition changes mid-quarter?** Versioned semantic model, cached answers invalidated, answers cite definition version and effective date.

**Injection via question text to dump tables?** Validator allowlists, read-only user identity, RLS enforcement in warehouse; adversarial suite gates releases.

**How do you expand domains safely?** Certify semantic models with owners and golden questions per domain; domain launches gated on execution accuracy.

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

Trust comes from the semantic layer, identity passthrough and visible SQL — the LLM is the interface, not the source of truth. Execution accuracy on golden questions and cost per answered question decide whether expansion is earned.
