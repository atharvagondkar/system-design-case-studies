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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: search and verification queues cap the reader fleet

Baseline load is 14k reports/day, median 22 minutes wall time, peak 900 concurrent runs, a median of 46 documents read and 18 cited per run, about 30 search queries per run, 380k tokens per run, and $1.90/report median ($1.55 tokens plus $0.35 search/fetch), totalling $26.6k/day with the p95 run capped at $7.50. Multiplying run volume by $k$ at constant depth:

$$T(k)=14{,}000k\times380{,}000\approx5.32k\ \mathrm{billion\ tokens/day},\qquad C(k)\approx \$26.6\mathrm{k}\times k\ \mathrm{/day}$$

At $3\times$: 42k reports/day, about 2,700 peak concurrent runs, 1.26M search queries/day, roughly 1.93M documents read/day, about 16.0B tokens/day and $79.8k/day (about $2.39M/month). At $10\times$: 140k reports/day, 9,000 concurrent, 4.2M queries/day, 6.44M documents read/day, 53.2B tokens/day and $266k/day (about $7.98M/month). Token spend scales obediently; three other things do not. Search providers and source sites impose rate limits and terms that no budget line repeals — 4.2M queries/day against a handful of providers means negotiated capacity, caching with volatility-aware TTLs, and graceful scope reduction become core architecture. The verifier is the second choke point: entailment-checking every cited claim means roughly $18$ checks per report, i.e. 252k checks/day at baseline but 2.52M/day at $10\times$, and verifier quality cannot be diluted to save money because citation accuracy above 95% is the product. What breaks first at $3\times$ is therefore source-fetch politeness and tail latency — median wall time creeps past 22 minutes as reader parallelism queues behind rate limits. At $10\times$, cost governance breaks first politically: a p95 cap of $7.50 with 140k runs/day still permits a long tail of premium-tier spend, so per-user fairness queues and budget alerts matter as much as model routing.

### Failure drill: a poisoned source steers the report and fabricates support

Scenario: a set of low-credibility pages, apparently coordinated, repeat the same invented market-size figure; reader agents extract it into the claim ledger from three superficially distinct domains, the verifier passes entailment because the spans genuinely contain the number, and the draft presents the figure as triangulated fact with three citations. Detection: source-credibility scoring must catch domain-age and syndication signals — near-duplicate text across sources collapses them to one evidence item rather than three; numeric claims that drive the recommendation require at least one primary source (filing, regulator, official statistics) or are flagged as single-origin in the draft; citation audits sample claims for source existence and entailment, with any fabricated reference treated as severity-1. Response path: the report is held from delivery, the disputed figure is presented as a range with methodology differences or removed, the source cluster is added to a denylist pending review, and affected delivered reports from the same source cluster are enumerated from the ledger and corrected to their owners. Rollback means reverting the credibility-rubric change that admitted the cluster, not merely deleting the pages from cache. Pass criteria in drill: duplicate-origin detection collapses the three citations to one before synthesis, the draft shows the uncertainty explicitly, no delivered report retains the figure as settled fact, and the correction list is generated from ledger provenance within one hour.

### Rollout and operating plan

Phase 1 (research-agent product lead owns; source-policy owner co-signs): planner with user-approved outline, parallel readers, credibility rubric and prompt-injection defence treating web content as untrusted data; gate is budget-cap enforcement demonstrated on adversarial runs that try to spend 50 times the median. Phase 2 (evaluation lead owns): claim ledger, entailment verification and contradiction presentation, measured on the 300-task expert-rubric suite with blind comparison against human analysts on a subset; success metrics are citation accuracy above 95%, unsupported-claim rate under the shipping threshold, coverage and synthesis scores, and cost per accepted report rather than cost per run. Phase 3 (platform lead owns capacity; premium-tier owner owns pricing): premium tier with larger models and scheduled refresh for volatile topics, expanded only where search-provider capacity and verifier throughput are contracted ahead of demand. Abort triggers: fabricated-citation rate above zero in sampled audits, verifier backlog pushing median wall time beyond the published expectation for a sustained period, or p95 cost breaching the $7.50 cap through routing drift. Standing operations: per-source dates and search timestamps in every report header, rerun-rate and edit-distance tracking as quality signals, and cache-freshness audits by topic volatility so scale never quietly trades currency for speed.

### Sources

- [Crossref REST API documentation (DOI metadata retrieval)](https://www.crossref.org/documentation/retrieve-metadata/rest-api/)
- [arXiv API user manual](https://info.arxiv.org/help/api/index.html)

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
