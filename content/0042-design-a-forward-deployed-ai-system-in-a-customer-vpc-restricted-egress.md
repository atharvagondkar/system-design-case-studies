---
title: Design a Forward-Deployed AI System in a Customer VPC (Restricted Egress)
group: Core System Design
order: 42
---
# Design a Forward-Deployed AI System in a Customer VPC (Restricted Egress)

> Hypothetical teaching numbers for case 42; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Deploy an AI system (RAG assistant over internal documents plus workflow agents) inside a bank's VPC. Egress is restricted: no internet, no calls to vendor SaaS, data cannot leave. Objective: production quality answers with citations, updates delivered without opening egress, observability the vendor can use without seeing customer content. Constraints: customer security review gates every component; GPUs inside the VPC are limited; identity is the customer's IdP; the vendor team has no standing access.

## Clarifying questions, with assumed answers

- Data and users? Assume 2M documents, 8,000 employees, 60k queries/day peak 20/s.
- Egress rules exactly? Assume allowlist of vendor endpoints via proxy for signed artefacts only, or fully air-gapped with manual media transfer; design for the stricter, degrade gracefully.
- Model choice? Assume self-hosted open-weight 70B-class on customer GPUs, or customer's own cloud LLM endpoint inside the VPC boundary.
- Update cadence? Monthly model/app releases, weekly prompt/config, emergency security patches.

## Capacity maths

```text
Queries: 60k/day, peak 20/s; per query 3k in / 600 out tokens
  output peak = 20 x 600 over ~15 s streams = ~800 tok/s sustained
  -> 1-2 H100-class GPUs for generation, +1 for embeddings/rerank, N+1 spare
Corpus: 2M docs x 6 chunks = 12M chunks; vectors int8 1,024 dims = 12 GB
  + BM25 index ~40 GB; fits one well-specced node pair, replicated
Ingestion: 20k docs/day updates; embedding 120k chunks/day = trivial batch
Artefact size: container images + model weights 70B fp8 = ~70 GB per release;
  over a 100 Mbps allowlisted proxy = ~1.6 hours transfer; plan delta updates
Logs: 60k queries/day x 20 KB trace = 1.2 GB/day retained inside VPC
```

Small scale is the point: the hard problems are trust boundaries and update logistics, not throughput. Overbuilding distributed systems here fails security review and operations.

## API and schema

```text
POST /internal/v1/ask {question, user_token} -> {answer, citations[], confidence}
POST /internal/v1/ingest {source_system, doc_ref}        (customer-side connectors)
GET  /internal/v1/health  -> component states, model version, index freshness
Vendor channel: signed artefact bundle in; aggregated metrics bundle out
  (counts, latency histograms, error codes; no prompts, no document text)
```

```sql
documents(doc_id, source, version, acl_groups, content_hash, updated_at)
chunks(chunk_id, doc_id, text_ref, embedding_ref, acl_hash)
queries(query_id, user_id_hash, ts, latency_ms, cited_chunk_ids, feedback)
releases(version, artefact_hash, signature, applied_at, applied_by, rollback_ref)
audit_log(actor, action, object, ts)  -- customer-owned, append-only
```

User identity comes from customer IdP (OIDC/SAML); ACL groups from their directory drive retrieval filtering, evaluated inside the VPC.

## Diagram

```text
CUSTOMER VPC (no outbound except allowlisted update proxy):
  sources -> connectors -> chunk/embed/index (ACL pre-filter)
  user -> answer svc -> hybrid retrieval -> LLM on customer GPUs
       -> citation verification -> answer; traces stay inside
Update agent polls proxy -> signed bundle -> verify -> staged apply
  (air-gapped variant: same bundle on media, same verification)
```

## Architecture

Everything runs in customer subnets: ingestion connectors read source systems (SharePoint, file shares, ticketing) with customer-issued service accounts; chunk/embed/index pipeline; hybrid retrieval with ACL pre-filtering; LLM serving on customer GPUs; answer service with citation verification; admin console for customer operators. No component initiates outbound connections except the update agent, which polls an allowlisted vendor endpoint through the customer's proxy, downloads signed bundles (images, weights, config), verifies signatures and hashes, stages them, and waits for customer-approved apply window. Fully air-gapped variant: same bundle delivered on media, same verification, same apply flow.

