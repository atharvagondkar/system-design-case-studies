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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: the hour boundary is the real peak

The exhibit's 38k recorded meetings/day at 42 minutes average is 26.6k audio-hours/day, costing about \$20.9k/day for transcription and extraction plus \$6.8k/day for indexing and QA. Scaling the organisation linearly:

$$H_{\mathrm{day}} = M_{\mathrm{meetings}} \times 0.7\ \mathrm{h}, \qquad C_{\mathrm{day}} \approx M \times \$0.55 + C_{\mathrm{QA}}$$

At $3\times$ that is 114k meetings, 79.8k audio-hours and roughly \$83k/day all-in; at $10\times$, 380k meetings, 266k audio-hours and about \$277k/day, with questions rising from 210k/day to 630k and then 2.1M/day. Storage follows retention: 180 days of transcripts at $10\times$ means the corpus churns through the equivalent of the entire 9.5M-document index many times over, so deletion and legal-hold machinery, not disk, is the cost centre.

Averages hide the break point. Meetings start on the hour and half-hour, so capture-join and diarisation demand arrives as a synchronised spike several times the daily mean; at $3\times$ the transcription fleet can autoscale, but calendar-bot join capacity per tenant and per-region media quotas throttle first, and summaries miss the 10-minute SLA precisely when executives are watching. The deeper break is permission freshness. ACL synchronisation within 15 minutes is a promise that gets harder as group churn grows: at $10\times$ headcount, reorganisations move thousands of people between groups in a day, and every minute of propagation lag is a window where a departed project member can still retrieve restricted summaries. Corpus growth compounds it — 28.5M documents at $3\times$, 95M at $10\times$ if sources scale with headcount — and near-duplicate versions of the same policy multiply, so citation quality degrades unless version/effective-date deduplication keeps pace. In short: compute scales, consent and ACL correctness are what actually ration growth.

### Failure drill: a reorganised team keeps access it should have lost

Scenario: a confidential project team is dissolved on Friday; group removal propagates to chat but not to the meeting-transcript index, and on Monday an ex-member asks the agent for the project's decision summary and gets a cited answer. Detection: canary documents planted in restricted groups are queried every 15 minutes by synthetic users who must receive nothing; ACL propagation lag p99 alerts above 15 minutes; access-audit anomaly detection flags retrievals by users whose group membership changed within 24 hours. Response: immediately disable QA over the affected collection (transcription and action items for current meetings continue), purge and re-index the collection's chunks with corrected ACL tags, and audit every answer served from it since the reorganisation. Degradation is deliberately asymmetric — losing cited answers for a day is acceptable, leaking one restricted summary is not. Pass criteria: canary or lag alert fires before any real user query in the drill, collection QA is dark within 30 minutes, the audit enumerates every exposed answer with recipients, and re-enablement requires a clean canary run plus sign-off from the data-protection owner.

### Rollout and operating plan

Phase 1 (two departments, capture plus extraction): workplace-technology owner runs consent flows and diarisation; department champions validate action-item quality on their own meetings. Gate: action-item recall at or above 90% on the annotated set, WER within tolerance on every accent/language slice, zero recording without visible consent state. Phase 2 (knowledge QA with ACL bitmaps): identity-platform owner is accountable for propagation lag, security owner for canary penetration tests; gate is zero leakage across adversarial permission queries and citation acceptance at or above 85%. Abort: any confirmed permission leak, or works-council/regional consent non-compliance, pauses expansion regardless of adoption numbers. Phase 3 (org-wide, region by region): each region repeats retention and legal-hold drills before launch; the people team co-owns the standing commitment that meeting analytics are never used for individual performance scoring, audited quarterly. Success is measured by cohort follow-up time and action-item completion, never by theoretical hours-saved arithmetic.

### Sources

- [OpenSearch, Document-level security](https://docs.opensearch.org/latest/security/access-control/document-level-security/)
- [Microsoft, Microsoft Graph overview (calendar, groups and permissions)](https://learn.microsoft.com/en-us/graph/overview)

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
