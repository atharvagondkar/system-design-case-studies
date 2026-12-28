---
title: Design Agent-to-Agent (A2A) Interoperability Between Organisations
group: AI System Design
order: 49
---
# Design Agent-to-Agent (A2A) Interoperability Between Organisations

> Hypothetical teaching numbers for case 49; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design interoperability so one company's agent can delegate tasks to another company's agent (buyer agent to supplier agent, travel agent to airline agent) with identity, authorisation, payment/budget limits, and dispute evidence. Objective: tasks complete across organisational boundaries without sharing internal data or credentials; either side can audit what was agreed; abuse and runaway delegation are contained. Constraints: no shared identity provider; agents are non-deterministic, so contracts must be about outcomes and artefacts, not internal steps; liability for wrong actions must be assignable.

## Clarifying questions, with assumed answers

- Use case scope? Assume procurement/travel-style delegation: quote, book, confirm, status, cancel.
- Scale? Assume 10k partner organisations, 1M cross-org tasks/day, avg task 5 messages.
- Trust model? Bilateral agreements plus a directory; no global anonymous agent access.
- Money movement? Assume existing payment rails; agents authorise within caps, settlement outside protocol.

## Capacity maths

```text
Tasks: 1M/day, 5 msgs/task = 5M messages/day (~60/s avg, 600/s peak)
  throughput trivial; latency and trust dominate
Task duration: minutes to days (human approval on either side)
  -> asynchronous task state machine, webhooks/polling, no held connections
Evidence: signed message log per task ~50 KB -> 50 GB/day, retain per contract
Discovery: 10k orgs x agent cards; directory queries cacheable, low volume
Budget exposure: per-task cap e.g. $500; aggregate in-flight caps per partner
  to bound loss if a partner agent misbehaves
```

Asynchrony and signed evidence are the core: cross-org tasks outlive connections and end in disputes often enough that the log is a product feature.

## API and schema

```text
GET  /.well-known/agent-card.json   -> {org, agent_id, capabilities[], endpoints,
                                        auth_methods, public_keys, terms_url}
POST /a2a/tasks {capability, input, budget_cap, deadline, idempotency_key,
                 delegation_chain[], callback_url} -> {task_id, state}
GET  /a2a/tasks/{id}                -> state, artefacts[], cost, messages[]
POST /a2a/tasks/{id}/messages {type: input|accept|reject|cancel, payload, signature}
POST /a2a/tasks/{id}/approve        -- human approval on delegating side
```

```sql
partners(org_id, agent_id, public_keys, agreement_ref, trust_tier, caps JSONB)
tasks(task_id, delegator_org, executor_org, capability, state, budget_cap,
      spent, deadline, idempotency_key, created_at)
task_messages(task_id, seq, sender_org, type, payload_hash, signature, ts)
artefacts(task_id, artefact_id, type, uri, content_hash, produced_by)
```

Every message is signed by the sending organisation's key; payload hashes chain to previous message so the transcript is tamper-evident.

## Diagram

```text
Org A agent -> directory (verified agent cards) -> Org B agent
Bilateral agreement first: capabilities, budget caps, keys, terms
Task: submit (cap, deadline, idempotency) -> quote -> accept
  -> working / input-required -> artefacts (signed, hash-chained log)
mTLS + message signatures + scoped OAuth; internals never exposed
```

Spec check (2026-12-26): A2A v1.0.0 is the latest released specification, Agent Card at `/.well-known/agent-card.json`; verify current docs at https://a2a-protocol.org/v1.0.0/specification before pinning task states or bindings.

## Architecture

Discovery via agent cards published by each organisation and indexed in a directory with verification of domain ownership; cards declare capabilities with input/output schemas, pricing hints, and terms. Before first task, partners establish a bilateral agreement (legal plus technical): allowed capabilities, budget caps, data-handling terms, liability, key exchange. Technically this is mutual TLS plus message signatures and OAuth client credentials scoped per capability.

