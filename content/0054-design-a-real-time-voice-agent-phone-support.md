---
title: Design a Real-Time Voice Agent (Phone Support)
group: AI System Design
order: 54
---
# Design a Real-Time Voice Agent (Phone Support)

> Hypothetical teaching numbers for case 54; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a phone voice agent for customer support: answers calls, understands speech, resolves common intents (order status, refunds, appointments), transfers to humans with context. Objective: response latency under 800 ms from end of user speech to start of agent speech, containment 50% of calls without human, CSAT not below human baseline for contained calls. Constraints: telephony audio is 8 kHz and noisy; users interrupt (barge-in); accents and code-switching are common; regulated disclosures must be spoken verbatim; calls are recorded with consent rules by region.

## Clarifying questions, with assumed answers

- Volume? Assume 100k calls/day, avg 4 minutes, peak concurrency 2,000 calls.
- Intents? Assume top 20 intents are 70% of volume; long tail transfers to human.
- Languages? Assume 3 languages at launch, detection in first utterance.
- Systems access? Order/CRM APIs with read and limited write (refund up to cap, reschedule).

## Capacity maths

```text
Concurrency: 100k calls x 4 min = 400k call-min/day; peak factor ~7x avg
  -> ~2,000 concurrent calls at peak
Latency budget (end of speech -> first agent audio):
  endpointing/VAD 200 ms + ASR final 150 ms + LLM TTFT 300 ms
  + TTS first chunk 150 ms = 800 ms; every stage streaming, none batch
ASR: streaming, partial transcripts; GPU per ~100 concurrent streams (small model)
  -> 20 GPUs ASR peak; TTS similar order; LLM: 2,000 calls, ~6 turns,
  300 out tokens/turn -> modest token load, latency is the constraint
Telephony: 2,000 concurrent x 64 kbps = 128 Mbps media; SIP trunk capacity
  and CPS (calls/s) limits sized with carrier
Cost/call: telephony + ASR/TTS/LLM ~ $0.15-0.40/min vs human $0.80-1.50/min
  (hypothetical) -> containment economics work if CSAT holds
```

Latency is a pipeline property: batch ASR or waiting for full LLM response before TTS each independently blow the budget.

## API and schema

```text
Telephony: SIP trunk / CPaaS webhook -> media stream (WebSocket, mulaw/PCM)
POST /v1/calls {caller, called_number, region} -> session, consent script
WS   /v1/calls/{id}/media  audio frames in, audio frames out, barge-in events
POST /v1/calls/{id}/transfer {queue, summary, transcript_ref, intent, auth_state}
Tools: get_order, issue_refund(cap), reschedule, verify_identity -- idempotent
```

```sql
calls(call_id, caller_hash, started_at, ended_at, language, intent, contained, csat)
turns(call_id, seq, speaker, transcript, asr_confidence, latency_ms, tool_calls JSONB)
consents(call_id, recording_consent, disclosure_version, ts)
transfers(call_id, queue, reason, summary_ref, wait_ms)
```

Transcripts and recordings retained per region policy; PII (card numbers) redacted in transcript and never stored in audio analytics.

## Diagram

```text
Caller -> SIP/WebRTC media gateway -> streaming ASR (partials)
  VAD + semantic endpointing -> dialogue manager (LLM + tools;
  regulated steps = deterministic scripts) -> streaming TTS
Barge-in: user speech stops TTS, becomes new turn with context
Latency budget: 200+150+300+150 = 800ms to first agent audio
```

## Architecture

Media gateway terminates SIP/WebRTC, streams audio to session service. Streaming ASR emits partials; voice activity detection plus semantic endpointing decides turn end (silence alone cuts off slow speakers). Dialogue manager is an LLM with structured tools and a state machine for regulated flows: identity verification, disclosures, and payment steps are deterministic scripts the LLM cannot improvise. LLM streams tokens to streaming TTS sentence-by-sentence; first audio starts while later sentences generate. Barge-in: user speech during agent audio stops TTS immediately, ASR captures interruption, dialogue treats it as new turn with context of what was already said.

