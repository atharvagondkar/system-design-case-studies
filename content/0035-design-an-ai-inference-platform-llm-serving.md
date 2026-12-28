---
title: Design an AI Inference Platform (LLM Serving)
group: Core System Design
order: 35
---
# Design an AI Inference Platform (LLM Serving)

> Hypothetical teaching numbers for case 35; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design a multi-tenant platform serving several LLMs (chat, embeddings, rerankers) to internal product teams, with quotas, cost attribution, and SLOs per tenant. Objective: p95 time-to-first-token under 800 ms for interactive traffic, predictable cost per million tokens, no tenant able to starve others. Constraints: GPUs are scarce and expensive; models range from 8B to 70B parameters; some tenants need data residency; batch jobs must not hurt interactive latency.

## Clarifying questions, with assumed answers

- Traffic shape? Assume 30M requests/day, average 800 input and 300 output tokens, peak 3x average.
- Model mix? Assume one 70B flagship, two 8B specialists, embedding and reranker models on CPU/small GPU.
- Tenancy and isolation? 40 internal teams, per-team quota and billing, two regulated tenants pinned to a region.
- Latency classes? Interactive streaming, nearline, and offline batch with separate queues.

## Capacity maths

```text
Tokens/day: 30M x 1,100 = 33B tokens/day; output tokens 30M x 300 = 9B/day
Peak output rate: 9B / 86,400 x 3 (peak factor) = ~312k output tokens/s
70B model on H100-class GPU, continuous batching: ~2,500 output tok/s/GPU at
  interactive latency -> flagship share 40% of tokens -> ~50 GPUs peak, ~90 with
  headroom, redundancy, and residency pinning
8B model: ~12k output tok/s/GPU -> specialist share 45% -> ~12 GPUs
KV cache/token (70B GQA: 80 layers, 8 KV heads, head dim 128, fp16):
  2 (K+V) x 80 x 8 x 128 x 2 bytes = ~328 KB/token (not hidden-size MHA)
  1,100 tokens = ~360 MB/request; 40 concurrent = ~14 GB KV;
  200k-context request = ~66 GB -> paged KV, prefix sharing, admission
```

KV cache, not FLOPs, is usually the binding constraint at long context; capacity plans that count only tokens/s overpromise concurrency.

## API and schema

```text
POST /v1/chat/completions {model, messages[], stream, max_tokens, tenant_key,
                           priority, idempotency_key} -> SSE token stream
POST /v1/embeddings       {model, inputs[]} -> {vectors[], usage}
GET  /v1/usage?tenant=&window=      -> tokens, cost, latency percentiles
POST /v1/models/{id}/deploy         {weights_ref, replicas, canary_pct}
```

```sql
tenants(tenant_id, quota_tok_per_min, monthly_budget, allowed_models, region_pin)
requests(request_id, tenant_id, model, in_tokens, out_tokens, ttft_ms, total_ms, status, ts)
deployments(model_id, version, weights_ref, quantisation, replicas, state)
```

Usage records are written asynchronously from the serving path; billing must never add latency to token generation.

## Diagram

```text
Client -> gateway (auth, token quota, routing by model tier)
  -> model pools: continuous batching + paged KV cache
     |- flagship 70B pool (prefix cache, speculative decoding)
     |- 8B specialist pool      |- batch pool (spot, preemptible)
Admission control on KV occupancy -> 429 + retry-after when full
Per-request TTFT/token/cost records -> billing + capacity planning
```

## Architecture

Gateway handles auth, tenant quota (token-bucket per tenant per model), request validation, and routing to a model pool. Each pool runs an inference engine with continuous batching and paged attention (vLLM/TensorRT-LLM class): requests join the running batch at each decode step instead of waiting for a fixed batch to finish, which is what makes GPU utilisation and latency compatible. Prefix caching reuses KV for shared system prompts — with a 600-token shared prompt across tenants of the same product, prefill cost drops sharply. Speculative decoding with a small draft model is enabled where acceptance rates justify it, measured per model pair.

