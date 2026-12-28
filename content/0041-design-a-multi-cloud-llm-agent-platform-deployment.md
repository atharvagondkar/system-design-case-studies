---
title: Design a Multi-Cloud LLM / Agent Platform Deployment
group: Core System Design
order: 41
---
# Design a Multi-Cloud LLM / Agent Platform Deployment

> Hypothetical teaching numbers for case 41; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design deployment of an LLM/agent platform across AWS, GCP, and Azure so enterprise customers can run it in their cloud of choice, with one control plane, consistent policy, and no lowest-common-denominator product. Objective: same agent definitions, evals, and observability everywhere; a cloud outage degrades one region, not the product; customer data stays in the customer's cloud/region. Constraints: GPU availability differs by cloud and region; managed LLM APIs differ in models and quotas; identity systems differ (IAM, Entra ID, Google IAM).

## Clarifying questions, with assumed answers

- Deployment model? Assume SaaS control plane plus data plane per cloud, with BYOC option for regulated customers.
- Scale? Assume 200 enterprise tenants, 5M agent runs/day, peak 300 runs/s.
- Models? Mix of managed APIs per cloud plus self-hosted open models for pinned workloads.
- Portability requirement? Agent definitions and data exportable; no tenant locked to one cloud's proprietary AI service.

## Capacity maths

```text
Agent runs: 5M/day; avg run = 6 LLM calls, 4k in / 800 out tokens per call
  tokens/day = 5M x 6 x 4,800 = 144B tokens/day across clouds
Peak concurrency: 300 runs/s x 45 s avg run = 13,500 concurrent runs
Tool calls: 5M x 4 = 20M/day, each sandboxed, 2 s avg -> 460 concurrent sandboxes avg
Trace storage: 5M runs x 60 KB trace = 300 GB/day; 90-day retention = 27 TB
Control plane: config/policy reads cached at data plane; writes are rare
  (deploys, policy changes) -> control plane can be single-region with replicas
```

The split is the design: control plane is low-throughput and consistency-sensitive; data plane is high-throughput, latency-sensitive, and must keep running when the control plane is unreachable.

## API and schema

```text
POST /v1/agents {name, definition_ref, tools[], policy_ref}        (control plane)
POST /v1/agents/{id}/deploy {cloud, region, model_routing, replicas}
POST /v1/runs {agent_id, input, tenant_id, idempotency_key}         (data plane)
GET  /v1/runs/{id} -> status, steps[], cost, trace_ref
PUT  /v1/policies/{id} {allowed_tools, data_residency, budget_caps, approval_rules}
```

```sql
tenants(tenant_id, cloud, region, data_residency, identity_provider)
agents(agent_id, tenant_id, definition_version, state)
deployments(agent_id, cloud, region, model_map JSONB, version, health)
runs(run_id, agent_id, tenant_id, status, tokens_in, tokens_out, cost, started_at)
policies(policy_id, tenant_id, rules JSONB, version, signed_hash)
```

Policies are signed and versioned; data planes verify signature and cache last-known-good, so a control-plane outage cannot silently widen permissions.

## Diagram

```text
CONTROL PLANE (1 primary + replicas): registry, policy, releases,
  evals, billing aggregation  --config/policy-->  data planes
DATA PLANE per cloud/region: agent runtime + sandboxed tools
  -> LLM gateway (managed APIs + self-hosted, per-cloud mapping)
  -> state (Postgres/object store), vector store, checkpoints
Telemetry: aggregated metrics only -> control plane (no raw content)
```

## Architecture

Control plane (one primary region, read replicas): tenant/agent registry, policy authoring, deployment orchestration, eval and release management, billing aggregation. Data plane per cloud/region: agent runtime (step loop, tool execution in sandboxes, memory/checkpoint store), LLM gateway abstracting managed APIs and self-hosted pools behind one internal interface with per-cloud model mapping, vector store, and telemetry pipeline that ships aggregated metrics (not raw customer content) to the control plane.

