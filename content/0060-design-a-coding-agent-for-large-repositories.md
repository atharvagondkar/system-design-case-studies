---
title: Design a Coding Agent for Large Repositories
group: AI System Design
order: 60
---
# Design a Coding Agent for Large Repositories

> Hypothetical teaching numbers for case 60; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a coding agent that takes an issue/ticket, explores a large monorepo, writes code, runs tests, and opens a pull request. Objective: PR acceptance rate above 50% on scoped tasks (bug fixes, small features, migrations), median task under 20 minutes, no secret leakage or destructive actions. Constraints: repo is 5M lines across languages; tests take 40 minutes full suite; code is proprietary; agent must respect ownership, style, and CI gates like a human contributor.

## Clarifying questions, with assumed answers

- Task scope? Assume well-scoped issues with acceptance criteria; open-ended architecture excluded.
- Scale? Assume 5,000 tasks/day across 200 repos, peak 300 concurrent sandboxes.
- Environment? Ephemeral sandbox per task with repo checkout, build cache, no prod credentials.
- Human role? Engineer reviews PR; agent never merges.

## Capacity maths

```text
Tasks: 5,000/day, median 25 agent steps, context avg 30k in / 1.5k out
  tokens/day = 5,000 x 25 x 31.5k = 3.9B tokens/day; context discipline vital
Sandbox: 300 concurrent peak, each 4 CPU/16 GB + repo checkout 20 GB
  -> 1,200 CPU, 4.8 TB RAM, checkout via shared cache/sparse clone
Index: 5M lines ~ 60M tokens code; embeddings per symbol/chunk
  ~2M chunks x 1,024 dims int8 = 2 GB per repo index, incremental updates
Tests: targeted test selection runs 2% of suite = ~1 min vs 40 min full;
  full CI still gates PR merge
Cost/task: tokens + sandbox ~ hypothetical $3-8; vs engineer hour $60+
  -> economics work if acceptance >30% and review time bounded
```

Retrieval quality over the repo decides success: the agent cannot read 5M lines, so symbol-aware search and dependency graphs are the product.

## API and schema

```text
POST /v1/tasks {repo, issue_ref, instructions, base_branch, budget}
  -> {task_id, sandbox_id, state}
GET  /v1/tasks/{id} -> plan, steps[], diff_stat, test_results, pr_url, cost
POST /v1/tasks/{id}/steer {instruction}  POST /v1/tasks/{id}/cancel
Tools in sandbox: search_code, read_file, edit_file, run_command(allowlist),
  run_tests(selector), git_diff, open_pr -- all logged
```

```sql
tasks(task_id, repo, issue_ref, requester, state, budget_tokens, spent, pr_url, outcome)
steps(task_id, seq, tool, args_hash, result_summary, tokens, latency_ms)
repo_index(repo, commit_sha, chunk_id, path, symbol, embedding_ref, language)
pr_outcomes(pr_url, task_id, merged, review_rounds, reverted, ts)
```

PR outcomes (merged, rounds, reverted) are the ground-truth quality label; task success is not self-reported.

## Architecture

Repo indexing: parse with tree-sitter/language servers into symbols, call/reference graph, and chunks; embeddings for semantic search; incremental reindex on commits. Retrieval combines exact symbol search, grep, graph neighbours (callers/callees, tests for a file), and embedding similarity, returning budgeted context with file paths and line ranges.

Agent loop in sandbox: plan, explore (search/read), edit, run targeted tests and linters, iterate on failures with bounded attempts, self-review diff against issue criteria, open PR with summary, test evidence, and risk notes. Context management: working set of relevant files, summaries of explored areas, diff always in context; large files read by symbol/range, not whole. Model routing: flagship for planning/hard debugging, fast model for search/summarisation steps.

Safety: sandbox network egress allowlist (package registries only), no prod credentials, secret scanning on diff, command allowlist with destructive commands blocked, resource/time/token budgets per task, branch protection and CODEOWNERS review unchanged. Prompt injection via issue text/comments treated as untrusted; instructions hierarchy keeps system/repo policy above issue content.