Scheduling separates latency classes: interactive requests preempt batch; batch runs on spare capacity and spot GPUs with checkpointed progress. Admission control rejects or queues when KV cache occupancy exceeds a threshold, returning 429 with retry-after rather than letting TTFT collapse for everyone. Autoscaling signals are queue depth and KV occupancy, not CPU; scale-up is slow (model load minutes), so keep warm headroom for the flagship and pre-warm before known launches. Model rollout is canary by tenant percentage with automatic rollback on error rate, TTFT, or output-quality smoke tests. Embeddings and rerankers run on separate cheaper pools so a chat spike cannot starve retrieval.

Observability per request: TTFT, inter-token latency, tokens, cache hit, queue wait, tenant, model version. Cost attribution multiplies GPU-seconds by pool rate and allocates by tokens, published daily so teams see the price of a prompt change.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Self-hosted pools + gateway (recommended at this scale) | 33B tokens/day, residency, custom models | Utilisation low; GPU ops burden |
| Managed APIs only | Spiky/low volume, fastest launch | Unit cost, data residency, rate-limit dependence |
| Hybrid: self-host base load, burst to API | Peak factor high, flagship demand uncertain | Two quality/latency profiles to eval and support |

Break-even rule of thumb: self-hosting wins when sustained utilisation exceeds roughly 40-50% of provisioned GPUs; below that, API pricing usually beats idle hardware.

## Scaling and failure handling

GPU node failure drains its requests; streaming clients get a resumable error with request_id, not a silent hang. Region loss: regulated tenants fail closed in-region, others reroute with quota protection so the surviving region is not stampeded. Hot model version: canary metrics gate promotion. Long-context abuse: per-tenant max context and token quotas, priced so 100k-token prompts are a deliberate purchase.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| GPU serving | EKS + EC2 GPU / SageMaker | GKE + A3/H100, Agent Platform (formerly Vertex AI) | AKS + ND-series, Azure ML |
| Gateway/quotas | API Gateway + custom | Apigee / custom on GKE | APIM + custom |
| Weights storage | S3 | GCS | Blob |
| Metrics/billing | CloudWatch + Athena | Cloud Monitoring + BigQuery | Azure Monitor + Cost Mgmt |

Reserve capacity for base load (savings plans/committed use), spot for batch; GPU quota per region is a procurement task, not an afterthought.

## Traps

- Capacity planning on tokens/s while ignoring KV cache memory per concurrent request.
- Fixed batching: either latency or utilisation dies; continuous batching is the point.
- Autoscaling on CPU for GPU pools, or expecting scale-up in seconds when model load takes minutes.
- One queue for interactive and batch; a backfill job becomes a latency incident.
- No per-tenant quotas, so one team's retry storm becomes everyone's outage.

## Follow-ups, with answers

**TTFT p95 doubles after a deploy.** Compare canary versus control on queue wait, prefill time, and KV occupancy separately; usual causes are lost prefix-cache hits from a prompt change or a quantisation/config regression. Roll back first, diagnose second.

**A tenant wants 200k context.** Price it: KV memory per request limits concurrency, so offer a dedicated long-context pool with its own quota and rate; suggest retrieval/chunking if the use case allows.

**How do you cut cost 30%?** Raise utilisation via batch backfill, route easy requests to the 8B model with a classifier, quantise flagship weights (FP8) after eval, and expand prefix caching. Verify quality on eval sets per change.

**GPU supply is cut 20% next quarter.** Protect interactive SLO, shed batch to APIs, tighten quotas by tenant priority, accelerate small-model routing; communicate token budgets before the cut lands.

## Deep dive — sensitivity, failure drills and operating plan

### Token growth, context growth and GPU count

