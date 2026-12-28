---
title: Design an LLM Evals Platform (Offline, Online, Release Gates)
group: AI System Design
order: 51
---
# Design an LLM Evals Platform (Offline, Online, Release Gates)

> Hypothetical teaching numbers for case 51; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design evals for LLM features across many teams: offline datasets and graders, CI release gates, online shadow/canary evaluation, human review queues. Objective: no model/prompt change ships without measured quality, safety, latency, and cost deltas; regressions caught before users see them; eval results comparable across versions. Constraints: graders include LLM judges that drift and can be gamed; datasets leak into training; human labelling is slow and expensive; teams want fast iteration, gates must not take days.

## Clarifying questions, with assumed answers

- Scope? Assume 40 LLM features, 200 eval runs/day in CI, nightly full suites.
- Dataset sizes? Assume per feature 500-5,000 cases, mix of golden, production-sampled, adversarial.
- Graders? Deterministic checks, reference-based metrics, LLM judge with rubric, human review.
- Gate policy? Block on safety/critical regressions; warn on small quality deltas with owner override logged.

## Capacity maths

```text
CI runs: 200/day x 1,000 cases avg = 200k generations/day for evals
  at 2k in / 500 out tokens = 500M tokens/day eval traffic (batch-priced)
Judge calls: 50% cases judged, judge model 1k in / 200 out
  = 100k judge calls/day; judge cost can exceed generation cost if flagship
Human review: 2% sample of production + all gate disputes
  = ~500 reviews/day; at 3 min each = 25 reviewer-hours/day
Dataset storage trivial; trace storage: 200k cases x 20 KB = 4 GB/day
Statistical power: 1,000 cases, pass rate 85% -> SE ~1.1 pp;
  detecting 1 pp regression needs ~4,000+ paired cases or paired analysis
```

Power maths sets dataset size: a 200-case suite cannot detect the regressions teams argue about, so paired comparisons and larger nightly suites are structural, not gold-plating.

## API and schema

```text
POST /v1/datasets {name, owner, cases_ref, version}     -- immutable versions
POST /v1/eval-runs {feature, candidate_version, dataset_version, graders[]}
GET  /v1/eval-runs/{id} -> scores by grader/slice, diffs vs baseline, gate verdict
POST /v1/gates/check {feature, candidate} -> pass|warn|block with reasons (CI calls this)
POST /v1/review-tasks {trace_ref, rubric} -> human queue
```

```sql
datasets(dataset_id, version, owner, case_count, source_mix, created_at, hash)
eval_runs(run_id, feature, candidate_version, dataset_id, baseline_run_id, state, cost, started_at)
case_results(run_id, case_id, output_ref, scores JSONB, grader_versions, latency_ms, tokens)
gate_decisions(feature, candidate_version, verdict, reasons JSONB, override_by, ts)
review_labels(task_id, reviewer, label, rubric_version, ts)
```

Grader versions are recorded with every score; a judge model upgrade re-baselines rather than silently shifting history.

## Diagram

```text
Datasets: versioned snapshots (golden, prod-sampled, adversarial)
  slice tags + contamination checks; failures mined into candidates
Eval runner -> candidate endpoint (batch, cached) -> outputs/cost
Graders: deterministic + reference metrics + calibrated LLM judge
Release gate: paired comparison vs baseline, power-checked slices
```

## Architecture

Dataset management: versioned, immutable snapshots with provenance (golden authored, production sampled with PII scrubbing, adversarial red-team), slice tags (language, difficulty, safety category), and contamination checks against training corpora. Production sampling pipeline continuously mines failures (thumbs-down, refusals, escalations) into candidate cases, human-verified before entering golden sets.

Execution: eval runner fans cases to candidate endpoint in batch mode with caching (same candidate+case+grader is not re-run), records output, latency, tokens, cost. Graders run as versioned services: deterministic (schema, exact/regex, tool-call correctness), reference metrics where ground truth exists, LLM judge with rubric and calibration set, safety classifiers. Judge calibration: judge scores compared against human labels on a held set; judge drift or bias (verbosity, self-preference) monitored, judge model pinned per baseline.

Gates in CI: candidate versus current production baseline on same dataset version, paired per-case diff, slice-level thresholds (safety slices zero-tolerance, quality slices statistical), latency/cost budgets. Verdict pass/warn/block with diff viewer showing regressed cases. Online: shadow traffic scoring (candidate answers logged, not shown), canary with live quality proxies (feedback rate, escalation, task completion), automatic rollback triggers. Human review queues prioritised by uncertainty and impact; reviewer agreement measured, rubric versioned.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Central platform, shared graders/datasets (recommended) | Many features, comparable gates | One feature: notebook evals suffice |
| Per-team eval scripts | Speed, domain specificity | Incomparable results, judge drift unseen |
| Buy eval vendor | Fast start, standard graders | Data sensitivity, custom tools/traces, cost at 200k cases/day |

## Scaling and failure handling

Batch execution on spare/spot GPU capacity with deadlines: CI gate suite sized for under 30 minutes via case sampling and caching, nightly full suite for depth. Judge outage degrades gate to deterministic graders plus warn, never silent pass. Dataset poisoning/contamination flagged by hash overlap with training sets. Flaky cases (non-deterministic candidate) run with fixed seeds/temperature where possible and variance reported.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Runner | EKS/Step Functions, Batch | GKE/Workflows, Batch | AKS/Container Apps Jobs |
| Generation/judge | Bedrock/SageMaker | Agent Platform (formerly Vertex AI) | Azure OpenAI/Foundry |
| Datasets/results | S3 + RDS/Athena | GCS + BigQuery | Blob + Azure Postgres/Fabric |
| Review UI | ECS + Cognito | Cloud Run + Identity | Container Apps + Entra ID |