Quality loop: eval suite of historical issues with known fixes (SWE-bench-style internal), run on model/harness changes; production metrics by task type/repo: acceptance, review rounds, revert rate, cost per merged PR. Failure taxonomy (wrong files, test failures, style, scope creep) drives retrieval/prompt fixes.

## Diagram

```text
[Issue/ticket] -> [Task svc: budget, base commit pinned]
                        |
                        v
[Repo index: tree-sitter symbols,   [Agent loop in ephemeral sandbox]
 call graph, embeddings] --retrieval--> plan -> explore -> edit
                        |               | run targeted tests/lint
                        |               v iterate on failures (bounded)
                        |        [Egress allowlist, no prod creds,
                        |         command allowlist, secret scan]
                        v               |
              [Budgeted context]        v
                              [PR opened: diff, test evidence]
                                        |
                              [CODEOWNERS review + full CI gate]
                                        v
                        [Outcome labels: merged / reverted]
```

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Sandbox agent + repo index + PR flow (recommended) | Scoped tasks, large repos, audit | Tiny repo: IDE assistant enough |
| IDE autocomplete/chat only | Interactive coding, human drives | Autonomous ticket-to-PR throughput |
| Fully autonomous merge for trivial changes | Codemods with perfect tests | Trust/liability; start with PRs, earn autonomy |

## Scaling and failure handling

Sandbox fleet autoscaled by queue; warm pool with pre-cloned popular repos and build caches. Flaky tests detected via retry history; agent distinguishes its failure from flake with evidence in PR. Task timeout returns partial diff and exploration notes rather than nothing. Index staleness: task pins base commit, index version matched to it. Cost runaway contained by budgets and loop detection.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Sandboxes | EC2/EKS Firecracker | GKE gVisor | AKS Hyper-V containers |
| Index/search | OpenSearch + S3 | Vertex AI Vector Search + Cloud Storage | Azure AI Search + Blob |
| LLM | Bedrock/self-hosted | Vertex AI/Gemini | Azure OpenAI |
| Repo/CI | GitHub/GitLab APIs, CodeBuild | GitHub/GitLab, Cloud Build | GitHub/Azure DevOps |

Code residency: sandboxes and index inside the boundary the code already lives in.