Portability layer is deliberately thin: containers on Kubernetes everywhere, object storage and Postgres-compatible state, OpenTelemetry traces, OIDC federation into each cloud's identity. Cloud-native services are used at the edges where they do not leak into agent definitions: managed LLM endpoints, KMS, load balancers. Model routing table per deployment maps logical tiers (flagship/fast/embedding) to concrete models per cloud, with eval gates verifying each mapping meets quality bars before traffic shifts.

Deployment flow: agent definition promoted through environments with eval suite; orchestrator rolls data planes cloud-by-cloud, canary tenant first, automatic rollback on error/latency/cost regression. BYOC variant ships the same data-plane bundle into the customer's account/VPC with outbound-only control channel; upgrades are customer-approved windows.

Failure isolation: tenant pinned to cloud/region by residency; cross-cloud failover only for tenants whose policy allows it, with data-plane state (checkpoints) replicated only where permitted. Quota management per cloud LLM API is central: the gateway tracks provider quotas and sheds to self-hosted models before hitting hard limits.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Control/data plane split, K8s data planes (recommended) | Enterprise cloud choice, residency | Operational surface x3 clouds |
| Single cloud, customers come to you | Speed, simplicity, GPU deals | Regulated/locked-in enterprise deals lost |
| Fully cloud-native per cloud (3 products) | Deepest native integration | Feature drift, triple eval/policy burden |

## Scaling and failure handling

Data planes scale independently; a GPU shortage in one cloud shifts new tenants to other clouds at provisioning time, not mid-flight. Control plane outage: running agents continue on cached policy/config; new deploys pause. Provider LLM outage: gateway fails over within cloud (alternate model) then across clouds if policy allows. Cost runaway: per-tenant budget caps enforced in data plane with hard stop, since control-plane billing lag cannot be the brake.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Runtime | EKS | GKE | AKS |
| Managed LLMs | Bedrock | Agent Platform (formerly Vertex AI) / Gemini | Azure OpenAI / Foundry |
| State | RDS Postgres, S3, ElastiCache | Cloud SQL, GCS, Memorystore | Azure Postgres, Blob, Redis |
| Identity/KMS | IAM + KMS | IAM + Cloud KMS | Entra ID + Key Vault |
| Telemetry | CloudWatch/OTel | Cloud Monitoring/OTel | Azure Monitor/OTel |

Terraform modules per cloud share variables and policy; drift detection runs daily against all three.

## Traps

- Abstracting so hard that no cloud's strengths are usable and every feature is built thrice anyway.
- Control plane in the request path; its outage becomes a global agent outage.
- Assuming model parity across clouds without per-mapping eval gates.
- Replicating customer content to the control plane for "observability"; residency breach by design.
- Ignoring per-provider LLM quotas until a tenant launch hits them.

## Follow-ups, with answers

**A cloud region fails with 40 tenants pinned there.** Residency-pinned tenants get degraded status and data-plane restart in-region when it recovers; failover-allowed tenants shift with checkpoint state. The policy decided this before the incident.

**Customer demands their cloud's newest model day one.** Add to routing table behind eval gate and canary tenant; logical tier mapping means agent definitions do not change.

**Costs differ 2x between clouds for same workload.** Publish per-cloud unit costs, steer new tenants, negotiate committed capacity where volume concentrates; do not hide the difference in blended pricing until margins break.

**BYOC customer refuses an upgrade.** Version skew policy: support N-2, security patches backported, control plane negotiates capability flags per data-plane version.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: tokens first, sandboxes second, control plane last

