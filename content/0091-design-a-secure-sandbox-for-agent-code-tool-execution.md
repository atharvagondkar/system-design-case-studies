---
title: Design a Secure Sandbox for Agent Code/Tool Execution
group: AI System Design
order: 91
---

# Design a Secure Sandbox for Agent Code/Tool Execution

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

Agents need to execute code and tools safely: a secure sandbox platform with isolation, resource limits, network controls, secret handling and audit — fast enough that developers and agents actually use it.

**Objective.** North-star: sandbox start p95 under 2 s (warm) and zero escapes or cross-tenant data access in testing (hypothetical). Guardrails: default-deny network egress, CPU/memory/time limits enforced, secrets injected just-in-time and never logged.

## Clarifying questions (with the answers assumed)

- **Threat model?** Untrusted model-generated code, prompt-injected instructions, malicious packages, data exfiltration attempts.
- **Workload shapes?** Short scripts (seconds), data analysis (minutes), builds/tests (tens of minutes) — tiers with different limits.
- **State needs?** Ephemeral by default; workspace persistence opt-in with encryption and retention limits.

## Capacity exhibit

Start from demand, not from a diagram for “Design a Secure Sandbox for Agent Code/Tool Execution”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Executions | 1.8M/day, peak 420 concurrent sandboxes (hypothetical) | Median runtime 11 s |
| Resource tiers | 2 vCPU/4 GB default, up to 16 vCPU/64 GB | Hard timeouts 60 s to 30 min by tier |
| Cold start | MicroVM snapshot restore p95 1.6 s | Warm pool sized to peak burst |
| Egress | Allowlisted package registries/APIs only | All other egress denied and logged |

## Diagram

```text
Agent task -> policy engine (mounts, egress allowlist, cgroups)
  -> scheduler (warm pools per runtime, tier packing)
  -> microVM/gVisor sandbox per execution (no shared-kernel trust)
Secret broker: short-lived creds injected, redacted, revoked on exit
Artefact service: outputs/diffs/logs (size caps, malware scan)
Egress: allowlisted registries/APIs only; all else denied + logged
```

## Architecture

Components for “Design a Secure Sandbox for Agent Code/Tool Execution” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Isolation via microVMs (Firecracker-style) or gVisor-class sandboxing per execution; no shared kernel trust between tenants for untrusted code.
- Policy engine per tenant/task: filesystem mounts (read-only inputs, writable scratch), network allowlist, syscall filtering, resource cgroups.
- Secret broker injects short-lived credentials via environment/file at start, redacts them from logs/output, revokes on exit.
- Artefact service captures outputs, diffs and logs with size caps; malware scanning before artefacts re-enter trusted systems.
- Scheduler packs sandboxes by tier, warm pools per runtime image, preemption of low-priority batch under load.

## Data and model design

Images are signed, minimal and patched on cadence; package installation from allowlisted registries with hash pinning to reduce supply-chain risk. Prompt-injection assumption: code and tool instructions may be adversarial even when the user is benign, so policy derives from tenant/task config, not agent requests. Audit logs record code hash, inputs, egress attempts and outputs metadata for incident reconstruction without storing secrets.

## Evals, safety and observability

Security testing: escape attempts, egress bypass, resource-exhaustion, fork bombs, crypto-mining patterns in CI and quarterly red-team. Reliability: start latency, execution success, scheduler fairness. Abuse detection: mining signatures, scanning behaviour, repeated egress denials trigger tenant review. Any confirmed escape halts new executions pending patch and disclosure process.

## Cost exhibit

Compute: 420 concurrent x 2 vCPU avg at utilisation targets ~$54k/month plus warm-pool overhead 18% (hypothetical). MicroVM isolation costs ~12% performance vs containers — priced as insurance. Per-execution metering by tier enables chargeback and abuse economics (mining becomes unprofitable and visible).

## Recommendation and phased rollout

**Recommendation.** Build microVM sandboxing with default-deny egress and just-in-time secrets. Phase 1: isolation, policy engine, resource tiers and audit logging; escape/egress test suite in CI. Phase 2: warm pools for start latency, artefact scanning, abuse detection and per-tenant metering. Phase 3: multi-region placement and tier expansion gated on security retesting. Any confirmed escape halts new executions pending patch. Density optimisation never trades away isolation for untrusted code. Developer experience is measured alongside security: time from agent request to first output, error-message clarity for policy denials, and a documented allowlist-request path with response-time targets.

## Alternates — and when each wins

- Plain containers with seccomp: wins on density/start time; loses kernel-shared isolation — acceptable only for trusted code.
- Developer VMs per user: win on familiarity; lose elasticity, cost and policy consistency for agent-scale execution.

## Scaling and failure handling

Warm pools per region/runtime absorb bursts; scheduler sheds batch tiers first. Image distribution via peer caching to avoid registry storms. Multi-region placement follows data residency of inputs; execution state never migrates mid-run. Failure of a host kills sandboxes cleanly with retry semantics for idempotent tasks.

## Cloud deployment (AWS / GCP / Azure)

AWS: Firecracker on EC2 bare metal, EKS orchestration, PrivateLink egress control. GCP: GKE Sandbox (gVisor), Cloud Run jobs for trusted tiers. Azure: AKS with Kata containers, Azure Firewall egress. Isolation technology and egress control matter more than cloud brand.

## Traps that fail this case

- Trusting agent-requested network access instead of tenant policy.
- Secrets in environment dumps, logs or artefacts.
- Containers marketed as sufficient isolation for adversarial code.
- No resource limits — one fork bomb denies the fleet.

## Interview follow-ups

**Sandbox tries to reach metadata endpoint — what happens?** Blocked by network policy and IMDS hardening, attempt logged and alerted; repeated attempts suspend tenant keys pending review.

**Legitimate task needs new external API?** Allowlist request workflow with owner approval, scoped per tenant/task, expiry by default.

**Package install pulls malicious dependency?** Registry allowlist, hash pinning, install-time scanning, egress limits contain blast radius; incident process for affected artefacts.

**Long build exceeds timeout?** Tier upgrade path with checkpointed workspace; timeouts never silently extended by agent request.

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

Sandbox design assumes code is hostile and agents can be manipulated: microVM isolation, default-deny egress, just-in-time secrets and full audit. Start latency and density matter only after escape resistance is proven.
