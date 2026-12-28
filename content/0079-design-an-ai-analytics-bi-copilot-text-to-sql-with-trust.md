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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: wrong answers scale faster than query bills

At $3\times$ the copilot serves about 11,400 users and 126k questions/day; at $10\times$, roughly 38,000 users and 420k questions/day. Generation cost scales linearly from $840/day to $2,520 and $8,400; warehouse compute, the dominant line at $4.6k/day, reaches about $13.8k and $46k/day if the $0.11/question average holds — a total near $54k/day at $10\times$. Whether it holds depends on cache and scan-cap discipline: the 2 TB/question cap is a guardrail, not a budget, since 42k questions at the cap would be an absurd 84 PB/day of scans.

$$Q_{\text{concurrent}} \approx \lambda_{\text{peak}} \times W,\qquad W \approx 20\text{ s at p95}$$

Monday reporting peaks make concurrency the real capacity question: if a tenth of daily questions land in the peak hour, arrival rate is about 1.2 questions/s today and 11.7/s at $10\times$, implying roughly 23 versus 234 concurrent warehouse queries at p95 duration — workload management and result caching for head questions decide whether p95 stays under 20 s. What breaks first, though, is trust arithmetic. At the 80% first-try correctness target, 20% of 42k questions is 8,400 wrong or unhelpful answers/day today; at $10\times$ it is 84,000/day, and analyst triage of feedback cannot scale to meet it — sampling, clustering of failed questions and semantic-model fixes must replace per-question review. Second, certification throughput: 140 certified semantic models and a 1,200-question golden set grow by domain, each needing an owner, definitions and reconciliation tests; user growth does not certify models faster, so domain expansion becomes the queue. Third, definition drift: more users means more cached answers invalidated per metric redefinition, and every stale cached number is a potential screenshot in a board pack.

### Failure drill: a join fan-out doubles reported revenue

Scenario: a semantic-model update introduces a join path that fans out order lines, and 'revenue by region' answers double overnight; the SQL is valid, RLS is intact, and the chart looks plausible. Detection: result sanity checks comparing period-over-period movement (a near-$2\times$ jump flags), golden-set regression on the 1,200 questions before the model version promotes, analyst override rate and thumbs-down clustering on revenue questions, and warehouse row-count anomalies. Threshold: golden execution accuracy for the sales domain dropping below its gate, or sanity-check flags on more than 1% of answers in an hour, pages the analytics-engineering on-call. Response: roll the semantic model back to the prior version, invalidate cached answers citing the bad version, and attach a correction banner to answers served in the window where they are retrievable; the copilot degrades to clarifying-question mode for revenue metrics until fixed. Pass criteria: bad version never reaches finance-adjacent domains (90% gate), affected answers enumerated from logs with definition versions, a fan-out test (row-count preservation per join) added to certification, and the golden set gains the exact failing questions before re-promotion.

### Rollout and operating plan

Phase 1 (analytics engineering + domain owners): certify sales and product-usage semantic models with definitions, owners and freshness; build the 1,200-question golden set; SQL validator with read-only checks, allowlists and 2 TB scan cap; execution under each user's warehouse identity so RBAC/RLS enforce natively. Gate: 80% execution accuracy overall, 90% finance-adjacent, injection suite failing 100% of bypass attempts. Phase 2 (product + BI enablement): pilot with 300 users, acceptance and analyst-override telemetry, weekly triage splitting failures into semantic gaps versus generation errors. Phase 3 (data platform + security): expand domains only as models certify, Monday-peak load management and result caching tuned, cost per question reported beside acceptance rate. Success gates: analyst ad-hoc queue down 50% from 900 requests/week, zero RLS bypasses, every answer showing SQL, definitions and freshness. Abort triggers: any confirmed RLS bypass disables the copilot pending security review; warehouse cost per question doubling for a week freezes new-domain launches. Expansion is earned per domain, never granted by user demand alone.

### Sources

- [Google Cloud documentation, Introduction to BigQuery row-level security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro)
- [Yu et al., Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Semantic Parsing and Text-to-SQL Task, arXiv:1809.08887](https://arxiv.org/abs/1809.08887)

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
