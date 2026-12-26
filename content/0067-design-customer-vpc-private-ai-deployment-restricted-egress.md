---
title: Design Customer-VPC / Private AI Deployment (Restricted Egress)
group: AI System Design
order: 67
---

# Design Customer-VPC / Private AI Deployment (Restricted Egress)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

An enterprise customer will run AI inside its own VPC with restricted egress: no data leaves, models and updates arrive through controlled channels, and the vendor still needs health signals and upgradeability. This is the forward-deployed private deployment pattern.

**Objective.** North-star: production AI workload live in customer VPC within 6 weeks, zero unauthorised egress verified. Guardrails: p95 latency within 15% of SaaS baseline, upgrade window under 4 h with rollback, audit log completeness 100% for admin actions.

## Clarifying questions (with the answers assumed)

- **What egress is allowed, exactly?** Typically DNS + an allowlisted telemetry endpoint with aggregated metrics, or fully air-gapped with manual bundle transfer.
- **Who operates what?** Vendor supplies signed images/charts; customer runs cloud account, IAM and network policy; shared runbook defines the seam.
- **Which models and hardware?** Open-weight or vendor-licensed models on customer GPUs; sizing agreed from load test, not brochure numbers.

## Capacity exhibit

Start from demand, not from a diagram for “Design Customer-VPC / Private AI Deployment (Restricted Egress)”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Workload | 2.5M requests/day, peak 90 req/s (hypothetical) | 2k input + 600 output tokens avg |
| GPU sizing | ~40 H100-equivalents at 55% utilisation target | Peak 90 req/s x 600 out = 54k tok/s; /2,500 tok/s/GPU /0.55 = ~39, plus AZ/upgrade headroom (load-test the real model) |
| Bundle size | Model weights 140 GB, images 18 GB | Transfer via signed artefact store or physical media if air-gapped |
| Telemetry | Aggregated counters hourly, <50 KB/day | No prompts, no outputs, no identifiers |

## Diagram

```text
CUSTOMER VPC: private subnets, egress firewall default-deny
User (IdP-fronted gateway) -> internal LB -> model serving (GPU)
  -> vector store + object storage in-account (customer KMS keys)
Signed artefacts (images/weights + SBOM) -> admission controller
  rejects unsigned; offline licence token (grace period)
Local observability; redacted health bundle exported by customer
```

## Architecture

Components for “Design Customer-VPC / Private AI Deployment (Restricted Egress)” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Deployment via Terraform/Helm into customer account: private subnets, no public ingress except customer IdP-fronted gateway, egress firewall default-deny with explicit allowlist.
- Model serving (vLLM/Triton) behind internal load balancer; vector store and object storage stay in-account with customer KMS keys.
- Signed artefact pipeline: images and weights carry signatures and SBOMs; admission controller rejects unsigned workloads.
- Licence/entitlement checked offline via signed token with grace period, so a network partition never stops production inference.
- Observability stack local (Prometheus/Grafana/Loki); optional redacted health bundle exported by customer action, reviewed before send.

## Data and model design

Customer data never enters vendor systems: embeddings, logs and fine-tuning sets remain in-account. Retrieval indexes built locally from customer documents with ACLs mirrored from source systems. Model updates are evaluated on a customer-held golden set inside the VPC; vendor receives only pass/fail aggregates if the contract allows. Secrets via customer vault; vendor staff access is just-in-time, customer-approved, session-recorded.

## Evals, safety and observability

Acceptance suite runs in-VPC: functional evals on customer golden set, load test at 1.5x peak, egress test proving blocked destinations fail, restore-from-backup drill. Release gates: eval regression <2% relative, p95 latency within budget, rollback rehearsed. Ongoing: local dashboards for drift (input length, refusal rate, retrieval hit rate) reviewed in monthly joint ops.

## Cost exhibit

Customer cloud: ~40 GPUs x ~$2.40/GPU-hr blended reserved x 730 hrs = ~$70k/month plus storage/network $6k. Vendor platform fee must cover support burden: budget 0.5 FTE forward-deployed engineer per large deployment in year one. Compare SaaS: inference alone at 2.5M req/day would be ~$55k/month at typical API prices — at this 70B-class sizing private wins on control, not cost; it only approaches cost parity with a smaller/quantised model, higher utilisation, or a much larger volume, so quote the control premium explicitly.

## Recommendation and phased rollout

**Recommendation.** Deliver the in-VPC deployment with signed artefacts, default-deny egress and offline licence checks. Phase 1 (weeks 1-2): network/IAM design, egress allowlist agreed and tested with blocked-destination probes. Phase 2: staging deployment, golden-set evals and load test at 1.5x peak inside the VPC. Phase 3: production cutover with blue/green namespaces, restore drill and joint runbook sign-off. Success is proven by drills — egress failure tests, rollback rehearsal, backup restore — witnessed by customer security. Telemetry stays aggregated and customer-reviewed; any expansion of data leaving the boundary is a contract change, not a config change.

## Alternates — and when each wins

- Vendor SaaS with private networking (PrivateLink) and zero-retention terms: wins on speed and cost for most customers; loses where regulation or policy forbids data leaving the account.
- Fully air-gapped on-prem: wins for defence/classified; loses on upgrade cadence and GPU procurement lead times.

## Scaling and failure handling

Scale inside the VPC by adding GPU nodes; the constraint is customer change control, so capacity pre-provisioned for known peaks. Multi-AZ within region; cross-region only if residency allows. Version skew managed by blue/green namespaces and feature flags, never in-place mutation of the running stack.

## Cloud deployment (AWS / GCP / Azure)

AWS: EKS in customer account, PrivateLink, KMS, GuardDuty findings shared by customer. GCP: GKE with VPC-SC, Binary Authorization for signed images. Azure: AKS with Azure Policy, Private Endpoints, Confidential Computing where required. The artefact and chart design stays cloud-agnostic; only IAM/network modules differ per cloud.

## Traps that fail this case

- Assuming egress rules from a slide deck instead of testing blocked destinations.
- Licence checks that phone home and fail closed during a partition.
- Vendor support asking for logs containing prompts — design redacted bundles upfront.
- Sizing GPUs from vendor benchmarks on different sequence lengths.

## Interview follow-ups

**How do security patches land fast?** Pre-signed emergency bundle path with customer-approved expedited change; target 72 h for critical CVEs, measured in joint ops review.

**What if the customer forks configuration?** Config is code in a shared repo; drift detection alerts, and support terms define supported deltas.

**How is model quality proven without data leaving?** Golden-set evals run in-VPC; vendor sees aggregate scores under NDA or customer attestation.

**Exit plan?** Export of indexes, prompts, configs and logs in open formats; weights licence terms for wind-down stated upfront.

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

Private deployment is a trust architecture: signed artefacts, default-deny egress, local data and evals, and an operating seam both sides can audit. Cost roughly ties SaaS at scale; the product being bought is control, so prove control with egress and restore drills, not promises.
