---
title: Design a Sales / CRM Copilot
group: AI System Design
order: 59
---
# Design a Sales / CRM Copilot

> Hypothetical teaching numbers for case 59; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a copilot for sales reps inside the CRM: account research, call preparation and summaries, follow-up drafts, pipeline risk signals, forecast assistance. Objective: rep time on admin/research down 40%, CRM data completeness up, forecast accuracy improved without reps gaming the system. Constraints: CRM data is incomplete and stale; emails/calls contain sensitive customer information; reps will not use tools that feel like surveillance; generated outreach must not spam or misrepresent.

## Clarifying questions, with assumed answers

- Scale? Assume 2,000 reps, 200k accounts, 20k calls/day recorded with consent, 100k emails/day.
- CRM? Assume Salesforce-class CRM as system of record; copilot reads/writes via APIs with rep permissions.
- Data sources? CRM, email/calendar (opt-in), call recordings, product usage, public web/company data.
- Success metric? Admin time saved, meeting-to-opportunity conversion, forecast error, CRM field completeness.

## Capacity maths

```text
Calls: 20k/day x 30 min = 10k hours audio/day; transcription at 20x realtime
  = 500 GPU/CPU-hours/day batch, streaming summaries for live assist subset
Summaries/drafts: 20k call summaries + 50k email drafts/day = 70k LLM calls
  context per call summary: transcript 6k tokens -> 120M in tokens/day
Account research: 10k briefs/day x retrieval over CRM+web (8k context)
Pipeline signals: nightly scoring of 50k open opportunities, trivial compute,
  hard part is label quality (won/lost reasons)
Storage: transcripts 20k x 40 KB = 800 MB/day; recordings retained per consent
Time saving: 2,000 reps x 1.5 hr admin/day x 40% = 1,200 hrs/day
  (hypothetical value at $60/hr loaded = $72k/day)
```

Transcription and summarisation are batch economics; trust and CRM write-back quality decide adoption.

## API and schema

```text
POST /v1/copilot/account-brief {account_id, rep_id} -> brief with citations
POST /v1/copilot/call-summary {call_id} -> summary, action_items[], crm_updates_proposed[]
POST /v1/copilot/draft-email {opportunity_id, purpose, tone} -> draft (rep sends)
GET  /v1/copilot/pipeline-risks?rep_id= -> at-risk opps with reasons
POST /v1/copilot/crm-updates/{id}/apply {accepted_fields[]}  -- rep-approved writes
```

```sql
accounts(account_id, name, owner_rep, segment, last_activity_at, health_score)
opportunities(opp_id, account_id, stage, amount, close_date, risk_score, risk_reasons JSONB)
call_summaries(call_id, opp_id, summary_ref, action_items JSONB, consent_state)
proposed_updates(update_id, rep_id, entity, field, old_value, new_value, source_ref, state)
copilot_usage(rep_id, feature, accepted, edited, ts)
```

CRM writes are proposed, never silent: rep approves field changes extracted from calls/emails, with source quote attached.

## Architecture

Data layer syncs CRM objects, email/calendar metadata and content (rep opt-in, customer consent rules), call recordings/transcripts, product-usage signals, and licensed company data into a permission-scoped index: a rep's copilot sees only accounts they can access in CRM, enforced at retrieval. Entity resolution links emails/calls to accounts/opportunities with confidence; uncertain links ask the rep.

Features: pre-call brief (account history, open opps, recent emails/calls, usage signals, news) with citations to sources; live/post-call summary with action items and proposed CRM updates; follow-up email drafts grounded in call content, rep edits and sends from own mailbox; pipeline risk model combining stage age, activity recency, stakeholder engagement, usage trend, and call sentiment, with reason codes reps can dispute; forecast roll-up showing rep commit versus model estimate with variance explanation for managers.