Task protocol is a state machine: submitted, working, input-required, completed, failed, cancelled, with artefacts as outputs. Delegating agent sends task with budget cap and deadline; executor may ask clarifying input, propose a quote requiring acceptance before spending, then execute internally however it likes — internal tools, models, and data are never exposed. Streaming updates via webhook with signed payloads, polling as fallback. Delegation chains: if executor sub-delegates, chain is appended with attenuated budget/deadline (never increased), and depth capped (for example 3) to prevent loops and accountability dilution.

Policy enforcement on both sides: delegator checks capability, budget, partner trust tier, and requires human approval above thresholds; executor checks caller authorisation, input validation, rate limits, and its own spend caps. Prompt-injection boundary: task input from another org is untrusted data; executor agents must not follow instructions in it beyond the declared capability schema. Reputation: completion rate, dispute rate, latency per partner feed trust tiers that raise or lower caps.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Bilateral agreements + signed async tasks (recommended) | Money/liability involved, known partners | Open consumer marketplace needing instant onboarding |
| Central platform mediating all tasks | Discovery, payments, dispute handling in one place | Platform takes margin/control; data concentration |
| Direct API integration per partner (no agents) | Stable, high-volume, deterministic flows | Long-tail partners, flexible natural-language tasks |

## Scaling and failure handling

Stateless gateways per org; task state in replicated store; webhook delivery with retries and dead-letter, polling reconciles. Partner outage: tasks time out at deadline, budget holds released, delegator may re-delegate to alternate partner with new idempotency key. Key compromise: revocation list in directory, short-lived credentials, caps bound exposure. Disputes resolved from signed transcript plus artefacts; protocol defines evidence format in advance.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Gateway | ALB + ECS/EKS, ACM certs | Cloud Load Balancing + GKE | Front Door + AKS |
| Keys/signing | KMS + ACM Private CA | Cloud KMS + Certificate Authority Service | Key Vault Managed HSM |
| Task store | RDS/DynamoDB + S3 artefacts | Cloud SQL/Firestore + GCS | Azure Postgres/Cosmos + Blob |
| Directory | Route 53 + signed cards in S3/CloudFront | Cloud DNS + GCS | Azure DNS + Blob |

Each org runs its side in its own cloud; interoperability is protocol and signatures, not shared infrastructure.

## Traps

- Synchronous request/response for tasks that need human approval on the other side.
- Budget caps enforced only by the delegator's prompt, not by executor-side checks and holds.
- Treating partner task input as trusted instructions inside the executor agent.
- No idempotency: retried booking creates two bookings.
- Unsigned transcripts; first dispute becomes word against word.

## Follow-ups, with answers

**Executor agent quotes $480, then final cost $900.** Quote-accept step binds price or cap; overage requires new acceptance or executor absorbs per agreement; signed quote is evidence.

**Delegation loop: A delegates to B who delegates back to A.** Chain inspection rejects cycles and depth beyond cap; budget attenuation makes loops economically pointless.

**Partner's agent is compromised and spams tasks.** Per-partner rate limits and aggregate caps contain it; trust tier drops, keys revoked via directory, in-flight tasks frozen for review.

**Regulator asks who authorised a purchase.** Transcript shows delegating org, human approval record above threshold, budget cap, and signed acceptance; accountability is assignable.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: messages stay cheap, trust and exposure do not

Tripling volume gives 3M tasks/day and 15M signed messages/day — about 180/s average and 1,800/s peak — with evidence storage rising from 50 GB/day to 150 GB/day. At $10\times$ it is 10M tasks, 50M messages, roughly 600/s average and 6,000/s peak, and 500 GB/day of signed transcripts before artefact storage. None of that stresses a gateway. The binding constraints are exposure and relationships. If an average task stays open one hour, in-flight tasks follow Little's law:

$$L = \lambda W = \frac{1{,}000{,}000}{86{,}400}\ \text{tasks/s} \times 3{,}600\ \text{s} \approx 41{,}700\ \text{open tasks},$$

