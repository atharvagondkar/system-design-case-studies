---
title: Design a Multi-Agent Workflow Orchestration Platform
group: AI System Design
order: 47
---
# Design a Multi-Agent Workflow Orchestration Platform

> Hypothetical teaching numbers for case 47; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a platform where teams define multi-agent workflows (researcher, analyst, writer, reviewer agents with tools) that run reliably for minutes to hours, with human approval steps, budgets, and full traceability. Objective: workflow completion rate above 95% excluding user cancellations, cost per run predictable within 20% of estimate, any run resumable after infrastructure failure. Constraints: agents loop and burn tokens; tools have side effects (send email, update CRM) that must not duplicate; humans approve asynchronously; debugging a failed run must not require reading raw prompts for an hour.

## Clarifying questions, with assumed answers

- Scale? Assume 500k runs/day, avg 12 agent steps, avg run 3 minutes, peak 400 concurrent steps/s.
- Definition style? Assume declarative graph (nodes, edges, conditions) plus code-defined agents registered as node types.
- Side effects? Assume tool calls classified read/write; writes need idempotency keys and optional approval.
- Tenancy? Internal teams first, per-team budgets and tool allowlists.

## Capacity maths

```text
Steps: 500k runs x 12 = 6M steps/day (~70/s avg, 400/s peak)
Tokens: per step 6k in / 1k out -> 42B tokens/day; cost dominated by input
  context re-sent each step -> context management is a cost feature
State: checkpoint per step ~50 KB -> 300 GB/day writes; retain 30 days hot
  summaries, full traces to object storage
Human approvals: 5% of runs x 1 approval, median wait 2 h -> runs must
  park durably, holding no compute while waiting
Retry budget: step failure 2%, retries x2 -> +4% step volume, plan capacity
```

Parking runs durably during human approval and checkpointing every step are what separate an orchestration platform from a script with a for-loop.

## API and schema

```text
POST /v1/workflows {name, graph_definition, version}      -- validated, versioned
POST /v1/runs {workflow_id, input, budget_tokens, idempotency_key}
GET  /v1/runs/{id} -> status, current_node, cost_so_far, pending_approvals
POST /v1/runs/{id}/approve {node_id, decision, edited_payload?}
POST /v1/runs/{id}/cancel
```

```sql
workflows(workflow_id, version, graph JSONB, owner, state)
runs(run_id, workflow_id, version, status, input_ref, budget, cost, started_at)
steps(run_id, node_id, attempt, state, input_ref, output_ref, tokens, started_at, ended_at)
tool_calls(step_id, tool, idempotency_key, request_hash, result_ref, side_effect_class)
approvals(run_id, node_id, assignee, state, decided_by, decided_at, payload_diff)
```

Graph definition is immutable per version; in-flight runs finish on the version they started.

## Diagram

```text
Run = persisted state machine (durable execution engine)
Workers lease ready nodes -> agent step (LLM + tools) -> checkpoint
  -> advance graph; crash retries step with same idempotency keys
Timers/approvals park in store (no compute held while waiting)
Guards: max steps/tokens/wall-clock, loop detection -> pause/fail
```

## Architecture

Durable execution engine (Temporal-class or built on a workflow log): each run is a state machine persisted step by step; workers lease ready nodes, execute agent step (LLM call plus tool calls), checkpoint output, and advance the graph. Worker crash loses at most the in-flight step, which retries with the same idempotency keys so write tools deduplicate. Timers, approval waits, and scheduled nodes park in the store, not in memory.

Agent node runtime: context assembly per node (only the state slices the node declares it needs, not the whole run history), model routing by node criticality, tool allowlist per node, structured output schema validation with repair retry. Loop guards: max steps per node, max tokens per run, wall-clock deadline, and progress detection (same tool call repeated) — hitting a guard pauses for human or fails with a clear reason, never silently burns budget.

Human-in-the-loop nodes create approval tasks with rendered payload, diff view for edits, SLA timers, and escalation; approval can edit the payload, and the edit is recorded as the step output with provenance. Observability: trace per run (graph view with per-node latency, tokens, cost, tool calls), searchable by team/workflow/status; eval hooks run workflow versions against golden inputs before promotion. Budget enforcement in the engine: estimated cost before run, hard stop at budget, alerts at 80%.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Durable graph engine (recommended) | Long runs, approvals, side effects, audit | Simple linear chains: overhead |
| Agent framework in app code (LangGraph-class) | Single team, fast iteration | Durability/tenancy rebuilt per team |
| Event-driven choreography, no central graph | Loosely coupled microservices | End-to-end visibility and budget control |

## Scaling and failure handling

Workers scale horizontally by queue; per-team concurrency quotas prevent one workflow starving others. LLM provider outage: steps retry with backoff and model failover per node policy; runs park rather than fail. Poison workflow (infinite loop) contained by guards and per-workflow circuit breaker. State store is the critical dependency: replicated, backed up, with run-state reconstruction from step log tested.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Engine/workers | EKS + Temporal on RDS | GKE + Temporal on Cloud SQL | AKS + Temporal/Durable Functions |
| Queues/timers | SQS + EventBridge | Pub/Sub + Cloud Scheduler | Service Bus |
| State/traces | RDS Postgres + S3 | Cloud SQL + GCS | Azure Postgres + Blob |
| LLM/tools | Bedrock + Lambda tools | Agent Platform (formerly Vertex AI) + Cloud Run tools | Azure OpenAI + Functions |

Keep graph definitions and traces exportable; engine choice is replaceable, workflow history is not.

## Traps

- In-memory run state: first deploy or crash kills every long run.
- Write tools without idempotency keys; retries send the email twice.
- Whole-history context per step; token cost grows quadratically with steps.
- No loop/budget guards; one bad workflow spends a team's monthly budget overnight.
- Approval step holding a worker thread for hours.

## Follow-ups, with answers

**A run is stuck looping between two agents.** Progress detector and step cap pause it; trace shows the cycle; fix is graph condition or node prompt, promoted as new version, stuck run cancelled or resumed with edited state.

**Finance asks why run costs vary 5x.** Per-node token accounting shows context size and retry counts; add pre-run estimate, per-node context budgets, and model routing for cheap nodes.

**Tool vendor API is down for an hour.** Steps park with backoff, runs show waiting-on-tool status, SLA timers exclude vendor wait; no duplicate writes on recovery due to idempotency keys.

**Team wants free-form agent swarm, no graph.** Allow dynamic sub-agent spawning inside a node with its own budget and trace, but keep outer graph for approvals, budgets, and audit.

## Rubric

Durable execution and checkpointing 25; idempotent side effects 20; budget/loop guards 20; human approval design 15; observability and eval 20.

## 60-90 second closing

"A durable graph engine: runs checkpoint every step, workers lease nodes, write tools carry idempotency keys, and approval waits park in the store holding no compute. Each agent node gets only the context it declares, a model tier, a tool allowlist, and loop plus budget guards enforced by the engine. At a hypothetical 500k runs a day, input-context discipline is the cost lever, and per-node traces with token accounting are how teams debug and finance trusts the bill."