The platform baseline is $30\text{M}$ requests/day, 33B tokens/day, 9B output tokens/day, and about 312k output tokens/s at peak. The flagship share needs roughly 50 H100-class GPUs at peak and about 90 after headroom, redundancy, and residency pinning; the 8B specialists need about 12. Tripling demand gives 90M requests, 99B tokens/day, about 936k peak output tokens/s, roughly 150 flagship GPUs before headroom or 270 provisioned on the same policy, and about 36 specialist GPUs. At ten times, demand is 300M requests, 330B tokens/day, about 3.12M peak output tokens/s, around 500 flagship GPUs before headroom and 900 provisioned, plus roughly 120 specialist GPUs. Those numbers assume output length and model mix stay fixed, which is precisely what product changes violate.

KV cache is the sharper sensitivity. For the stated 70B GQA model, KV memory is about 328 KB per token, so a 1,100-token request carries roughly 360 MB and 40 concurrent requests need about 14 GB before fragmentation and prefix sharing. Concurrency per GPU is bounded by

$$
C_{\max} \approx \frac{\text{usable KV memory}}{328\ \text{KB} \times \text{tokens per request}}.
$$

Double average context and concurrency halves even if decode throughput per token is unchanged; a single 200k-token request needs about 66 GB of KV, turning one tenant's prompt into a capacity event. At 3x traffic, warm headroom and model-load time break first because autoscaling cannot conjure loaded GPUs in seconds. At 10x, procurement, power, regional quota, and residency pinning dominate: regulated tenants cannot simply spill to whichever region has spare H100s. Cost follows utilisation, so batch backfill and routing easy requests to 8B models matter as much as kernel speed.

### Drill: lose a flagship pool while KV occupancy is already high

Drain one flagship pool during a simulated launch peak with KV occupancy above 85%, queue wait rising, and batch jobs running on spot capacity. Detection uses TTFT p95 against the 800 ms interactive target, inter-token latency, queue depth by tenant, KV occupancy, prefix-cache hit rate, 429 rate, and per-tenant quota consumption. Admission control should reject or queue low-priority work with retry-after rather than letting every interactive request miss TTFT. Batch is preempted first, embeddings and rerankers stay on their separate pools, and overflow goes to managed APIs only for tenants whose residency and data rules allow it. If the trigger is a bad quantisation or prompt-template deploy, rollback the model version and compare canary against control on queue wait, prefill time, cache hits, and quality smoke tests. The drill passes if paid interactive traffic keeps its SLO, no tenant exceeds quota by retrying, and billing records still reconcile tokens to GPU-seconds after the drain.

### Rollout and capacity governance

Deploy models by tenant percentage with automatic rollback on error rate, TTFT, output-quality smoke tests, and cost per million tokens. Platform engineering owns gateway quotas and admission control, model owners own eval gates, capacity planning owns reservations and spot strategy, security owns residency pins, and tenant teams own prompt budgets. Promote a pool when sustained utilisation is high enough to justify self-hosting, roughly above the 40-50% break-even band, while TTFT and error budgets hold through peak. Abort expansion if queue wait becomes the hidden latency, prefix-cache hits collapse after a template change, or a tenant's long-context usage crowds out interactive traffic. Publish daily token and cost attribution; otherwise every team experiences the platform as free until the GPU bill arrives.

Embedding and reranker traffic should not be treated as rounding error. A retrieval product can issue many small embedding calls for every chat request, and reranking 100 documents per query may rival generation cost in aggregate. Give those pools their own quotas, batching windows, and latency budgets; otherwise a search launch can starve chat while every dashboard still labels the incident as an LLM-serving problem.

### Sources

- [Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [vLLM project](https://github.com/vllm-project/vllm)

## Rubric

Token/KV capacity maths 25; batching and scheduling design 25; tenancy, quotas, cost attribution 20; rollout and failure handling 15; build-versus-buy economics 15.

## 60-90 second closing

"A gateway enforcing per-tenant token quotas in front of model pools running continuous batching with paged KV cache, prefix sharing, and admission control based on KV occupancy — because at a hypothetical 33B tokens a day, memory, not FLOPs, limits concurrency. Interactive and batch traffic are separate classes, batch backfills spare and spot capacity, and every request emits TTFT, token, and cost records so teams see what their prompts cost. Self-host the base load, burst to managed APIs, and canary every model version with automatic rollback."
