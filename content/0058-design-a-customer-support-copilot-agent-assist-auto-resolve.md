---
title: Design a Customer Support Copilot (Agent Assist + Auto-Resolve)
group: AI System Design
order: 58
---
# Design a Customer Support Copilot (Agent Assist + Auto-Resolve)

> Hypothetical teaching numbers for case 58; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design support AI with two modes: copilot assisting human agents (suggested replies, summaries, next actions) and auto-resolve bot handling routine tickets end to end. Objective: average handle time down 30% on assisted tickets, auto-resolve 40% of routine volume at CSAT parity, no wrong refunds/cancellations. Constraints: knowledge base is messy and partly outdated; agents distrust tools that waste their time; some intents are regulated or high-emotion; every automated action must be auditable and reversible where possible.

## Clarifying questions, with assumed answers

- Volume/mix? Assume 200k tickets/day across chat/email/voice transcripts, top 15 intents = 65%.
- Agent count? Assume 3,000 agents, AHT 8 minutes baseline.
- Actions? Order lookup, refund within policy, address change, subscription cancel, password reset guidance.
- Knowledge sources? Help centre, internal SOPs, product docs, past resolved tickets.

## Capacity maths

```text
Tickets: 200k/day; auto-resolve target 40% of routine (65% of volume)
  = ~52k auto-resolved/day; assisted human tickets ~148k/day
Agent time: 148k x 8 min = 19.7k agent-hours/day; 30% AHT cut saves
  ~5.9k hours/day (hypothetical loaded $12/hr = $71k/day)
Copilot calls: per human ticket ~6 suggestions/summaries = 900k LLM calls/day
  latency budget: suggestion <2 s or agents ignore it
Auto-resolve calls: 52k x 5 turns = 260k calls/day
Knowledge: 50k articles/SOPs -> 400k chunks; retrieval top-8 per turn
Review: QA sample 2% auto-resolved + all low-confidence = ~3k reviews/day
```

Suggestion latency and acceptance rate decide copilot value; a brilliant suggestion after the agent already typed the reply is worth zero.

## API and schema

```text
POST /v1/copilot/suggest {ticket_id, conversation, agent_id}
  -> {draft_reply, citations[], suggested_actions[], confidence}
POST /v1/copilot/summarise {ticket_id} -> summary, intent, sentiment, entities
POST /v1/autoresolve/sessions {customer_id, channel} -> bot conversation
POST /v1/actions/execute {action, ticket_id, actor: bot|agent, idempotency_key}
POST /v1/feedback {suggestion_id, accepted|edited|rejected, edit_diff_ref}
```

```sql
tickets(ticket_id, customer_id, channel, intent, status, assignee, csat, created_at)
suggestions(suggestion_id, ticket_id, draft_ref, citations JSONB, confidence, outcome)
actions(action_id, ticket_id, type, payload JSONB, actor, state, reversible_until)
knowledge_docs(doc_id, source, version, updated_at, acl, quality_score)
qa_reviews(ticket_id, reviewer, verdict, failure_category, ts)
```

Accept/edit/reject with edit diff is the training signal that tells you whether the copilot helps or annoys.

## Architecture

Shared brain, two surfaces. Knowledge layer: ingestion of help centre/SOPs with versioning, freshness, and quality scores; stale/conflicting articles flagged to content owners; retrieval hybrid with citations. Ticket understanding: intent classification, entity extraction, sentiment, customer context (orders, subscription, prior tickets) fetched via scoped tools. Copilot surface inside agent desktop: real-time draft replies grounded in retrieved passages, one-click actions (refund within policy pre-filled), conversation summary for transfers, translation. Agents edit before sending; nothing auto-sends in copilot mode.

Auto-resolve surface: bot handles allowlisted intents with confidence thresholds per intent; deterministic flows for identity verification and money actions with confirmation; LLM for understanding and phrasing. Handoff to human on low confidence, negative sentiment, regulated topic, or customer request — with summary, intent, actions already taken, and suggested next step so the customer never repeats. Routing decides bot versus human at ticket creation by intent, customer tier, and predicted complexity; VIP/complex go straight to humans with copilot.

