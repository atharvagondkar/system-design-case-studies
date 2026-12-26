---
title: Design a Meeting & Organisational Knowledge Agent
group: AI System Design
order: 82
---

# Design a Meeting & Organisational Knowledge Agent

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A meeting and organisational-knowledge agent records/transcribes meetings, extracts decisions and action items, and answers questions across docs, chats and meetings — respecting permissions, retention and employee trust.

**Objective.** North-star: action-item capture recall 90% and knowledge questions answered with citations at 85% acceptance (hypothetical). Guardrails: permission-trimmed retrieval (users see only what they could open), recording consent visible, retention/deletion honoured across indexes.

## Clarifying questions (with the answers assumed)

- **Which sources and identity model?** Calendar/meetings, docs, chat, tickets; ACLs mirrored from source systems per user/group.
- **Recording consent and regions?** Opt-in per meeting with visible indicator; works-council/regional rules configured per country.
- **What is out of scope?** Performance evaluation of individuals — stated, enforced in product and policy.

## Capacity exhibit

Start from demand, not from a diagram for “Design a Meeting & Organisational Knowledge Agent”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Meetings | 38k/day recorded, avg 42 min (hypothetical) | 26.6k audio-hours/day |
| Knowledge corpus | 9.5M documents/messages indexed | ACL metadata per chunk |
| Questions | 210k/day, p95 answer under 6 s | Retrieval + generation with citations |
| Retention | Transcripts 180 days default, configurable | Legal hold overrides deletion |

## Diagram

```text
Calendar -> capture joins meeting (consent recorded) -> diarise
  -> transcribe -> extract decisions/actions/risks (timestamp-linked)
Docs/chats/transcripts -> chunk + ACL tags -> knowledge index
Question -> permission trimming BEFORE ranking -> cited answer
  (conflicts surfaced; weak retrieval -> 'no source found')
Admin: retention, legal hold, access audit
```

## Architecture

Components for “Design a Meeting & Organisational Knowledge Agent” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Capture joins meetings via calendar integration, diarises speakers, transcribes with domain vocabulary; consent state recorded per participant.
- Extraction pipeline identifies decisions, action items (owner, due date), risks and open questions, each linked to transcript timestamps; owners confirm/edit in one click.
- Knowledge index chunks docs/chats/transcripts with ACL tags; query-time permission trimming filters by requester's groups before ranking — never post-filter only.
- Answer service cites sources with freshness dates, surfaces conflicting sources instead of picking silently, and says 'no source found' when retrieval is weak.
- Admin console: retention policies, e-discovery/legal hold, audit of who accessed which transcript/answer sources.

## Data and model design

ACL synchronisation lag is the critical risk: group changes propagate within 15 min, and sensitive collections use query-time ACL checks against source. Speaker attribution errors corrupt action-item ownership, so low-confidence assignments ask for confirmation. Deduplication across doc versions prevents citing superseded policy; version and effective-date metadata ride with chunks. Employee data minimisation: private chats excluded by default, channels opt-in by owners.

## Evals, safety and observability

Offline: transcription WER by accent/language slice; action-item precision/recall on 600 annotated meetings; QA citation accuracy and permission tests (adversarial queries for restricted docs must return nothing). Online: answer acceptance, action-item completion rate, access-audit anomalies. Quarterly permission-penetration test with canary documents in restricted groups.

## Cost exhibit

Transcription+extraction ~$0.55/meeting x 38k = $20.9k/day; indexing/QA inference $6.8k/day. Value: 38k meetings x 6 attendees x 8 min saved on notes/follow-up = 30k hours/day theoretical — claim only measured adoption cohort savings in the business case, typically a fraction.

## Recommendation and phased rollout

**Recommendation.** Ship meeting capture plus permission-trimmed knowledge QA as one trust system. Phase 1: consent flows, transcription/diarisation, action-item extraction with owner confirmation in two departments. Phase 2: knowledge index with ACL bitmaps and canary permission tests; cited answers with conflict surfacing. Phase 3: org-wide rollout gated on citation accuracy, ACL test pass and retention/legal-hold drills. Individual performance scoring is excluded in product and policy, stated to employees plainly. Adoption is sequenced by department champions who validate action-item quality on their own meetings before wider invitations, because one visibly wrong assignment shared company-wide costs more trust than a month of quiet accuracy earns.

## Alternates — and when each wins

- Meeting notes only, no org-wide QA: wins on privacy simplicity; loses cross-meeting knowledge retrieval value.
- Enterprise search without meeting capture: wins where recording is culturally/legal blocked; loses decisions/action items that live only in conversation.

## Scaling and failure handling

Meeting peaks at hour boundaries: transcription fleet autoscales with queue smoothing, summaries within 10 min SLA. Index updates streaming for chats, batch for docs. Regional deployments for data residency; cross-region QA only where policy allows. Degradation: transcript first, extraction/QA catch up.

## Cloud deployment (AWS / GCP / Azure)

AWS: Transcribe, Bedrock, OpenSearch with document-level security, managed-knowledge-base-style connectors. GCP: Speech-to-Text, Agent Search (formerly Vertex AI Search) with ACLs, Workspace integration. Azure: Teams/Graph integration, Azure OpenAI, AI Search security trimming — often natural in M365 estates. Identity provider is the real platform decision.

## Traps that fail this case

- Post-filtering search results after ranking, leaking titles/snippets of restricted docs.
- Using meeting analytics for individual performance scoring after promising not to.
- Citing superseded document versions as current policy.
- Recording without clear consent state per participant and region.

## Interview follow-ups

**Employee asks about a restricted project they cannot access?** Retrieval returns nothing from it and answer does not confirm existence; canary tests verify.

**Action item assigned to wrong person?** Confidence-gated confirmation, easy reassignment, error feeds extraction eval set.

**Legal hold vs deletion request conflict?** Hold wins for scoped data, deletion proceeds elsewhere, both audited.

**How do you prove time saved?** Cohort comparison of meeting follow-up time and action-item completion, not vendor calculators.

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

Permission-trimmed retrieval and consent are the architecture; transcription and QA are features on top. Citation accuracy, action-item recall and zero ACL leakage decide whether employees trust it with real work.
