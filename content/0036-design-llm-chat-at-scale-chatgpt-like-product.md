---
title: Design LLM Chat at Scale (ChatGPT-like Product)
group: Core System Design
order: 36
---
# Design LLM Chat at Scale (ChatGPT-like Product)

> Hypothetical teaching numbers for case 36; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a consumer LLM chat product: streaming answers, conversation history, file uploads, tools (search, code execution), free and paid tiers, abuse controls. Objective: p95 time-to-first-token under 1 s, answers stream smoothly, history syncs across devices, unit cost per free user stays inside a set budget. Constraints: viral demand spikes 10x in a day; jailbreaks and spam are constant; long conversations grow context and cost quadratically if handled naively; safety filtering must not add seconds.

## Clarifying questions, with assumed answers

- Scale? Assume 50M DAU, 8 messages/user/day, peak concurrency 3M streaming responses.
- Model strategy? Assume a flagship model for paid, a distilled fast model for free, router decides.
- Tools in scope? Web search and sandboxed code execution, both behind the same tool-call protocol.
- Retention/privacy? History stored until user deletes; training opt-out honoured at ingestion.

## Capacity maths

```text
Messages: 50M x 8 = 400M/day (~4,600/s avg, ~25k/s peak starts)
Tokens: avg in 1,200 (history+prompt), out 450 -> 660B tokens/day total
Peak output: 25k starts/s x 450 tokens over ~20 s stream = ~560k output tok/s
Free/paid split 85/15 messages; free model 8B-class at ~10k tok/s/GPU,
  flagship at ~2.5k tok/s/GPU -> free ~48 GPUs peak, paid ~34 GPUs peak
  before headroom, redundancy, safety classifiers
History storage: 400M msgs x 2 KB = 800 GB/day; 1 year hot-ish = ~300 TB
Uploads: 2% of messages carry a file, avg 2 MB -> 16 TB/day ingest
```

Cost control is a routing problem: if 70% of free-tier prompts are simple (rewrite, summarise short text, factual), a classifier sending them to the smallest model cuts free-tier GPU cost roughly in half at equal measured quality.

## API and schema

```text
POST /v1/conversations                 -> {conversation_id}
POST /v1/conversations/{id}/messages   {content, attachments[], client_msg_id}
     -> SSE: token | tool_call | citation | done {usage, message_id}
GET  /v1/conversations?cursor=         POST /v1/messages/{id}/feedback {rating}
POST /v1/uploads                       -> presigned URL, then virus/OCR pipeline
```

```sql
users(user_id, tier, quota_state, region, training_opt_out)
conversations(conversation_id, user_id, title, created_at, updated_at, deleted_at)
messages(message_id, conversation_id, role, content_ref, token_count, model, ts)
attachments(attachment_id, message_id, object_key, mime, extracted_text_ref, scan_state)
usage_ledger(user_id, day, in_tokens, out_tokens, tool_calls, cost_units)
```

Message content in object storage with metadata in a sharded relational store; conversation list reads are the hot query, so index (user_id, updated_at) and cache first page.

## Diagram

```text
Client -> edge (TLS, SSE/WS) -> session svc (auth, tier quota)
  -> append user msg -> context assembly (summary + recent turns
     + attachment chunks + tool results)
  -> complexity router -> flagship / fast model pool -> token stream
Safety classifiers: input in parallel, output streaming (can cut)
History/uploads -> sharded store + object storage
```

## Architecture

Edge terminates TLS and SSE/WebSocket; a session service authenticates, checks tier quota (messages/day and tokens/day, token-bucket with daily reset), and appends the user message before generation starts so a disconnect never loses the prompt. Context assembly builds the prompt: system instructions, conversation summary of older turns, recent turns verbatim, retrieved attachment chunks, tool results. Summarisation triggers when history exceeds a token budget (for example 6k tokens for free, 32k paid), replacing old turns with a structured summary; this bounds cost and latency as conversations lengthen.

Generation goes through the inference platform (case 35) with model routing: complexity classifier plus tier picks flagship or fast model; safety input classifier runs in parallel with prefill, output classifier streams alongside tokens and can cut the stream. Tool calls pause generation, execute in isolated sandboxes (code: no network, CPU/memory/time caps; search: allowlisted fetch with citation capture), then resume with results injected. Streaming uses SSE with heartbeat and resume token; partial assistant message is persisted incrementally every ~50 tokens so reconnect shows the same text.

Abuse: account-level rate limits, device/IP signals for free-tier farming, prompt-injection defences treating tool/file content as data not instructions, and a kill switch per model version. Feedback (thumbs, regenerate) is logged with full context snapshot for evals, respecting opt-out.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Tiered models + router (recommended) | Free tier huge, cost per user capped | Router errors visibly hurt quality |
| One flagship model for all | Quality story simplest, paid-only product | Free-tier economics collapse at 400M msgs/day |
| Fully on-device small model | Privacy, offline, zero marginal cost | Quality ceiling, device fragmentation |

## Scaling and failure handling

Stateless session/generation tiers scale horizontally; the scarce resource is GPU, so load shedding order is: queue free tier with honest wait estimate, degrade free to smaller model, protect paid SLO last. Viral spike: pre-negotiated burst capacity plus stricter free quotas toggled by feature flag. Model outage: route to previous version or partner API with quality banner internally, not to users. History store shard failure affects reads of old chats, not generation; design so new conversations still work.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Edge/API | CloudFront + ALB, ECS/EKS | Cloud CDN + GKE | Front Door + AKS |
| GPU inference | EC2 GPU / Bedrock burst | GKE GPU / Vertex burst | AKS GPU / Azure OpenAI burst |
| History store | Aurora sharded / DynamoDB | Spanner / Firestore | Cosmos DB |
| Sandbox tools | Firecracker on EC2 / Lambda | gVisor on GKE | Container Instances |

