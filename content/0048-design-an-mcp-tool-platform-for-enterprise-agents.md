---
title: Design an MCP Tool Platform for Enterprise Agents
group: AI System Design
order: 48
---
# Design an MCP Tool Platform for Enterprise Agents

> Hypothetical teaching numbers for case 48; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design an internal platform exposing enterprise systems (CRM, ticketing, data warehouse, code, HR) as MCP tools agents can discover and call safely. Objective: a new tool onboarded in days with auth, rate limits, audit, and evals included; no agent can call a tool its user could not call directly; tool descriptions good enough that models pick correctly. Constraints: underlying systems have heterogeneous auth (OAuth, API keys, Kerberos-era services); some tools write; tool count grows to hundreds, so context budget for tool schemas matters.

## Clarifying questions, with assumed answers

- Scale? Assume 300 tools across 40 systems, 2M tool calls/day, peak 200/s.
- Consumers? Internal agents plus approved third-party agent clients via gateway.
- Identity model? User-delegated OAuth where possible; service accounts with scoped permissions otherwise.
- Write policy? Writes classified by reversibility; irreversible writes need human approval.

## Capacity maths

```text
Calls: 2M/day, peak 200/s; p95 tool latency budget: gateway overhead <30 ms,
  underlying system dominates (200 ms - 5 s)
Tool schema context: 300 tools x ~250 tokens schema = 75k tokens if all loaded
  -> tool search/selection required; load top 10-20 relevant tools per task
Audit log: 2M calls/day x 2 KB = 4 GB/day; retain 1 year = 1.5 TB
Rate limits: per agent, per user, per tool; warehouse tool capped by
  concurrent queries (20) not requests/s
Cache: read tools with TTL by data class; 30% hit rate target on lookup tools
```

The schema-context maths forces tool retrieval: agents cannot carry 300 tool definitions, so discovery is a search problem with its own quality metrics.

## API and schema

```text
MCP server per domain (crm, tickets, warehouse...) behind one gateway:
  tools/list   -> filtered by caller permissions, paginated, versioned
  tools/call   {name, arguments, idempotency_key} -> structured result + provenance
Platform APIs:
POST /v1/tools {name, description, input_schema, owner, side_effect_class,
                auth_mode, rate_limits, eval_cases_ref}
GET  /v1/tools/search?q=&agent_id= -> ranked tools caller may use
GET  /v1/audit?tool=&user=&window=
```

```sql
tools(tool_id, name, version, owner_team, description, schema JSONB, side_effect_class, state)
tool_permissions(tool_id, principal_type, principal_id, scopes[])
tool_calls(call_id, tool_id, version, agent_id, user_id, args_hash, status, latency_ms, ts)
tool_evals(tool_id, case_id, prompt, expected_tool, expected_args, last_result)
```

Arguments are hashed in the audit log by default; full payloads stored only for tools whose data class permits, with retention limits.

## Diagram

```text
Agent -> MCP gateway (streamable HTTP): auth agent + delegated user
  -> authorise per tool/scope -> rate limit/quota -> audit record
  -> domain MCP servers (crm, tickets, warehouse) -> enterprise APIs
Tool registry: schemas, descriptions, versions, selection evals
Tool search -> top 10-20 relevant tools loaded per task (not 300)
```

Spec check (2026-12-26): MCP revision 2026-07-28 is the current stateless revision; verify current docs at https://modelcontextprotocol.io/specification/2026-07-28/changelog before pinning transport/session behaviour.

## Architecture

Gateway terminates MCP (streamable HTTP), authenticates agent plus delegated user token, authorises per tool and scope, applies rate limits and quotas, routes to domain MCP servers, and writes audit records. Domain servers are thin adapters owned by system teams, built from a platform SDK that provides auth propagation, error mapping to model-friendly messages, pagination, and result truncation (large results summarised with a reference to full data, so one warehouse query cannot flood context).

Tool registry is the product: description quality standards (when to use, when not to, example calls), schema validation, versioning with deprecation windows, and eval cases proving a reference model selects the tool correctly and fills arguments. Promotion pipeline: sandbox with synthetic data, shadow mode, then production with owner on-call. Tool search indexes descriptions/embeddings; agents retrieve candidate tools per task, and selection accuracy is measured from production traces (wrong-tool rate, argument error rate).

Safety: side-effect classes (read, reversible write, irreversible write) drive policy — approval required, dry-run mode, idempotency keys mandatory for writes. Prompt-injection defence: tool results are labelled untrusted data; tools returning external content are flagged, and agents are instructed and tested not to follow instructions inside results. Secrets never reach agents: gateway injects credentials server-side.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Central gateway + domain MCP servers (recommended) | Many systems, uniform auth/audit | Small tool count, one team |
| Each team ships own MCP server, agents connect directly | Speed, autonomy | Auth/audit inconsistency, discovery chaos |
| One mega-server wrapping everything | Single deployable | Ownership bottleneck, blast radius |

## Scaling and failure handling

Gateway stateless, scales horizontally; domain servers scale per system limits. A failing underlying system circuit-breaks its tools with model-readable errors ("CRM unavailable, retry later") instead of timeouts that agents retry blindly. Tool version rollback via registry pointer. Rate-limit fairness: per-agent quotas so one runaway agent cannot exhaust the warehouse tool for everyone.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Gateway/servers | ECS/EKS + ALB | GKE/Cloud Run | AKS/Container Apps |
| Identity | IAM Identity Center, Cognito/IdP OAuth | Identity Platform/IdP OAuth | Entra ID OAuth |
| Registry/audit | RDS + S3 audit archive | Cloud SQL + GCS | Azure Postgres + Blob |
| Secrets | Secrets Manager/KMS | Secret Manager/KMS | Key Vault |

MCP transport and tool schemas stay standard; cloud-specific parts are identity and hosting only.

## Traps

- Loading all 300 tool schemas into every prompt; context and selection accuracy both collapse.
- Service-account superuser tools: agent inherits more power than the asking user.
- Tool descriptions written for humans ("CRM API v2") instead of model selection.
- Write tools without idempotency or approval classes.
- Returning raw 10 MB query results into context.

## Follow-ups, with answers

**Model keeps picking the wrong of two similar tools.** Merge or rename with discriminating descriptions, add eval cases for the confusion pair, check tool-search ranking; measure wrong-tool rate before/after.

**A tool's underlying API changes breaking schema.** Versioned tools with deprecation window; contract tests in promotion pipeline; agents pinned to major version.

**Security asks who accessed customer records via agents.** Audit log by user, agent, tool, args hash; delegated identity means the human is accountable, not a shared service account.

**Third-party agent client wants access.** Same gateway, OAuth client registration, scoped tool subset, stricter quotas; no separate back door.

## Rubric

Auth delegation and policy 25; registry/discovery quality 25; audit and side-effect classes 20; capacity/context maths 15; failure isolation 15.

## 60-90 second closing

"Domain MCP servers behind one gateway that authenticates agent plus delegated user, authorises per tool, rate-limits, and audits every call. The registry enforces description quality, versioning, and selection evals, because at 300 tools agents must search for tools rather than carry 75k tokens of schemas. Writes are classified by reversibility with idempotency keys and approvals, credentials are injected server-side, and tool results are treated as untrusted data. Onboarding a tool becomes filling in the platform contract, not building auth and audit again."
