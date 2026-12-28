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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: two different $10\times$ stories, only one is about GPUs

Scaling one customer's workload is arithmetic. Holding 2,000 input plus 600 output tokens and the case's $2{,}500$ output tokens/second/GPU at a $0.55$ utilisation target:

$$\text{GPUs}=\frac{\text{peak req/s}\times600}{2500\times0.55}$$

Baseline peak 90 req/s needs about 39 GPUs, rounded to 40 with headroom. At $3\times$ — 7.5M requests/day, 270 req/s peak, 162k output tokens/second — the fleet is roughly 118–120 H100-equivalents and, at \$2.40/GPU-hour over 730 hours, about \$210k/month before storage and network. At $10\times$ — 25M requests/day, 900 req/s, 540k output tokens/second — it is roughly 390 GPUs and about \$700k/month, at which point the SaaS comparison flips: API inference that cost about \$55k/month at baseline would be roughly \$550k/month, so private deployment can finally win on cost as well as control, provided utilisation really holds at $0.55$ and sequence lengths do not creep. The bundle, however, does not shrink: 140 GB of weights plus 18 GB of images per upgrade, and blue/green namespaces mean staging that 158 GB alongside the running stack inside a change-controlled VPC.

Scaling the *number of customers* breaks different things first. Ten deployments at baseline size are still only about 400 GPUs in aggregate, but they are ten network designs, ten egress allowlists, ten golden sets, ten upgrade windows and, at 0.5 FTE of forward-deployed engineering each in year one, five engineers who cannot be pooled because each customer's data and access approvals are separate. Version skew becomes the dominant risk: customers upgrade on their own change calendars, so the vendor must support several signed bundle versions simultaneously, backport critical CVE fixes to each, and keep the offline licence grace logic correct across all of them. Telemetry stays tiny by design — under 50 KB/day per deployment, so even $10\times$ customers produce under 500 KB/day — which means the vendor's fleet-wide health picture remains deliberately coarse, and a defect that only manifests on one customer's document mix may never be visible centrally. What breaks first, in short, is not inference but the operating seam: change control, support staffing and multi-version maintenance.

### Failure drill: an upgrade bundle is rejected at 02:00, mid-window

Scenario: during a customer's four-hour upgrade window, the admission controller rejects the new model-serving image because its signature chains to a rotated signing key the customer's policy bundle does not yet trust, while the old namespace has already been drained for the blue/green switch. Detection is immediate and mechanical — admission-denial events, pods stuck pending, internal load-balancer health checks failing on the new namespace — but the drill tests the human path: who is paged on each side, and does anyone propose the forbidden shortcut of disabling signature verification "temporarily"? The correct degradation is to halt the switch, restore traffic to the previous namespace (which must therefore never be deleted until the new one passes golden-set evals), and ship the trust-root update as its own small signed bundle through the customer's expedited change path. Inference continues on the old version; the licence token's grace period ensures nothing fails closed. Pass criteria: production p95 latency back within 15% of baseline within 30 minutes, zero unsigned workloads admitted, rollback completed inside the original window, audit log shows every admin action including the rejected attempts, and the post-drill fix adds a pre-flight signature-chain check against the customer's actual policy bundle in staging.

### Operating plan: sell drills and version discipline, not just deployment

The vendor forward-deployed lead owns artefact signing, bundle contents and the joint runbook; the customer cloud/platform owner owns IAM, network policy and change approval; customer security owns egress allowlist and blocked-destination probes; the vendor support lead owns multi-version backport policy. Roll out per customer in the three phases already described — network/IAM design, staging with golden-set and $1.5\times$ peak load tests, production cutover with restore drill — and stagger customers so no more than a fixed number of upgrade windows run in the same week. Gates per deployment: egress probes to non-allowlisted destinations fail, eval regression under 2% relative on the customer golden set, p95 latency within 15% of the SaaS baseline, rollback and backup-restore rehearsed with customer witnesses, audit-log completeness 100% for admin actions. Abort or pause a deployment if egress testing finds any unauthorised path, if the customer cannot staff change windows for critical patches inside the 72-hour target, or if configuration drift from the shared repo exceeds the supported delta. Quarterly joint ops reviews version skew across the fleet and forces an upgrade-or-explicitly-accept-risk decision for any deployment more than two versions behind.

### Sources

- [AWS documentation, What is AWS PrivateLink?](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [Sigstore documentation, Cosign signing overview](https://docs.sigstore.dev/cosign/signing/overview/)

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
