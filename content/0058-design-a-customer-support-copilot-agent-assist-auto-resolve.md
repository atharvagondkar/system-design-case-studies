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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: agent hours and QA sampling break before inference

At $3\times$ volume — 600k tickets/day — auto-resolve at the same mix handles about 156k tickets/day and humans still take 444k. Assisted handle time is $444\mathrm{k}\times 8$ minutes $\approx$ 59.1k agent-hours/day; a 30% AHT cut saves roughly 17.7k hours/day, about $212k/day at the hypothetical $12/hour loaded. Copilot traffic becomes 2.7M suggestion/summary calls/day and auto-resolve 780k calls/day. At $10\times$ (2M tickets/day) the same ratios give 520k auto-resolved, 1.48M human tickets and 197k agent-hours/day before any AHT saving:

$$H_{10\times}=1.48\mathrm{M}\times\frac{8}{60}\approx197\mathrm{k\ agent\!-\!hours/day},\quad \text{30\% saving}\approx \$710\mathrm{k/day}$$

Inference scales horizontally; people do not. The 3,000-agent baseline implies roughly 49 assisted tickets per agent per day already, so $3\times$ demand with flat headcount silently converts into queue wait, overtime and attrition unless auto-resolve share rises or intent mix shifts — and raising auto-resolve share by loosening confidence thresholds is precisely how wrong refunds happen. Second break is quality assurance: 2% sampling plus low-confidence review is about 9k reviews/day at $3\times$ and 30k/day at $10\times$, a QA organisation larger than many support teams. Sampling must become risk-stratified (all money actions above a value, all regulated intents, random tail for unbiased CSAT/reopen estimates) rather than uniform. Third, the 400k-chunk knowledge base does not grow with tickets, but its error blast radius does: one stale refund SOP retrieved into 2.7M daily suggestions manufactures consistent, cited, wrong answers at a rate no agent workforce can out-edit. Knowledge freshness SLAs therefore tighten with scale, and suggestion latency under 2 s gets harder as retrieval and LLM pools contend during sale-day surges that correlate exactly with ticket spikes.

### Failure drill: stale SOP auto-refunds a discontinued plan

Scenario: a pricing change retires a plan, but the old SOP still authorises full refunds; the bot, correctly citing the retrieved passage, refunds customers who should receive pro-rated amounts, and agents accept the same cited draft. Detection: refund-action rate for that intent up more than 50% week over week, average refund value drifting from finance's expected distribution, QA sample flagging citation-to-policy-version mismatch, and reopen/complaint tags mentioning the plan name. Thresholds are per intent, because blended metrics hide a single broken intent inside 200k daily tickets. Containment: Support Operations kills that intent from the auto-resolve allowlist within the hour (bot hands off with summary), Knowledge Management marks the SOP superseded so retrieval stops serving it, and the copilot switches to a banner warning agents on affected tickets. Rollback here is content rollback — restore the prior knowledge version and prompt/policy bundle together, since they were released together — followed by a lookback query over the action audit log to list every affected refund for finance-approved remediation; customers are not clawed back silently. Pass criteria: time from first anomalous refund to allowlist kill under 4 hours in the drill, 100% of affected actions enumerated from audit records, zero further auto-refunds on the intent after the kill, and a regression eval case added so the retired-plan scenario is tested on every knowledge release.

### Rollout and operating plan

Phase 1 (copilot only, two queues, 300 agents): Agent Experience owns desktop integration and latency, Knowledge team owns citation quality; gate is suggestion acceptance above 50% with edit distance falling, because a copilot agents ignore cannot later be trusted to auto-resolve. Phase 2 (auto-resolve three highest-volume routine intents, confidence-gated): Support Operations owns allowlist and thresholds, Finance owns refund caps; abort an intent if 7-day reopen rate exceeds the human baseline or CSAT trails by more than 3 points. Phase 3 (expand intents and languages, incident-mode macros): Quality team owns stratified QA and the content-gap backlog mined from rejections. Phase 4 (voice transcripts, proactive status answers during outages): only with sentiment-based handoff proven, since high-emotion contacts are where automation does reputational damage. Weekly operating review tracks AHT, acceptance, reopen, CSAT by mode and intent, and knowledge-staleness age; the explicit anti-goal, stated in the review charter, is containment without resolution.

### Sources

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [W3C Web Accessibility Initiative, WCAG standards and guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)

## Rubric

Two-mode architecture 25; AHT/deflection economics 20; grounding/citations/knowledge quality 20; handoff and action safety 20; quality measurement 15.

## 60-90 second closing

"One grounded brain, two surfaces: copilot drafts with citations inside the agent desktop, nothing auto-sent, acceptance and edit diffs measured; auto-resolve bot only for allowlisted intents above per-intent confidence thresholds, with deterministic confirmation for money actions and warm handoff carrying summary and actions taken. At a hypothetical 200k tickets a day, a 30% AHT cut plus 52k auto-resolved routine tickets is the prize, guarded by reopen rate and CSAT so containment never masquerades as resolution."