Observability without exfiltration: dashboards and traces stay inside; a metrics exporter produces a signed, customer-reviewable bundle of aggregates (query counts, latency percentiles, error rates, feedback ratios, index freshness) that the customer approves for release, or an allowlisted push of the same aggregate schema. Support works from these aggregates plus customer-shared, redacted traces under ticket-specific approval; no standing vendor access, break-glass access is customer-granted, time-boxed, and audit-logged.

Security posture: images scanned and SBOM provided, non-root containers, secrets in customer KMS/HSM, encryption at rest with customer keys, network policies default-deny, penetration test scope agreed. Model weights are treated as code: signed, versioned, rollback retained. Prompt/config changes ship as config bundles with eval results attached, applied like releases.

Rollout: pilot department with labelled eval set from real questions, success criteria agreed (answer accuracy, citation correctness, refusal behaviour on out-of-scope), then staged expansion by department with ACL verification at each stage.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Full in-VPC deployment (recommended here) | Egress/data rules are hard constraints | Vendor ops burden, slower iteration |
| SaaS with private networking (PrivateLink-class) | Data can leave to vendor cloud region | Strict residency/egress regimes reject it |
| Customer cloud LLM + vendor app in VPC | Customer already has approved model endpoint | Model quality/roadmap outside vendor control |

## Scaling and failure handling

Scale by adding GPU replicas behind the answer service; index replicas for read load. Failure modes are operational: GPU node loss degrades to smaller model or queue with honest latency; index corruption rebuilds from document store; failed update auto-rolls back to previous signed release. Backup/restore is customer-run with vendor runbooks, tested in a game day before go-live. Capacity ceiling is explicit: if queries grow 10x, the conversation is about more GPUs, not architecture change.

## Deployment: AWS / GCP / Azure

| Layer | AWS (customer account) | GCP (customer project) | Azure (customer subscription) |
| --- | --- | --- | --- |
| Runtime | EKS in VPC | GKE private cluster | AKS private cluster |
| GPU | EC2 GPU nodes | GKE GPU node pools | AKS GPU node pools |
| Storage | S3 + RDS in VPC | GCS + Cloud SQL | Blob + Azure Postgres |
| Artefact channel | S3 via VPC endpoint/proxy | GCS via Private Service Connect | Blob via Private Endpoint |
| Keys/identity | KMS + IAM/IdP federation | Cloud KMS + IAM | Key Vault + Entra ID |

Same Helm bundle everywhere; cloud differences confined to storage/identity adapters.

## Traps

- Designing for SaaS observability and discovering traces contain the customer's documents.
- Update path that requires inbound access or unapproved egress; security review kills go-live.
- ACLs enforced in the UI instead of retrieval; the LLM cites documents the user cannot open.
- No rollback or eval gate for model/prompt bundles; a bad release is stuck for a month.
- Vendor standing access "for support"; one audit finding ends the deployment.

## Follow-ups, with answers

**Customer asks for a feature needing internet search.** Offer in-VPC alternatives: curated external corpus ingested through their proxy on a schedule, or a customer-approved search endpoint; never a quiet egress exception.

**Answer quality drops after monthly release.** Eval bundle attached to release should have caught it; roll back, compare citation accuracy and refusal rate on the pilot eval set, ship fix as config bundle if prompt-level.

**Security team demands full air-gap mid-contract.** Switch update agent to media-delivered bundles, metrics bundle becomes manual export; architecture unchanged because egress was never essential to operation.

**GPU budget cut: one GPU total.** Smaller quantised model plus stronger retrieval/reranking, queueing at peak, honest latency SLO renegotiation with eval evidence of quality impact.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: a small system until the GPU queue says otherwise

