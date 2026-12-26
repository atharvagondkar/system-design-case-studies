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

## Rubric

Trust/identity/bilateral model 25; async task protocol and state machine 25; budget/liability controls 20; injection boundary 15; evidence/disputes 15.

## 60-90 second closing

"Agent cards for discovery, bilateral agreements for trust, and an asynchronous signed task protocol: submit with budget cap and deadline, quote and accept before spending, artefacts as outputs, every message signed and hash-chained for disputes. Delegation chains attenuate budget and cap depth, partner input is treated as untrusted data, and human approval gates spend above thresholds. At a hypothetical 1M tasks a day throughput is trivial; identity, caps, and evidence are the design."