Datasets and grader definitions in git/object storage with hashes; platform must survive vendor change with history intact.

## Traps

- LLM judge as sole grader, uncalibrated, upgraded silently; scores drift, gates lie.
- Tiny datasets arguing over noise; power calculation absent.
- Production data in eval sets without PII scrubbing or contamination checks.
- Gate that only checks average score; safety slice regression hides inside improvement.
- No online component: offline win, production loss, discovered by users.

## Follow-ups, with answers

**Candidate improves average 2 pp but safety slice drops.** Block: slice thresholds are independent; diff viewer shows failing safety cases; owner fixes or seeks documented exception from safety owner, not self-override.

**Judge scores rose after judge model upgrade, candidate unchanged.** Re-baseline: rerun baseline with new judge, compare paired; judge version pinned in gate config until re-baselined.

**CI gate takes 3 hours, teams bypass it.** Sample cases for PR gate with power-aware subset, cache unchanged cases, parallelise; nightly full suite catches depth. Bypass requires logged override with expiry.

**Production quality drops despite green gates.** Mine new failures into dataset, check distribution shift (new user segment/language), add online canary proxies; eval set is a living sample, not a monument.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: compute is purchasable, reviewers and power are not

Tripling CI volume gives 600 eval runs/day, 600k candidate generations, about 1.5B eval tokens/day and 300k judge calls/day. At $10\times$ those become 2,000 runs, 2M generations, roughly 5B tokens and 1M judge calls daily, with trace storage rising from 4 GB/day to 40 GB/day. Batch pricing makes the generation bill negotiable; the judge bill is not, if the judge stays a flagship model — at that point judge cost, already capable of exceeding generation cost, dominates and forces a tiered judge strategy: deterministic graders first, small calibrated judge for routine slices, flagship judge only for safety and disputed cases. Human review breaks first and hardest: 500 reviews/day at 3 minutes is 25 reviewer-hours today, 75 hours at $3\times$ and 250 hours/day at $10\times$ for the same 2% sampling policy. That is a hiring plan, not a queue, so sampling must become risk- and uncertainty-weighted rather than proportional. Statistical power does not scale with run count at all. For a 1,000-case suite at 85% pass rate,

$$\text{SE} = \sqrt{\frac{p(1-p)}{n}} = \sqrt{\frac{0.85 \times 0.15}{1{,}000}} \approx 1.1\ \text{percentage points},$$

so more runs of the same size just produce more arguments about noise — and with 40 features gating daily, multiple comparisons guarantee false blocks unless slice thresholds account for it. At $10\times$ feature count, expect several spurious gate failures per day by chance alone; paired per-case analysis and false-discovery control become structural. CI latency is the operational wall: holding the under-30-minute PR gate while runs triple requires caching and case sampling to improve faster than volume grows.

### Failure drill: the judge quietly changes its mind

Each quarter, and on every judge model change, replay a frozen calibration set: candidate outputs with human labels, scored by the old judge, the new judge, and a deliberately verbosity-biased variant. Detection metrics: judge–human agreement (Cohen's kappa or raw agreement by slice), mean score shift on identical outputs, and correlation of score with response length. Thresholds: agreement drop above 3 percentage points, mean shift above 1 percentage point on unchanged outputs, or length correlation rising materially all block promotion of the new judge. The production analogue is monitored continuously — judge version is recorded with every score, and a canary slice of production traffic is dual-scored during any judge transition. Rollback: pin gates back to the previous judge version and re-baseline; degradation mode falls back to deterministic graders plus a warn verdict, never a silent pass, with human review absorbing safety slices. Pass criteria: the drifted judge is caught by calibration before any gate verdict uses it, re-baselining completes within one nightly cycle, and historical scores remain reproducible under their recorded grader versions.

### Rollout and operating plan

Phase 0 (evals platform team): dataset registry, runner and deterministic graders for five pilot features, gates in warn-only mode. Phase 1 (feature owners plus evals team): calibrated LLM judge, paired baseline comparison, blocking gates on safety slices only. Phase 2 (release owner): shadow scoring and canary proxies wired to automatic rollback for the top features by traffic. Phase 3 (human-review operations lead): uncertainty-prioritised review queues, reviewer agreement tracking, failure mining from production into datasets. Named owners: platform on-call for runner and gates, dataset owner per feature, judge calibration owner, review-ops lead. Success gates: PR gate p95 under 30 minutes, gate override rate below 5% with all overrides logged and expiring, judge–human agreement within 3 points of calibration baseline, and at least one production regression per quarter caught by canary rather than users — or an honest review of why not. Abort criteria: a safety regression reaching production through a green gate, contamination found in a golden set, or teams bypassing gates above the override ceiling; any of these freezes new feature onboarding until fixed.

### Sources

- [Liang et al., Holistic Evaluation of Language Models (HELM)](https://arxiv.org/abs/2211.09110)
- [Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)

## Rubric

Gate design and slice thresholds 25; grader calibration 20; dataset provenance/power 20; online shadow/canary 20; cost/latency of evals 15.

## 60-90 second closing

"Versioned datasets with provenance, versioned graders including a calibrated LLM judge, paired candidate-versus-baseline runs, and CI gates with independent slice thresholds so safety regressions cannot hide inside average gains. A 1,000-case suite detects roughly 2-point swings, so PR gates sample smartly and nightly suites run deep; shadow and canary evaluation close the loop online. Every score records dataset, grader, and candidate versions, making results comparable and overrides auditable."
