---
title: Design Regulated Healthcare AI (Clinical Documentation & Triage Support)
group: AI System Design
order: 64
---

# Design Regulated Healthcare AI (Clinical Documentation & Triage Support)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A hospital group wants ambient clinical documentation (visit audio to structured note) plus triage support that flags red-flag symptoms for nurses. Clinicians keep final authority; the system must fit EHR workflow, PHI rules and medico-legal audit.

**Objective.** North-star: clinician documentation time per visit down 40% (hypothetical baseline 11 min to 6.5 min). Guardrails: note factual-error rate under 1% of statements on audit, red-flag recall >=0.98, zero PHI leaving the approved boundary.

## Clarifying questions (with the answers assumed)

- **Which specialties and visit types first?** Primary care and urgent care, where notes are templated; exclude psychiatry initially due to sensitivity and note style.
- **Who signs the note?** The treating clinician, always; the AI drafts, highlights uncertain spans, never auto-files.
- **What latency matters?** Draft ready within 60 s of visit end; triage flags within 5 s during intake.

## Capacity exhibit

Start from demand, not from a diagram for “Design Regulated Healthcare AI (Clinical Documentation & Triage Support)”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Visits | 22,000/day across 140 clinics (hypothetical) | Peak 3,400 visits/hour mid-morning |
| Audio volume | 22k x 14 min x 0.5 MB/min compressed = 154 GB/day | Retained 30 days hot, then per medical-record policy |
| Transcription load | 5,133 audio-hours/day | At 20x realtime per GPU stream, ~64 GPUs at peak with headroom |
| Triage messages | 9,000/day, 6% red-flag rate | 540 urgent flags/day to nurse queue |

## Diagram

```text
Clinic capture -> encrypted audio -> diarisation + medical ASR
  -> note generator (SOAP templates, grounded to transcript spans)
  -> clinician review (low-confidence highlighted) -> sign -> EHR
Triage: red-flag rules || ML risk score -> nurse queue (escalate-only)
Integration: HL7 FHIR R4 (Patient/Encounter/DocumentReference)
```

## Architecture

Components for “Design Regulated Healthcare AI (Clinical Documentation & Triage Support)” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Clinic-room capture app streams encrypted audio; diarisation separates clinician/patient, and a medical ASR model with drug-name vocabulary produces a transcript with per-word confidence.
- Note generator (LLM with specialty templates) drafts SOAP sections, grounding every statement to transcript spans; low-confidence spans render highlighted for the clinician.
- Triage service runs a rules layer for hard red flags (chest pain + diaphoresis etc.) in parallel with an ML risk score; either can escalate, neither can downgrade a nurse's judgement.
- Integration via HL7 FHIR R4: Patient, Encounter, DocumentReference; draft lands in the EHR inbox, signed note writes back with provenance metadata.
- PHI vault: tokenised identifiers, region-pinned storage, break-glass access logging, BAA-covered subprocessors only.

## Data and model design

Training/fine-tuning uses de-identified, consented transcripts with expert-annotated notes; evaluation sets are stratified by accent, age, specialty and background noise because ASR word-error rate varies 4-14% across those slices. Retrieval pulls the patient's problem list and meds from FHIR so the note reconciles against known history instead of hallucinating a clean slate. Every generated statement stores its source span offsets for audit.

## Evals, safety and observability

Offline gates: ASR WER <6% overall and <9% worst slice; note quality scored by clinicians on 500-note samples (completeness, correctness, hallucination count) with hallucinated-medication rate required at zero in sample. Triage: sensitivity >=0.98 at specificity >=0.80 on retrospective labelled intakes. Online: edit-distance between draft and signed note as a quality proxy, plus monthly blinded chart audit; any serious safety event triggers model freeze and review.

## Cost exhibit

ASR+LLM inference ~$0.42/visit x 22k = $9.2k/day; platform, storage and integration amortised $3.1k/day; clinician review time is the real cost but it replaces typing: net saving at 4.5 min/visit x $1.90/min loaded clinician cost = $188k/day gross. Even at half the time saving, payback is under one quarter; the binding constraint is trust, not unit cost.

## Recommendation and phased rollout

**Recommendation.** Launch ambient documentation plus one-way triage escalation in primary/urgent care first. Phase 1: two pilot clinics, shadow notes compared against clinician-written notes, WER and hallucination audits by accent/age slice. Phase 2: 30 clinics with draft-in-EHR workflow; gate on documentation minutes saved in EHR audit logs and zero ungrounded-medication incidents. Phase 3: remaining clinics and Spanish-language visits once slice thresholds pass. Triage rules layer goes live before the ML score, and the score only ever adds escalations. Expansion to new specialties requires its own note-quality audit, not extrapolation from primary care results.

## Alternates — and when each wins

- Human scribes (in-person or virtual): win for complex multi-party visits and low-volume specialties; lose on cost ($25-40/visit) and scheduling at 22k visits/day.
- Template-and-dictation only (no LLM): wins where regulators or clinicians reject generative drafts; loses most of the time saving because structure assembly stays manual.

## Scaling and failure handling

Peak is clinic-hours shaped, so GPU fleet scales 6x between 02:00 and 10:00; batch non-urgent note polish overnight. Failure mode is EHR downtime: drafts queue locally encrypted and sync later, triage falls back to rules-only mode with a visible banner. Multi-region active-passive with PHI residency pinned per state/country.

## Cloud deployment (AWS / GCP / Azure)

AWS: HealthLake FHIR APIs, Transcribe Medical, Bedrock in a HIPAA-eligible VPC. GCP: Healthcare API (FHIR), Speech-to-Text medical models, Agent Platform (formerly Vertex AI) with VPC-SC. Azure: Health Data Services, Azure OpenAI in-region, Confidential Computing for transcript processing. Choose by existing EHR hosting; data residency beats model leaderboard gaps here.