Tripling usage gives $180{,}000$ queries/day, peak $60$/s and roughly $2{,}400$ output tokens/s sustained, which moves generation from one or two H100-class GPUs to perhaps three to six once latency headroom and $N+1$ sparing are honest. A $6$M-document corpus yields $36$M chunks, about $36$ GB of int8 vectors and $120$ GB of BM25 index, still a node-pair problem rather than a distributed-search programme. Trace retention grows to $3.6$ GB/day inside the VPC, and the $70$ GB release bundle still needs about $1.6$ hours over a $100$ Mbps allowlisted proxy, so update logistics do not scale with usage at all. At $10\times$ — $600{,}000$ queries/day, $200$/s peak, $8{,}000$ output tokens/s, $20$M documents, $120$M chunks, $120$ GB of vectors and roughly $400$ GB of lexical index — the first break is organisational before it is technical: GPU procurement inside a bank, connector ACL fidelity across more source systems, and security review for every added component. Queueing delay, not retrieval, sets answer latency, and honest degradation to a smaller model or queued answers must be negotiated with eval evidence rather than discovered by employees.

$$T_{transfer} \approx \frac{Bundle_{GB} \times 8}{Link_{Mbps}} = \frac{70 \times 8}{0.1} \approx 5{,}600\ \mathrm{s}$$

Delta bundles that ship changed layers and prompt/config separately from weights cut this window; the formula is why a weekly config change must never ride inside a monthly weights release.

### Failure drill: a signed bundle fails eval after apply

Stage a monthly release whose citation accuracy drops eight points on the pilot eval set while latency improves, the tempting trade. Detection must occur before broad exposure: the update agent verifies signature and hashes, applies to a canary node group, and runs the labelled eval bundle; citation correctness below the agreed floor, refusal rate moving more than three points, or ACL canary hits above zero block promotion automatically. Customer operators, not the vendor, approve or reject the apply window, working from aggregates and redacted examples under ticket approval. Rollback restores the previous signed release, including prompt and config versions, while ingestion continues against the existing index so document freshness is not held hostage to a model dispute. If the fault is prompt-level, a small config bundle ships through the same verification path; if weights are implicated, the release is withdrawn and the next bundle carries a root-cause note security can review. The drill passes when rollback completes inside the maintenance window with no egress exception requested and no standing vendor access used.

### Rollout and ownership

Expand department by department after the pilot, re-verifying ACLs at each stage because each new source system brings its own group semantics. The vendor forward-deployed team owns bundle quality, eval design and runbooks; customer platform owners control network policy, keys and apply windows; customer security owns egress allowlists and break-glass approvals; department data owners own source quality and stale-document cleanup. Success gates are answer accuracy and citation correctness on refreshed labelled questions, revocation reflected within the agreed window, p95 answer start inside the negotiated SLO, and metrics bundles released without content leakage. Abort expansion if a connector cannot represent source ACLs faithfully, if GPU headroom falls below the $N+1$ commitment at peak, or if support repeatedly needs traces the customer cannot approve sharing. Air-gapped operation is rehearsed, not assumed: media-delivered bundles, manual metrics export and offline signature verification are exercised before go-live and after any update-agent change.

Supportability has a sensitivity of its own: every added connector, model variant and exception path multiplies what customer operators must run without vendor access. The bundle therefore ships with offline diagnostics that produce a reviewable summary, spare-part runbooks for GPU and index-node loss, and a strict cap on configuration surface. A feature that only vendor engineers can debug is, in this deployment model, a feature that cannot be supported.

### Sources

- [Sigstore Cosign signature verification](https://docs.sigstore.dev/cosign/verifying/verify/)
- [Helm documentation](https://helm.sh/docs/)

## Rubric

Trust boundary and egress design 30; update/rollback logistics 20; ACL-correct RAG inside VPC 20; observability without exfiltration 15; capacity realism 15.

## 60-90 second closing

"Everything that touches data runs inside the customer's VPC: connectors, index with ACL pre-filtering, self-hosted model on their GPUs, traces and audit logs under their keys. The only vendor channel is signed artefact bundles in and customer-approved aggregate metrics out, with rollback and eval gates on every release — the same flow works fully air-gapped. At a hypothetical 60k queries a day this is a trust and logistics design, not a scale design, and the pilot eval set with agreed accuracy and citation criteria is what earns expansion."
