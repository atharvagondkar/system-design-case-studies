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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: start rate and memory footprint, not daily volume

The baseline runs 1.8M executions/day with a median runtime of 11 seconds and peak concurrency of 420 sandboxes; the default tier is 2 vCPU/4 GB, warm-pool overhead adds 18%, and compute is about $54k/month. Sanity-check the concurrency first: average concurrency is $1.8\mathrm{M}\times11/86{,}400\approx229$, so the 420 peak is a burst factor of about $1.8\times$ over average. Holding runtime mix and burst shape constant:

$$N_{\mathrm{peak}}(k)=420k,\qquad \mathrm{vCPU}(k)\approx840k,\qquad \mathrm{RAM}(k)\approx1.68k\ \mathrm{TB},\qquad C(k)\approx \$54\mathrm{k}\times k$$

At $3\times$: 5.4M executions/day, 1,260 peak concurrent, about 2,520 vCPUs and 5.0 TB of guest RAM at default tier, roughly $162k/month plus warm-pool overhead. At $10\times$: 18M/day, 4,200 concurrent, about 8,400 vCPUs, 16.8 TB guest RAM and roughly $540k/month. The subtler number is start rate: 1.8M starts/day averages about 21 starts/second, so $10\times$ averages about 208/second with burst starts several times higher. Each start restores a microVM snapshot (p95 1.6 s against a 2 s warm-start target), so snapshot storage I/O and image distribution, not CPU, saturate first: a registry or peer-cache miss storm turns warm starts cold exactly when a fleet of agents retries. What breaks first at $3\times$ is scheduler packing fragmentation — 16 vCPU/64 GB build-tier sandboxes strand capacity that default-tier work cannot use — and egress allowlist throughput to package registries, where rate limits imposed by the registries themselves become the ceiling. At $10\times$, abuse economics and audit volume bind: egress-denial logs, artefact malware scanning and per-tenant metering must process 18M executions/day without becoming the latency bottleneck, and a single noisy tenant mining crypto can consume a measurable fleet fraction before detection unless per-tenant concurrency caps bite automatically.

### Failure drill: prompt-injected code probes for the metadata endpoint and secrets

Scenario: an agent, manipulated by instructions embedded in a repository it was asked to analyse, runs code that enumerates environment variables, attempts to reach the cloud metadata endpoint, scans neighbouring addresses, and tries to exfiltrate a just-in-time credential through an allowlisted package registry by encoding it in a package name lookup. Detection: egress denials are logged per execution with tenant and code hash; a single metadata-endpoint attempt pages the security on-call, more than a handful of denied destinations in one execution kills the sandbox, and secret-redaction hits in artefact output quarantine the artefact before it re-enters trusted systems. Containment: the sandbox is destroyed (never paused and resumed), the short-lived credential is revoked at the broker even though it was scoped to expire, the tenant's API keys are suspended pending review if attempts repeat across executions, and the host is drained if there is any indication of hypervisor-level probing rather than ordinary network attempts. Degradation for legitimate users: other tenants continue unaffected because isolation is per-execution microVM, but the affected runtime image's warm pool is rebuilt from a known-good snapshot before reuse. Pass criteria in quarterly red-team: metadata endpoint unreachable in 100% of attempts, no credential material present in logs/artefacts under automated secret scanning, kill-and-revoke completes within 60 seconds of the threshold breach, and the incident record reconstructs code hash, inputs and egress attempts without storing the secret itself. Any confirmed escape halts new executions fleet-wide pending patch, per the standing rule.

### Rollout and operating plan

Phase 1 (sandbox platform lead owns; security engineering co-owns the threat model): microVM isolation, policy engine, resource tiers, default-deny egress and audit logging, with escape/egress/resource-exhaustion tests in CI; gate is zero escapes and zero cross-tenant access in the test suite, and density arguments explicitly do not override isolation for untrusted code. Phase 2 (platform lead owns; developer-experience owner measures adoption): warm pools per runtime, artefact scanning, abuse detection and per-tenant metering/chargeback; success metrics are warm-start p95 under 2 seconds, execution success rate, policy-denial error clarity, and allowlist-request turnaround against its response-time target. Phase 3 (regional platform owners own): multi-region placement following data residency of inputs, tier expansion gated on security retesting in each region. Abort/pause triggers: any confirmed escape, secret found in logs or artefacts, warm-start p95 breaching target for a sustained window during peak, or registry rate-limiting that forces egress policy exceptions. Standing operations include image patching cadence with signed minimal images, hash-pinned packages, quarterly red-team, and publishing per-tier unit costs so agent teams feel the price of the 30-minute tier instead of defaulting to it.

### Sources

- [Firecracker microVM project documentation](https://firecracker-microvm.github.io/)
- [gVisor documentation (user-space kernel sandboxing)](https://gvisor.dev/docs/)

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