At $3\times$ the platform runs $15$M agent runs/day and $432$B tokens/day, peaks near $900$ runs/s, and holds about $40{,}500$ concurrent runs at a $45$-second average duration. Trace storage reaches $900$ GB/day and $81$ TB over ninety days, while sandboxed tool execution averages roughly $1{,}380$ concurrent sandboxes before peaks. None of this stresses the control plane, whose writes remain deploys and policy changes; it stresses provider LLM quotas, GPU-backed self-hosted pools and sandbox cold-start capacity in each cloud separately. At $10\times$ — $50$M runs/day, $1.44$ trillion tokens/day, $3{,}000$ runs/s peak, $135{,}000$ concurrent runs and $270$ TB of retained traces — a single cloud's quota or a single model's rate limit becomes a product ceiling, and per-tenant budget enforcement must be local and immediate because billing aggregation lag would allow material overspend. Trace sampling also stops being optional: full $60$ KB traces for every run compete with checkpoint state for storage budget, so successful routine runs keep summaries while failures and sampled runs keep full detail, subject to tenant policy. The unit to defend is cost per successful run by cloud, since identical agents can differ twofold in price across placements.

$$Tokens_{day} = Runs \times CallsPerRun \times (Tokens_{in}+Tokens_{out})$$

With $5$M runs, six calls and $4{,}800$ tokens per call, the base case is $144$B tokens/day; every sensitivity is a multiplier on one of those three factors.

### Failure drill: one cloud's flagship model quota exhausts at peak

In a game day, cap the flagship model in one cloud at $50\%$ of forecast and watch the gateway. Detection thresholds: provider $429$ rate above $1\%$ of calls for five minutes, queueing delay pushing run p95 latency $25\%$ over baseline, or quota headroom forecast to zero within two hours at current burn. The data plane sheds in a pre-agreed order — batch and eval workloads pause, fast-tier routing absorbs eligible steps, self-hosted pools take pinned workloads, and only tenants whose residency policy permits cross-cloud movement fail over. Control-plane policy stays cached and signed, so the incident cannot widen tool permissions while engineers improvise. Rollback is routing-table restoration once quota is raised or demand falls, with eval spot-checks on any substitute model before it keeps production traffic. The drill passes if no tenant exceeds budget caps, no content crosses a residency boundary, and error rate for interactive runs stays under $1\%$. If shedding order has to be invented during the drill, it is written into policy before the next tenant launch in that cloud.

### Rollout and ownership

Bring clouds up one at a time with the same conformance suite: deploy the data plane, run eval gates against each logical model tier mapping, onboard a canary tenant, then expand by tenant cohort while comparing cost per run, latency and eval scores across clouds. Platform engineering owns control plane, gateway and deployment orchestration; cloud-specific owners own identity, KMS and quota relationships; tenant teams own agent definitions and budget caps; security owns residency policy and BYOC upgrade windows. Success requires identical agent definitions running unmodified, policy propagation verified by signed-version checks, and observability showing aggregates without raw content leaving a tenant cloud. Abort a cloud expansion if eval parity fails on any tier, quota headroom is under $30\%$ of forecast peak, or unit cost exceeds the published per-cloud rate by $20\%$ unexplained. Version skew is explicit: BYOC data planes may lag, capability flags negotiate features, and security patches backport to supported versions rather than forcing an upgrade window.

Tenant concentration is the sensitivity averages hide. If the largest twenty tenants produce most runs, one tenant launch can exhaust a cloud region's quota while global utilisation looks calm, and one tenant's residency pin can strand capacity elsewhere. Forecasts, quota requests and budget alerts therefore break down by tenant cohort and cloud, with launch reviews required when a single tenant would consume more than a tenth of a pool.

### Sources

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [HashiCorp Terraform documentation](https://developer.hashicorp.com/terraform/docs)

## Rubric

Control/data plane split 25; portability versus native tradeoff 20; residency and identity 20; capacity/cost maths 20; failure isolation 15.

## 60-90 second closing

"One control plane for agents, policy, evals, and billing; a Kubernetes data plane per cloud and region running the agent runtime, sandboxed tools, and an LLM gateway that maps logical model tiers to each cloud's concrete models behind eval gates. Data planes cache signed policy and keep running if the control plane dies; customer content never leaves its cloud, only aggregated metrics do. At a hypothetical 5M runs a day, budget caps and provider-quota management live in the data plane, because that is where the spend happens."