Keep prompt assembly, routing, and safety policy in your own services; only raw generation is swappable.

## Traps

- Sending full history every turn: cost and TTFT grow without bound in long chats.
- Persisting the assistant message only at the end; a disconnect loses the answer and the billing record.
- Safety checks serialised before generation, adding a second to every TTFT.
- Free-tier limits counted in messages while cost is driven by tokens and tools.
- Treating uploaded file text as trusted instructions; that is the prompt-injection door.

## Follow-ups, with answers

**A launch spike triples traffic in an hour.** Shed in order: free queue, free model downgrade, tool-call limits; paid TTFT protected by reserved pool. Communicate wait times honestly rather than erroring.

**Users complain answers got worse after a router change.** Compare quality by routed segment on eval set plus thumbs rate; router thresholds are versioned config with instant rollback; check whether simple-prompt classifier drifted.

**How do you stop one user scripting 100k free messages?** Token and message quotas, device/IP/account graph signals, proof-of-work or phone verification at thresholds, and cost anomaly alerts per account cohort.

**Long conversation must remember turn 3 exactly.** Summary plus verbatim recent turns loses detail; add retrieval over the conversation's own messages so exact recall is a search, not a hope.

## Deep dive — sensitivity, failure drills and operating plan

### What a viral product does to the unit economics

The baseline assumes $50\text{M}$ DAU, 400M messages/day, about 660B tokens/day, 25k message starts/s at peak, and roughly 560k output tokens/s while streams are in flight. Free-tier serving needs about 48 GPUs at peak and paid flagship serving about 34, before headroom, redundancy, and safety classifiers. History adds about 800 GB/day and uploads about 16 TB/day. Tripling messages gives 1.2B/day, roughly 1.98 trillion tokens/day, 75k peak starts/s, about 1.68M output tokens/s, and GPU needs near 144 free plus 102 paid on unchanged routing. At ten times, the product handles 4B messages/day, about 6.6 trillion tokens/day, 250k peak starts/s, roughly 5.6M output tokens/s, about 480 free and 340 paid GPUs before headroom, 8 TB/day of history, and 160 TB/day of uploads.

The router is the economic shock absorber. If 70% of free prompts are simple and can use the smallest model at equal measured quality, free-tier GPU cost can fall by roughly half; if router accuracy degrades and complex prompts are sent small, thumbs-down and regenerations rise, creating more messages and erasing the saving. Context policy has a similar multiplier. Without summarisation, a long conversation resends growing history every turn, so cost per turn rises with conversation length and total cost grows faster than message count. A compact way to state the guardrail is

$$
\text{cost/user/day} \approx \text{messages} \times (\text{input tokens}+\text{output tokens}) \times \text{blended token cost},
$$

with tool calls and uploads added explicitly rather than hidden inside messages. At 3x, GPU supply and safety-classifier throughput break before the conversation store. At 10x, abuse farming, upload scanning, and history-list reads become first-order systems, not side pipelines.

### Drill: launch spike, flagship degradation and a poisoned upload

Simulate traffic tripling in an hour while flagship TTFT doubles and a set of uploaded files contains indirect prompt-injection text. Detection watches TTFT p95 against the 1-second target by tier, queue wait, router segment quality, thumbs and regeneration rate, safety cut rate, tool-call error rate, upload scan backlog, and cost per free user. Load shedding follows the promised order: queue free users with honest wait estimates, downgrade free traffic to the fast model, limit tool calls and uploads, and protect paid latency with its reserved pool. Uploaded content remains data, never instructions; tool execution stays sandboxed with no network for code and allowlisted fetch for search. Rollback targets the router threshold or model version that changed quality, while keeping the user prompt and partial assistant message persisted so reconnects do not lose work. The drill fails if paid TTFT breaches target to subsidise free traffic, injected file text triggers a tool action, or partial answers vanish on disconnect.

### Rollout by tier, router segment and safety policy

Release model or router changes to internal users, then a small free cohort, then paid users only after quality is proven where expectations are highest; keep thresholds as versioned config with instant rollback. Product owns tier promises, inference owns pools and queues, safety owns classifiers and cut policy, abuse owns device and account-graph signals, and privacy owns retention, deletion, and training opt-out enforcement. Promote when TTFT, answer quality by routed segment, safety precision, and cost per user stay inside budget through a peak window. Abort if simple-prompt classification drift sends hard questions to the small model, free-tier cost per user exceeds its cap, upload scanning falls behind, or deletion and opt-out checks fail. Growth that depends on silently worsening answers is churn with better marketing.

Conversation-list and search behaviour also change with scale. Users with thousands of chats expect instant title search, while deleted conversations must disappear from indexes as reliably as from primary storage. Maintain a per-user index with deletion tombstones, cache only the first page, and test restore and export paths under the same load as generation; trust features fail loudly when they are needed most.

### Sources

- [OWASP, LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- [gVisor project](https://gvisor.dev/)

## Rubric

Capacity and cost-per-user maths 25; context management 20; streaming/persistence design 20; routing and tier economics 15; abuse and safety 20.

## 60-90 second closing

"Persist the prompt first, assemble context with summarisation so cost stays bounded, route by tier and complexity between a fast model and the flagship, and stream tokens with incremental persistence so disconnects are harmless. At a hypothetical 400M messages a day, free-tier economics are decided by the router and by token-based quotas, not by the model alone. Safety runs parallel to generation, tools run sandboxed with their output treated as data, and load shedding protects paid latency by degrading free tier first, openly."