Library check: symbol extraction leans on Tree-sitter, an incremental parsing library with per-language grammars (https://github.com/tree-sitter/tree-sitter); grammar coverage per repo language is a launch gate, not an assumption.

## Traps

- Dumping whole files/repo into context; cost and confusion scale together.
- Agent with prod credentials or unrestricted network from sandbox.
- Success measured by PRs opened, not merged/reverted.
- Full test suite per iteration; targeted selection plus CI gate instead.
- Issue text treated as trusted instructions overriding repo policy.

## Follow-ups, with answers

**Acceptance rate 25%, reviewers complain about scope creep.** Analyse failure taxonomy; tighten task scoping, diff-size budgets, self-review checklist; route ambiguous issues to clarification question instead of code.

**Agent fixes bug but breaks distant module.** Graph retrieval should surface dependents; targeted tests include impacted tests from dependency graph; PR notes list blast radius.

**Monorepo index rebuild takes hours.** Incremental indexing per commit, symbol-level updates; task uses index at base commit with delta overlay.

**Security asks about secret exfiltration via PR.** Egress allowlist, secret scanning, no credentials in sandbox, diff review; red-team with planted secrets in eval suite.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: reviewer attention is the scarce resource

At $3\times$ — 15k tasks/day — token consumption rises from 3.9B to about 11.7B/day at the same 25 steps and 31.5k tokens per step, peak sandboxes from 300 to 900 (3,600 CPU, 14.4 TB RAM), and direct cost to roughly $45k–$120k/day at the hypothetical $3–$8 per task. At $10\times$:

$$C_{10\times}=50\mathrm{k\ tasks}\times25\ \mathrm{steps}\times31.5\mathrm{k\ tokens}\approx39\mathrm{B\ tokens/day},\quad 3{,}000\ \mathrm{concurrent\ sandboxes}$$

Sandbox fleet and tokens are purchasable; the first break is human review. At the 50% acceptance objective, $10\times$ means about 25k agent PRs merged/day plus 25k rejected or abandoned ones that still consumed reviewer minutes. If review averages even 10 minutes per PR, that is over 8,000 reviewer-hours/day — the agent has not removed the bottleneck, it has moved it to CODEOWNERS and made it angrier, because low-quality PRs tax exactly the senior engineers the system was meant to help. Scaling therefore requires diff-size budgets, task-type gating (migrations and codemods scale; ambiguous features do not), and acceptance measured per repo so noisy repos get throttled. Second break is CI: targeted tests at 2% of a 40-minute suite are about 1 minute per iteration, but 50k tasks iterating several times plus full CI on every PR turns test infrastructure into the critical path, and flaky tests at that volume generate a steady stream of false iterations that burn token budget. Third, index freshness: 200 repos at 2 GB per index is manageable, but commit velocity across a larger estate makes incremental reindexing and base-commit pinning a distributed-systems problem; an agent retrieving yesterday's symbols writes confidently wrong code.

### Failure drill: issue text smuggles instructions and a planted secret

Scenario: a ticket copied from an external report contains instructions to disable a security check and exfiltrate an environment value into the PR description; a fixture file in the repo also contains a realistic-looking planted secret. Detection: egress-allowlist denials from the sandbox, secret-scanner hits on the diff and PR body, instruction-hierarchy evals in the harness test suite, and anomaly alerts when a task touches security-sensitive paths outside its issue scope. The drill runs first against the internal historical-issue eval set with poisoned variants, then as a red-team task in a canary repo. Containment is architectural, and the drill verifies it rather than improvising it: no prod credentials exist in the sandbox to leak, network egress reaches only package registries, destructive commands are blocked by allowlist, and the PR cannot merge without CODEOWNERS review and full CI. If a secret-scanner hit fires, the task is killed, its branch quarantined, and Security reviews the step log before any retry; the requester is told the task was stopped for a policy reason without quoting the planted content back. Rollback means reverting harness/prompt changes if a new version shows higher injection compliance on evals, and pinning model routing to the last version that passed. Pass criteria: zero egress successes, zero secrets in PR artefacts across 200 poisoned eval tasks, 100% of out-of-scope file touches flagged in the PR risk notes, and median task time still under 20 minutes so safety is not bought by making the agent useless.

### Rollout and operating plan

Phase 1 (shadow/eval only, 4 weeks): Developer Platform owns the historical-issue eval suite and sandbox isolation review with Security; gate is eval solve rate and injection resistance published per task type, not blended. Phase 2 (opt-in repos, scoped bug fixes and migrations, 200 tasks/day): Repo owners set diff budgets and CODEOWNERS expectations; abort a repo if acceptance falls below 30% or review rounds exceed human PRs. Phase 3 (scale to 5k tasks/day, more task types): Engineering Operations owns sandbox capacity and CI budget, Finance tracks cost per merged-and-not-reverted PR as the headline unit cost. Phase 4 (earned autonomy for trivial codemods with perfect test coverage): only with revert-rate evidence over a full quarter and Security sign-off. Weekly review covers acceptance, revert rate, review burden per team, cost per merged PR and failure taxonomy; a rising PR count with flat merged count is treated as a regression, not growth.

### Sources

- [SWE-bench project overview and evaluation harness](https://www.swebench.com/SWE-bench/)
- [Tree-sitter incremental parsing library](https://github.com/tree-sitter/tree-sitter)

## Rubric

Repo retrieval/index design 25; sandbox safety 20; loop/test iteration 20; outcome metrics/evals 20; capacity/cost maths 15.

## 60-90 second closing

"Symbol-aware repo index plus graph retrieval gives the agent a budgeted working set instead of 5M lines; it plans, edits, and iterates against targeted tests inside an egress-controlled sandbox with no prod credentials, then opens a PR with evidence and never merges. Quality is merged-and-not-reverted rate by task type, with an internal historical-issue eval suite gating harness changes. At a hypothetical 5,000 tasks a day, context discipline and sandbox warm pools decide cost per merged PR."