Adoption design: copilot embedded where reps work (CRM sidebar, email client, calendar), one-click accept/edit, visible time saved, no manager surveillance views of individual prompt activity; aggregate adoption/quality metrics only. Outreach guardrails: no auto-send, suppression lists honoured, claims about product capabilities grounded in approved content library, personalisation from real account data not fabricated familiarity.

Quality: summary accuracy sampled by reps/managers, CRM completeness before/after, forecast error by segment, draft acceptance/edit rate; model/prompt canary by rep cohort.

## Diagram

```text
[CRM: system of record] --sync, rep permissions--> [Permission-scoped index]
[Email/calendar opt-in] -------------------------->        ^
[Calls + consent] -> [Transcription] -> [Summaries]        |
[Product usage + company data] ----------------------------+
                                                           |
[Rep in CRM/email/calendar] -> [Copilot: briefs with citations,
                                follow-up drafts (rep sends),
                                pipeline risk + reason codes]
                                                           |
                          [Proposed CRM updates + source quote]
                                                           |
                                          rep approves --> [CRM write]
[Managers] <- aggregate adoption/forecast variance only (no prompt view)
```

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Embedded copilot, proposed CRM writes (recommended) | Adoption, data quality, trust | CRM too customised to integrate |
| Standalone AI sales tool | Fast pilot | Another tab, data silo, permissions drift |
| Fully autonomous SDR agent | High-volume outbound, low ACV | Enterprise trust, spam/misrepresentation risk |

## Scaling and failure handling

Batch transcription/summarisation queues with priority for same-day calls; brief generation cached per account with invalidation on new activity. CRM API rate limits respected via sync layer and bulk APIs; copilot degrades to read-only briefs if write APIs fail. Recording consent by region enforced before transcription; deletion propagates to transcripts/index.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Services | ECS/EKS | GKE/Cloud Run | AKS/Container Apps |
| Transcription | Transcribe/self-hosted Whisper GPU | Speech-to-Text/self-hosted | Azure Speech/self-hosted |
| LLM/retrieval | Bedrock + OpenSearch | Vertex AI + Vector Search | Azure OpenAI + AI Search |
| CRM integration | Salesforce APIs via AppFlow/custom | Salesforce APIs custom | Salesforce/Dynamics APIs custom |

CRM remains system of record; copilot index is a derived, rebuildable view.

API check: CRM reads/writes go through Salesforce's versioned REST API resources, so pin an API version and track its release cycle rather than coding to an unversioned endpoint (Salesforce Developers, https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-resources.html).

## Traps

- Silent CRM writes from call extraction; wrong close dates poison forecast and trust.
- Surveillance framing: managers reading rep prompts kills adoption instantly.
- Briefs citing web data without source/date; rep quotes stale funding news to customer.
- Auto-sent outreach with fabricated personalisation.
- Permissions by index copy drifting from CRM sharing rules.

## Follow-ups, with answers

**Reps ignore pipeline risk flags.** Reason codes must be specific and disputable; measure flag precision against outcomes, tune thresholds per segment, show reps cases where flag helped.

**Call summary invents a commitment.** Grounded extraction with source quotes for action items; low-confidence items marked; QA sampling and eval set from corrected summaries.

**Forecast model and reps disagree.** Present both with variance drivers; manager review focuses on evidence (activity, stakeholders, usage), not forcing model number.

**Customer asks for call data deletion.** Consent/deletion workflow removes recording, transcript, index entries, and derived summaries, with audit confirmation.

## Rubric

Adoption/trust design 25; permission-scoped data layer 20; proposed-write CRM quality 20; capacity/time-saving maths 15; forecast/risk explainability 20.

## 60-90 second closing

"Embedded where reps work, permission-scoped to their CRM access, proposing rather than silently writing CRM updates with source quotes attached. Briefs cite sources, summaries extract action items with evidence, drafts are rep-sent, and pipeline risk flags carry disputable reason codes. At a hypothetical 2,000 reps, saving 40% of 1.5 admin hours a day is the headline, but adoption depends on the anti-surveillance stance: aggregate metrics for managers, individual control for reps."