Tool calls execute with timeouts and spoken fillers ("let me check that") only when latency requires; results are summarised for speech (short sentences, numbers read naturally, no markdown). Authentication: caller ID plus knowledge/OTP step-up before account actions; refund/write caps with human approval beyond. Escalation triggers: low ASR confidence repeatedly, sentiment/frustration signals, out-of-scope intent, user asks for human — transfer includes summary, transcript, auth state, and intent so the customer does not repeat themselves.

Quality: call sampling with human review, intent-level containment and CSAT, ASR word-error rate by accent/language slice, latency percentiles per pipeline stage. Prompt/model changes canary by percentage of calls with automatic rollback on containment/CSAT/latency regression.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Cascaded ASR-LLM-TTS streaming (recommended) | Control, tools, languages, auditability | Latency engineering per stage |
| Speech-to-speech native model | Natural prosody, lowest latency potential | Tool/state control, disclosure verbatim, debugging |
| DTMF/IVR + human agents | Tiny volume, simple intents | Containment and CSAT at scale |

Hybrid path: cascade now, speech-to-speech for small talk segments if evals prove control is retained.

## Scaling and failure handling

Session services stateless per call with state in fast store; media and inference scale by concurrent calls. ASR/TTS/LLM provider failure fails over to secondary with voice change acceptable, silence not. Peak overflow queues with callback offer rather than busy tone. A bad deploy rolls back by call-percentage flag; in-flight calls finish on old version. Carrier/trunk failure reroutes numbers to backup provider.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Telephony | Amazon Connect / SIP trunk partner | Telephony partner + GKE media | Azure Communication Services |
| ASR/TTS | Transcribe/Polly or self-hosted GPU | Speech-to-Text/Text-to-Speech | Azure Speech |
| LLM/tools | Bedrock + Lambda tools | Agent Platform (formerly Vertex AI) + Cloud Run | Azure OpenAI + Functions |
| Recordings | S3 with Object Lock | GCS retention | Blob immutability |

Regional deployment near callers; media latency is physics, keep ASR/LLM/TTS in-region.

## Traps

- Batch pipeline stages; each adds seconds, conversation feels broken.
- Silence-only endpointing cutting off elderly or hesitant speakers.
- LLM improvising regulated disclosures or refund promises beyond cap.
- Transfer without context; customer repeats everything, CSAT dies.
- Measuring containment alone; agent that traps users "contains" and enrages.

## Follow-ups, with answers

**Latency p95 is 1.6 s.** Stage breakdown first: endpointing wait, ASR final, LLM TTFT, TTS first chunk. Usually endpointing and non-streaming TTS; fix with semantic endpointing and sentence streaming.

**ASR fails on a regional accent slice.** Slice WER monitoring finds it; add training/fine-tune data, language/accent model routing, and confirmation prompts for low-confidence entities like names/numbers.

**User interrupts constantly.** Barge-in must stop audio within ~100 ms and treat interruption as turn; check echo cancellation so agent does not interrupt itself.

**Refund fraud via voice agent.** Auth step-up, caps, velocity limits per account, anomaly detection on refund intents; voice is a channel, not a weaker policy.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: concurrency, carriers and humans — in that order

Tripling volume means 300k calls/day and 1.2M call-minutes/day; if the peak factor holds, peak concurrency rises from 2,000 to about 6,000 simultaneous calls, ASR capacity from roughly 20 GPUs to 60 (with TTS of similar order), and media bandwidth from 128 Mbps to about 384 Mbps. At $10\times$ it is 1M calls/day, 4M call-minutes, roughly 20,000 concurrent calls, about 200 ASR GPUs plus comparable TTS, and 1.28 Gbps of telephony media:

$$\text{concurrent calls} \approx \frac{\text{calls/day} \times \text{minutes/call}}{1{,}440} \times \text{peak factor} = \frac{10^6 \times 4}{1{,}440} \times 7 \approx 19{,}400.$$

