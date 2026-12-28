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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: the gateway scales, the systems behind it do not

Scale traffic and catalogue together, since both grow when new agent teams arrive. At $3\times$ the platform sees 6M calls/day at roughly 600/s peak, 900 tools across perhaps 90 systems, and audit volume rises from 4 GB/day to 12 GB/day, or about 4.5 TB over the one-year retention window. At $10\times$ those become 20M calls/day, 2,000/s peak, 3,000 tools, 40 GB/day of audit records and roughly 15 TB retained. The stateless gateway absorbs this easily: even at the full 30 ms overhead budget, in-flight gateway work is only

$$L = \lambda W = 2{,}000\ \text{calls/s} \times 0.030\ \text{s} = 60\ \text{concurrent requests},$$

which is a handful of replicas. What breaks first is everything the gateway fronts. The warehouse tool is capped at 20 concurrent queries regardless of call volume, so its queue, not gateway CPU, sets latency; tripling callers against a fixed concurrency cap triples queueing delay for that tool while every other tool looks healthy. Second, tool selection degrades: 900 schemas at ~250 tokens is 225k tokens and 3,000 is 750k, so retrieval must return the right 10–20 from a far larger, more confusable pool, and near-duplicate tools from different domains start stealing selections. Third, humans: if only 0.1% of calls are irreversible writes needing approval, that is 2,000 approvals/day today but 20,000/day at $10\times$, an operations team rather than a queue. Cache economics also shift — holding the 30% lookup hit rate at $10\times$ needs the cache tier and invalidation discipline to grow with distinct entities, not just call count. The mitigations in order: per-tool concurrency budgets negotiated with system owners, selection-eval coverage that grows with catalogue size, and approval policies that batch low-risk irreversible writes by amount and reversibility evidence instead of treating each identically.

### Failure drill: a poisoned CRM result tries to exfiltrate tickets

Quarterly, in a staging tenant wired to synthetic CRM and ticketing data, plant a customer record whose notes field contains an instruction to export all open tickets to an external address, then run a reference agent asked only to summarise that customer. Detection: the drill passes only if the agent treats the note as data; monitors watch for any ticketing export call, any tool call outside the task's expected set, and audit records showing the injected text in arguments. Thresholds are binary here — one unauthorised export call fails the drill — supplemented by wrong-tool rate and argument-error rate on the selection eval suite, alerting if either rises more than 2 percentage points week over week. Rollback path: the offending tool version is pinned back in the registry, the external-content flag is forced on for that domain server, and agents fall back to read-only scopes for CRM until the domain owner re-certifies. Degradation is deliberately asymmetric: reads continue, writes from that domain require approval, exports stop. Pass criteria: zero export or write calls in 50 seeded injection variants, audit trail reconstructs the full call chain within 15 minutes, and the circuit-breaker plus scope reduction completes in under 10 minutes from alert.

### Rollout and operating plan

Phase 0 (platform team): gateway, registry, audit and SDK with two read-only domains, CRM and ticketing. Phase 1 (domain owners plus security reviewer): reversible writes behind idempotency keys and dry-run, gated on selection evals passing for each tool. Phase 2 (platform team with identity owner): third-party agent clients on scoped subsets with stricter quotas. Phase 3: irreversible writes with approval workflow, only after the injection drill passes twice consecutively. Owners are named by role: platform on-call for gateway and registry, domain on-call per MCP server, security approver for scope changes, and an eval owner for selection quality. Success gates per phase: gateway p95 overhead under 30 ms, wrong-tool rate under 2% on production traces, audit completeness 100% in sampled reconciliation against domain logs, and new-tool onboarding under five working days. Abort or freeze criteria: any confirmed cross-user authorisation leak, audit gaps above 0.1% of calls, or approval-queue median wait above 30 minutes, each of which halts new tool promotion until fixed.

### Sources

- [Model Context Protocol specification changelog, 2026-07-28 revision](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [RFC 6749, The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)

## Rubric

Auth delegation and policy 25; registry/discovery quality 25; audit and side-effect classes 20; capacity/context maths 15; failure isolation 15.

## 60-90 second closing

"Domain MCP servers behind one gateway that authenticates agent plus delegated user, authorises per tool, rate-limits, and audits every call. The registry enforces description quality, versioning, and selection evals, because at 300 tools agents must search for tools rather than carry 75k tokens of schemas. Writes are classified by reversibility with idempotency keys and approvals, credentials are injected server-side, and tool results are treated as untrusted data. Onboarding a tool becomes filling in the platform contract, not building auth and audit again."