Quality system: QA sampling of auto-resolved and assisted tickets, CSAT by mode/intent, containment with resolution verification (ticket reopened within 7 days counts as failure), suggestion acceptance and edit-distance tracking. Knowledge gaps mined from low-confidence and rejected suggestions into content backlog. Model/prompt releases canary by ticket percentage with AHT/CSAT/accuracy gates.

## Diagram

```text
[Customer chat/email/voice] -> [Router: intent, tier, complexity]
                                   |                     |
                    routine+confident               complex/VIP/regulated
                                   v                     v
                          [Auto-resolve bot]      [Human agent desktop]
                          allowlisted intents     [Copilot: cited drafts,
                          confirm money actions    summaries, 1-click actions]
                                   |                     |
                                   +-- warm handoff -----+
                                       summary + actions taken
[Knowledge: help/SOPs, versioned] -> [Hybrid retrieval + citations]
[Scoped tools: orders, refunds]  -> [Action API: audited, reversible]
[QA: reopen<=7d, CSAT, edit diffs] -> [Content/model fix backlog]
```

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Shared brain, copilot + auto-resolve (recommended) | Scale, mixed complexity | Tiny volume: help centre search enough |
| Bot only, no copilot | Routine volume dominates | Complex tickets get worse, agents unsupported |
| Copilot only, no auto-resolve | Trust/regulation blocks automation | Deflection economics left on table |

## Scaling and failure handling

Stateless services; retrieval and LLM pools scale by tickets/s; peak sale/holiday surge pre-provisioned with bot capacity first. Knowledge retrieval outage: copilot shows no suggestion rather than ungrounded draft; auto-resolve hands off. Action API failure: ticket notes action pending, agent/bot does not promise completion. Incident mode: status-page intent with approved macro, auto-resolve restricted to status answers.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Services | ECS/EKS | GKE/Cloud Run | AKS/Container Apps |
| LLM | Bedrock | Vertex AI/Gemini | Azure OpenAI |
| Knowledge search | OpenSearch/Bedrock Managed Knowledge Base | Vertex AI Search | Azure AI Search |
| Contact centre | Amazon Connect integration | Partner CCaaS integration | Dynamics/partner CCaaS |

Integrate with existing agent desktop/CRM via APIs; replacing the desktop is a separate programme.

Service check: the knowledge-search row avoids Amazon Kendra for new builds because AWS closed it to new customers in July 2026 and recommends Amazon Bedrock Managed Knowledge Base instead (AWS docs, https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html).

## Traps

- Auto-resolve measured by containment while reopen rate climbs.
- Suggestions without citations from stale SOPs; agents learn to distrust everything.
- Bot handling regulated/high-emotion intents because intent classifier said routine.
- Handoff without summary; customer repeats, CSAT tanks.
- No edit-diff feedback loop; copilot quality cannot improve systematically.

## Follow-ups, with answers

**Agents accept only 20% of suggestions.** Analyse edit diffs and latency: usually tone, missing customer context, or slow suggestions. Fix retrieval/context and speed before model swap; involve agents in rubric design.

**Auto-resolve CSAT drops on one intent.** Lower that intent's confidence threshold or remove from allowlist, QA-review failures, check knowledge freshness for that topic.

**Wrong refund issued by bot.** Action audit shows policy check and confirmation; reverse if possible, tighten refund cap/confirmation for bot, add eval cases from the incident.

**Knowledge base contradicts itself.** Source-rank and freshness in retrieval, conflict flagging to owners, copilot cites the authoritative SOP; content governance is part of the system.

## Rubric

Two-mode architecture 25; AHT/deflection economics 20; grounding/citations/knowledge quality 20; handoff and action safety 20; quality measurement 15.

## 60-90 second closing

"One grounded brain, two surfaces: copilot drafts with citations inside the agent desktop, nothing auto-sent, acceptance and edit diffs measured; auto-resolve bot only for allowlisted intents above per-intent confidence thresholds, with deterministic confirmation for money actions and warm handoff carrying summary and actions taken. At a hypothetical 200k tickets a day, a 30% AHT cut plus 52k auto-resolved routine tickets is the prize, guarded by reopen rate and CSAT so containment never masquerades as resolution."