Cost scales linearly and stays favourable — at $0.15–0.40 per minute, $10\times$ volume costs roughly $0.6–1.6M/day in platform and telephony versus several times that for human handling — but three things break before compute does. First, carrier capacity: SIP trunk concurrency and calls-per-second limits are contracted, regional and slow to expand, and 20,000 concurrent calls across three languages means multiple carriers per region with failover tested, not assumed. Second, the human escalation queue: at 50% containment, $10\times$ still sends about 500k calls/day to humans, so containment must improve with scale or the contact centre, not the agent, becomes the bottleneck — and pushing containment by trapping users destroys CSAT. Third, latency under load: the 800 ms budget (200 endpointing + 150 ASR + 300 LLM TTFT + 150 TTS) has no queueing allowance, so ASR/TTS/LLM capacity must be provisioned for peak concurrency with headroom, because a 200 ms queue at any stage is audible. Accent and language slices also multiply: each new region adds ASR word-error-rate slices that need their own monitoring and data.

### Failure drill: ASR provider degrades mid-peak

Quarterly, during a simulated peak, throttle the primary ASR provider in staging — or shift a small production percentage to a degraded configuration — so partial transcripts arrive late and word-error rate climbs on one language slice. Detection: per-stage latency percentiles (endpointing, ASR final, LLM TTFT, TTS first chunk), ASR confidence distribution by language, barge-in success rate, containment and transfer rate by intent. Thresholds: end-of-speech to first-audio p95 above 800 ms for five minutes, ASR low-confidence turns above twice baseline, or transfer rate up 5 percentage points in an hour each trigger failover. Response: traffic shifts to the secondary ASR/TTS provider (a voice change is acceptable, silence is not), new calls in the affected language route to the healthy stack, and in-flight calls finish on their current provider unless latency makes conversation impossible, in which case they transfer to humans with summary and auth state. Rollback is the call-percentage flag returning traffic once the provider recovers and a canary slice proves latency and confidence are back to baseline. Pass criteria: failover completes within 10 minutes, no call drops without a transfer or callback offer, regulated disclosures remain verbatim throughout, and CSAT on failover calls stays within 2 points of baseline.

### Rollout and operating plan

Phase 0 (voice platform team plus compliance owner): one region, one language, top five intents, read-only tools, human transfer always offered. Phase 1 (product owner): top-20 intents, limited writes with caps, containment and CSAT gates per intent before each intent expands. Phase 2 (contact-centre operations lead): second and third languages, accent-slice quality monitoring, callback overflow instead of busy tone. Phase 3 (platform team): multi-carrier redundancy per region, speech-to-speech segments only where evals prove disclosure control. Named owners: voice on-call, telephony/carrier owner, dialogue and prompts owner, compliance owner for disclosures and recording consent, contact-centre lead for escalation staffing. Success gates: p95 response latency under 800 ms, containment at or above 50% with CSAT not below the human baseline for contained calls, transfer-with-context success above 98%, and cost per contained call within plan. Abort criteria: CSAT dropping more than 3 points on any intent, disclosure or consent defects, or refund-write errors above zero tolerance — each rolls that intent back to human handling while the rest of the agent keeps running.

### Sources

- [RFC 3261, SIP: Session Initiation Protocol](https://www.rfc-editor.org/rfc/rfc3261)
- [W3C WebRTC specification](https://www.w3.org/TR/webrtc/)

## Rubric

Latency pipeline budget 25; dialogue/state/tool design 25; escalation and CSAT/containment balance 20; capacity/cost maths 15; compliance/recording 15.

## 60-90 second closing

"A fully streaming cascade: media gateway, streaming ASR with semantic endpointing, LLM dialogue with deterministic scripts for identity and disclosures, sentence-streamed TTS, and barge-in that stops audio instantly. The 800 ms budget is allocated per stage — 200 endpointing, 150 ASR, 300 LLM first token, 150 TTS — because any batch stage breaks conversation. Containment is measured with CSAT and transfer quality, humans receive summary plus auth state, and at a hypothetical 2,000 concurrent calls the fleet is sized by concurrency and latency, not tokens."