## Traps that fail this case

- Auto-filing notes without clinician sign-off to hit adoption metrics.
- Reporting average WER while elderly or accented speech slices fail.
- Letting the triage score downgrade nurse judgement — asymmetry must be one-way.
- Training on notes that contain copy-forward errors, teaching the model yesterday's mistakes.

## Interview follow-ups

**A note invents a medication — what happens?** Grounding check compares extracted meds against transcript spans and the FHIR med list; ungrounded meds block signing until resolved, and the incident enters the safety log.

**How do you handle patient consent and recording refusal?** Consent captured at check-in, visible recording indicator, one-tap pause; refusal falls back to dictation with no care penalty.

**What about languages beyond English/Spanish?** Gate launch per language on WER and note-audit thresholds; interpreter-mediated visits get a distinct workflow, not a silent degradation.

**How do you prove time saved?** EHR audit logs measure note-open to sign time, compared in a stepped-wedge rollout across clinics, not self-reported surveys.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: nurse queues saturate before GPUs do

Hold visit length, the $0.42$ inference unit cost and the 6% red-flag prevalence fixed, and scale only volume. At $3\times$ the service handles 66,000 visits/day with a 10,200 visits/hour mid-morning peak, $462$ GB/day of compressed audio, about 15,400 audio-hours/day and roughly $192$ peak transcription GPUs, against 64 today. Inference rises to about \$27.7k/day. At $10\times$ those figures become 220,000 visits/day, 34,000 visits/hour at peak, $1.54$ TB/day of audio ($46$ TB for the 30-day hot window), 51,330 audio-hours/day, roughly 640 peak GPUs and \$92.4k/day of inference. None of that is architecturally frightening: ASR streams shard by clinic, audio is append-only, and the gross documentation saving also scales, from \$188k/day toward \$1.88M/day if the 4.5 minutes saved per visit survives.

Triage is the non-linear part, because prevalence is not the flagged volume. With sensitivity $0.98$ and specificity $0.80$ on 9,000 intakes/day:

$$\text{flagged}=9000\,[0.06\times0.98+0.94\times0.20]\approx2{,}221\text{ flags/day}$$

Only about 529 are true red flags; roughly 1,692 are false alarms a nurse must still clear within the 5-second flagging promise's downstream queue. At $3\times$ that is about 6,663 flags/day and at $10\times$ about 22,210/day, of which some 16,920 are false. GPU capacity can be bought in a quarter; experienced triage nurses cannot, and alarm fatigue quietly lowers effective recall below the model's measured $0.98$ long before the fleet saturates. The second break is audit capacity: a fixed 500-note clinician sample that can bound a 1% statement-error rate at 22,000 visits/day becomes a far thinner slice at 220,000, and slice-level WER checks by accent, age and specialty need samples per slice, not one global sample. So the scaling order is: raise specificity or tier flags by rules-versus-score agreement before adding clinics, stratify audit sampling with visit volume, and only then treat GPUs as the constraint. Cost per visit stays near \$0.42 plus amortised platform; cost per *safely cleared flag* is what explodes.

### Failure drill: a drug-name ASR regression reaches signed notes

Scenario: a vocabulary update improves overall WER but starts transcribing one anticoagulant as a similarly named drug in noisy urgent-care rooms, and the note generator faithfully grounds the wrong name to the wrong transcript span. Detection cannot rely on aggregate WER. The drill injects this regression into staging, then watches three production signals in the live exercise: ungrounded-or-mismatched medication blocks at signing, clinician edit-distance concentrated in the medication section rather than the whole note, and per-drug mention rates shifting more than 3 standard deviations from the trailing 28-day baseline for the same specialty. Any confirmed wrong-drug statement in a signed note, or a medication-section edit rate doubling for two consecutive hours, freezes the model version automatically. Rollback pins ASR and note generation to the previous signed bundle, switches affected clinics to dictation-plus-template, and queues every note drafted since deployment for clinician re-review, prioritised by whether it mentions the implicated drug class. Triage stays up in rules-only mode so the safety path is not collateral damage. The drill passes only if detection fires within 30 minutes of injection, rollback completes without losing queued audio, the re-review list is provably complete against encounter IDs, and no drill note can be signed while the freeze banner is active.

### Operating plan: expand by slice, not by clinic count

The clinical safety officer owns go/no-go per specialty and language; the EHR integration lead owns FHIR write-back and downtime sync; the ML platform lead owns ASR/note versions and freeze mechanics; clinic operations owns consent, pause-button training and nurse-queue staffing ratios. Roll out in waves of clinics only where the incoming wave's accent, age and noise mix has passed WER and note-audit gates in shadow mode for at least two full clinic weeks. Success gates per wave: documentation minutes down at least 25% in EHR audit logs (not surveys), factual-error rate under 1% of audited statements, zero ungrounded medications in audit, red-flag recall at least $0.98$ on adjudicated intakes, and median nurse flag-clearance time inside the staffing model. Abort or pause expansion if any wave breaches the medication or recall gate, if flag volume per nurse-hour exceeds the rostered ceiling for three consecutive days, or if draft-ready p95 exceeds 60 seconds at peak. Weekly operations review slices every metric by specialty, language, accent proxy and clinic; a green global average with a red slice counts as red.

### Sources

- [HL7 FHIR Release 4 specification](https://hl7.org/fhir/R4/)
- [U.S. Department of Health and Human Services, HIPAA guidance](https://www.hhs.gov/hipaa/index.html)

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

This is a drafting and flagging system with clinicians as the accountable layer. Grounding, slice-level evals and one-way triage escalation buy safety; the economics are overwhelmingly favourable once documentation minutes actually fall, which the stepped-wedge rollout must prove.
