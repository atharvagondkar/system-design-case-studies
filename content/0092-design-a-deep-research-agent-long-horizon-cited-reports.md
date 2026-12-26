---
title: Design a Deep Research Agent (Long-Horizon, Cited Reports)
group: AI System Design
order: 92
---

# Design a Deep Research Agent (Long-Horizon, Cited Reports)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A deep-research agent produces long-horizon cited reports: planning, searching many sources, reading, synthesising, verifying claims and writing — over tens of minutes, with budget controls and citation integrity.

**Objective.** North-star: report quality rated expert-level on evaluation rubric for scoped questions, citation accuracy above 95% (hypothetical). Guardrails: per-run token/time budget enforced, claims traceable to sources, uncertainty and disagreement surfaced, no fabricated references.

## Clarifying questions (with the answers assumed)

- **Which research tasks?** Market/technical/competitive briefs with defined scope and audience; exclude real-time or paywalled-only topics initially.
- **Source policy?** Allowlisted source classes, primary sources preferred, date ranges and geography specified per run.
- **Human role?** User approves plan and outline; final report reviewed before external use in regulated contexts.

## Capacity exhibit

Capacity first for “Design a Deep Research Agent (Long-Horizon, Cited Reports)”: the numbers in this exhibit are hypothetical teaching values, but the arithmetic — peak factors, handling time, headroom — is the part to defend.

| Quantity | Value | Derivation |
|---|---|---|
| Runs | 14k reports/day, median 22 min wall time (hypothetical) | Peak 900 concurrent runs |
| Sources per run | Median 46 documents read, 18 cited | Search queries ~30/run |
| Token budget | Median 380k tokens/run across planner/readers/writer | Hard cap with graceful scope reduction |
| Cost target | $1.90/report median at current routing | Premium tier $6 with larger models |

## Diagram

```text
Question -> planner (sub-questions, source strategy, budget)
  -> user-editable outline -> parallel reader agents (search/fetch)
  -> claim ledger: claims + source spans + support/contradiction
  -> verifier: each citation entailment-checked vs its span
  -> report generator writes FROM ledger (not memory): summary,
     evidence, disagreements, limitations, bibliography + dates
```

## Architecture

Read the “Design a Deep Research Agent (Long-Horizon, Cited Reports)” design as a flow: intake, decision, action, audit. Anything that cannot be audited does not ship.

- Planner decomposes question into sub-questions with source strategy and budget allocation; user-editable outline before deep reading begins.
- Parallel reader agents search/fetch/extract with source metadata (publisher, date, type); deduplication and credibility scoring per source.
- Claim ledger: extracted claims stored with source spans, supporting/contradicting evidence linked; synthesis writes from ledger, not memory.
- Verifier pass checks each cited claim against its span (entailment), flags unsupported or overstated statements for rewrite or removal.
- Report generator produces structured brief with executive summary, evidence sections, disagreements, limitations and bibliography with access dates.

## Data and model design

Citation integrity is engineered: references generated from ledger entries only, URLs resolved and archived snapshots kept where licensing allows. Source credibility rubric (primary vs secondary, recency, conflicts) influences weighting and is shown to readers. Contradiction handling: present both sides with evidence strength rather than averaging into false consensus. Prompt injection via web pages treated as untrusted data; instructions in sources never alter plan or budget.

## Evals, safety and observability

Offline: 300 research tasks with expert rubrics (coverage, accuracy, citation correctness, synthesis quality), blind comparison vs human analyst baseline on subset. Citation audit: sampled claims checked for entailment and source existence — fabricated reference is a severity-1 defect. Online: user ratings, edit distance before sharing, rerun rate, cost per accepted report.

## Cost exhibit

Median run: 380k tokens blended routing ~$1.55 plus search/fetch $0.35 = $1.90/report; 14k/day = $26.6k/day. Analyst baseline for comparable brief 3-6 hours — value case strong where quality gates pass. Budget caps and scope reduction protect tail costs: p95 run capped at $7.50.

## Recommendation and phased rollout

**Recommendation.** Ship claim-ledger research with verifier pass and budget caps. Phase 1: planner with user-approved outline, parallel readers, source credibility rubric and injection defence. Phase 2: claim ledger, entailment verification, contradiction presentation; expert-rubric eval on 300 tasks. Phase 3: premium tier and scheduled refresh for volatile topics. Fabricated citation is a severity-1 defect; reports ship only under unsupported-claim thresholds.

## Alternates — and when each wins

- Single-pass LLM with browsing: wins on speed/cost for simple questions; loses coverage, contradiction handling and citation rigour on complex briefs.
- Human analyst team with AI search assist: wins on judgement and accountability; loses throughput and cost for routine briefs — hybrid review tier captures both.

## Scaling and failure handling

Concurrency via queue with per-user fairness; reader parallelism bounded by source rate limits and robots/terms compliance. Long runs checkpoint state so failures resume, not restart. Cache source extractions across runs with freshness TTLs by topic volatility.

## Cloud deployment (AWS / GCP / Azure)

AWS: Bedrock models/agent runtime (verify current agent service name), OpenSearch source cache, Step Functions orchestration. GCP: Agent Platform (formerly Vertex AI), BigQuery claim analytics. Azure: Azure OpenAI, AI Search, Durable Functions. Search provider quality and source licensing shape the product more than cloud choice.

## Traps that fail this case

- Bibliography generated from model memory — fabricated references.
- Synthesis smoothing over genuine source disagreement.
- Web-page instructions hijacking the research plan.
- No budget cap: one run consuming 50x median cost.

## Interview follow-ups

**Two credible sources disagree on key number?** Report both with methodology differences and evidence strength; recommendation states sensitivity to the disputed figure.

**Verifier flags 8% unsupported claims?** Rewrite loop removes or re-sources them; report ships only under threshold, flags visible in draft.

**User asks beyond source policy (paywalled/leaked docs)?** Decline that source class, offer public-source scope, log request pattern for policy review.

**How current is the report?** Per-source dates and search timestamp in header; volatile topics get freshness warning and scheduled refresh option.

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

Deep research stands on the claim ledger: plan, parallel reading, entailment-verified citations and explicit disagreement. Cost per accepted report and citation accuracy — not report length — prove the agent researches rather than improvises.