so at the illustrative $500 per-task cap the theoretical in-flight exposure is already near $21M if every task spent to its cap; at $3\times$ that ceiling is about $63M and at $10\times$ roughly $208M. Real spend will sit far below cap, but aggregate per-partner caps, not per-task caps, are what keep a misbehaving partner from converting that ceiling into loss. Relationships break earlier still: 10k organisations cannot hold pairwise bilateral agreements with everyone — that is on the order of 50M pairs — so growth forces tiered trust, standard-form agreements for low caps, and directory-verified identity doing work that contracts did at small scale. Human approval is the third wall: if 5% of tasks need a person on one side, that is 50,000 approvals/day today and 500,000/day at $10\times$, so approval thresholds must rise with partner track record or the protocol's latency becomes human latency. Dispute volume scales linearly too; even a 0.1% dispute rate means 10,000 evidence reviews/day at $10\times$, requiring automated transcript verification rather than manual reading.

### Failure drill: partner key compromise with in-flight bookings

Twice a year, simulate a supplier partner's signing key leaking: from a test partner identity, submit validly signed tasks at ten times its normal rate, each just under the $500 cap, while genuine tasks from that partner are mid-flight. Detection metrics: per-partner task rate and aggregate committed spend against its caps, signature-valid but behaviourally anomalous patterns (new capabilities, unusual hours, quote-to-accept ratios collapsing), and directory revocation propagation time. Alert thresholds: committed spend above 70% of the partner's aggregate cap within one hour, or task rate above $3\times$ its 28-day baseline. Response: freeze new tasks from that partner, let already-accepted tasks complete only where cancellation would cost more than completion, revoke the key in the directory, and require out-of-band re-keying under the bilateral agreement. Rollback here means unwinding: holds released, unaccepted quotes voided, accepted bookings listed from the signed transcript for the partner to honour or dispute. Pass criteria: freeze effective within 15 minutes of threshold breach, zero tasks accepted after revocation timestamp, exposure from the simulated burst bounded by the aggregate cap, and a complete evidence pack generated for every affected task without manual log archaeology.

### Rollout and operating plan

Phase 0 (partnerships lead plus protocol engineering): five design partners, quote-only capabilities, no spend. Phase 1 (risk owner): book/confirm with low per-task and aggregate caps, human approval above a small threshold, daily reconciliation against payment rails. Phase 2 (trust and safety owner): standard-form agreements and trust tiers so onboarding drops from weeks to days for low-cap partners, reputation signals feeding cap changes automatically. Phase 3: sub-delegation enabled, depth-capped, only for partners with clean dispute history. Named owners: protocol on-call for gateway and directory, partner manager per strategic relationship, risk owner for caps and freezes, legal owner for agreement templates. Success gates: task completion rate above 95% excluding partner-declared failures, dispute rate below 0.1%, webhook delivery p95 under one minute with polling reconciliation catching the rest, and zero spend above cap in reconciliation. Abort criteria: any cap breach, signature verification bypass, or dispute evidence found incomplete — each pauses new partner onboarding and cap increases until root-caused.

### Sources

- [Agent2Agent (A2A) Protocol specification v1.0.0](https://a2a-protocol.org/v1.0.0/specification)
- [RFC 9421, HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421)

## Rubric

Trust/identity/bilateral model 25; async task protocol and state machine 25; budget/liability controls 20; injection boundary 15; evidence/disputes 15.

## 60-90 second closing

"Agent cards for discovery, bilateral agreements for trust, and an asynchronous signed task protocol: submit with budget cap and deadline, quote and accept before spending, artefacts as outputs, every message signed and hash-chained for disputes. Delegation chains attenuate budget and cap depth, partner input is treated as untrusted data, and human approval gates spend above thresholds. At a hypothetical 1M tasks a day throughput is trivial; identity, caps, and evidence are the design."
