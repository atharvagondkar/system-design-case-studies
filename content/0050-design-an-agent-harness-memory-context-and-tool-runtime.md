---
title: Design an Agent Harness: Memory, Context and Tool Runtime
group: AI System Design
order: 50
---
# Design an Agent Harness: Memory, Context and Tool Runtime

> Hypothetical teaching numbers for case 50; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design the harness around an LLM that turns it into a reliable agent: context assembly, short/long-term memory, tool execution sandbox, planning loop, error recovery, evaluation hooks. Objective: tasks complete within token/time budgets, behaviour reproducible from traces, memory improves results without leaking across users. Constraints: context window finite and expensive; tools fail and return junk; long tasks run for hours; the same harness serves interactive chat and background jobs.

## Clarifying questions, with assumed answers

- Workloads? Assume coding/research/ops agents, 200k tasks/day, median 15 steps, p95 80 steps.
- Memory scope? Per-user long-term memory, per-task working memory, shared team knowledge with ACLs.
- Tool risk? Read tools, write tools, code execution in sandbox.
- Models? Harness model-agnostic; flagship and fast tiers routed per step.

## Capacity maths

```text
Steps: 200k tasks x 15 = 3M LLM calls/day; avg context 12k in / 800 out
  tokens/day = 3M x 12.8k = 38B; input context is 94% of tokens
Context growth: naive history append at 800 tok/step -> step 80 context
  ~64k+ tokens; cost per step grows linearly, task cost quadratically
  -> compaction/summarisation budget: keep working context <=16k tokens
Memory store: 1M users x 200 memories x 1 KB = 200 GB + embeddings
Sandbox: 20% steps run code, 10 s avg -> 3M x .2 x 10s / 86,400 = ~70
  concurrent sandboxes avg, 500 peak
Trace storage: 3M steps x 30 KB = 90 GB/day
```

Input-context discipline is the economics: retrieval and compaction quality decide cost per completed task more than model price.

## API and schema

```text
POST /v1/tasks {goal, user_id, tools[], budget_tokens, deadline, memory_scope}
GET  /v1/tasks/{id} -> status, plan, steps[], cost, artefacts
POST /v1/tasks/{id}/steer {instruction}   -- human guidance mid-task
GET  /v1/memory?user_id=&query=  POST /v1/memory {user_id, fact, source, ttl}
DELETE /v1/memory/{id}                     -- user-visible, deletable memory
```

```sql
tasks(task_id, user_id, goal, status, budget_tokens, spent_tokens, deadline)
steps(task_id, seq, type, model, context_hash, tool, input_ref, output_ref, tokens, latency_ms)
memories(memory_id, user_id, scope, text, embedding_ref, source_task, created_at, ttl, confidence)
checkpoints(task_id, seq, state_ref, created_at)
```

Context hash per step plus stored assembled context makes any step replayable against a different model for evals.

## Diagram

```text
Harness loop: plan -> act (model + tools) -> observe -> reflect
  budgets enforced outside model (tokens, steps, clock, tool calls)
Context assembly (budgeted): goal/plan + retrieved memories
  + recent steps verbatim + compaction summary + relevant schemas
Tools run sandboxed; results truncated with artefact references
```

## Architecture

Loop: plan (decompose goal into steps, revisable), act (model call with assembled context, tool calls), observe (validate tool output, update state), reflect on failure (retry with changed approach, escalate, or ask human). Harness enforces budgets — tokens, steps, wall clock, tool calls — outside the model, so a confused agent cannot spend unboundedly. Structured tool calling with schema validation and repair; tool results truncated/summarised with references to full output in artefact store.

Context assembly is a budgeted packing problem: system instructions, task goal and plan, relevant memories (retrieved by embedding plus recency/importance), recent steps verbatim, older steps as compaction summary, tool schemas for currently relevant tools only. Compaction triggers at token threshold and is itself evaluated: summaries must preserve decisions, identifiers, and open questions, tested by replay tasks. Memory write path is selective: extract candidate facts, deduplicate against existing memories, store with source and confidence; memory read path shows provenance in trace. Users can view/delete memories; team memory respects ACLs; no cross-user leakage by construction (memory queries always scoped).

Tool runtime: registry with side-effect classes, sandbox for code (no network by default, CPU/memory/time caps, filesystem snapshot per task), idempotency keys for writes, approval gates for irreversible actions. Error taxonomy: transient (retry), tool misuse (feedback to model), permission (ask human), fatal (stop with report). Observability: full trace, cost per task, step-level eval hooks, replay with model swap for regression testing.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Explicit harness with budgets/memory/compaction (recommended) | Long tasks, cost control, audit | One-shot Q&A: overhead |
| Thin loop: model + tools, history append | Prototypes, short tasks | Quadratic cost, no recovery, no memory governance |
| Workflow graph only, no free planning | Predictable processes | Open-ended tasks needing adaptation |

## Scaling and failure handling

Stateless step workers, task state checkpointed per step; worker loss retries step with idempotency. Model outage: route steps to alternate tier/provider per policy. Sandbox escape attempts contained by isolation and egress deny; resource abuse capped per task/user. Memory poisoning (false facts stored) mitigated by confidence, source tracking, and user deletion; retrieval down-weights low-confidence memories.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Workers | EKS/ECS | GKE/Cloud Run | AKS/Container Apps |
| Sandbox | Firecracker on EC2 | gVisor on GKE | Hyper-V containers on AKS |
| Memory/vector | OpenSearch/pgvector on RDS | Agent Platform Vector Search/AlloyDB | Azure AI Search/Postgres |
| Traces/artefacts | S3 + Athena | GCS + BigQuery | Blob + Fabric |

Harness code and trace format stay portable; sandbox technology is the cloud-specific layer.

## Traps

- Appending full history forever; quadratic token cost and eventual context overflow.
- Memory writes for everything, retrieval of noise, no provenance or deletion.
- Budgets enforced by prompting the model to be careful.
- Tool errors returned raw and huge, poisoning context.
- No replayability: cannot regression-test harness or model changes.

## Follow-ups, with answers

**Task quality drops after compaction change.** Replay golden tasks with old/new compaction, compare completion and cost; compaction is versioned config with eval gate like a model.

**User says agent remembered something wrong.** Show memory provenance, delete/correct it, check extraction confidence threshold; corrected memory supersedes with audit trail.

**Agent loops calling same failing tool.** Progress detector: repeated identical call or no state change triggers strategy change, then human escalation; step budget is the backstop.

**Cost per task doubled after model upgrade.** Trace diff: context size, steps, retries, routing. Usually context packing or extra steps, not token price; fix assembly before renegotiating model choice.

## Rubric

Context economics and compaction 25; memory design/governance 20; tool runtime safety 20; loop budgets/recovery 20; trace/replay eval 15.

## 60-90 second closing

"The harness owns everything the model should not: budgeted context packing with compaction so task cost does not grow quadratically, selective memory with provenance and user deletion, sandboxed tools with side-effect classes and approvals, and hard token/step/time budgets enforced outside the model. Every step checkpoints state and stores its assembled context hash, so tasks resume after failures and replay against new models for regression evals. At a hypothetical 3M steps a day, input context is 94% of tokens — assembly quality is the cost and quality lever."
