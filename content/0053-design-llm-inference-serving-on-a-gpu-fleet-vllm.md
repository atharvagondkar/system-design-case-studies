---
title: Design LLM Inference Serving on a GPU Fleet (vLLM)
group: AI System Design
order: 53
---
# Design LLM Inference Serving on a GPU Fleet (vLLM)

> Hypothetical teaching numbers for case 53; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design serving for a 70B open-weight model on a GPU fleet using vLLM-class continuous batching: maximise throughput at a latency SLO, handle long contexts, rolling model updates, node failures. Objective: p95 TTFT under 700 ms, inter-token latency under 60 ms at target concurrency, GPU utilisation above 60% during peak. Constraints: H100-class GPUs, 80 GB HBM each; requests vary 500-32k context; streaming responses; some requests are batch jobs sharing the fleet.

## Clarifying questions, with assumed answers

- Traffic? Assume peak 1,200 req/s starts, avg 1,500 in / 400 out tokens, p95 context 8k.
- Parallelism? 70B fp16 weights 140 GB -> tensor parallel across 2 GPUs minimum, FP8 halves it.
- SLO classes? Interactive streaming plus batch with separate admission.
- Update cadence? Weekly model/prompt releases, zero-downtime rollout.

## Capacity maths

```text
Weights: 70B x 2 bytes fp16 = 140 GB; FP8 = 70 GB -> fits 1x80GB barely,
  TP=2 FP8 leaves room for KV cache; TP=4 fp16 for latency-critical pool
KV cache/token (70B, 80 layers, 8 KV heads, head dim 128, fp16):
  2 (K+V) x 80 x 8 x 128 x 2 bytes = ~328 KB/token
  request 1,900 tokens avg = 623 MB; 100 concurrent = 62 GB KV
Throughput: decode is memory-bandwidth bound; batch 64 seqs at ~40 tok/s
  each = 2,560 tok/s per TP=2 replica (2 GPUs)
Peak output: 1,200 starts/s x 400 output tokens each
  = 480k output tok/s steady state (starts/s x tokens per request)
  -> replicas needed = 480k / 2,560 = ~188 replicas = 376 GPUs (illustrative)
Prefill: 1,200 x 1,500 = 1.8M input tok/s; prefill compute competes with
  decode -> chunked prefill to protect inter-token latency
```

Check the arithmetic direction in interview: output tokens/s required equals starts/s times output length; replicas follow from measured per-replica throughput at SLO, not peak benchmark throughput.

## API and schema

```text
POST /v1/chat/completions {model, messages, stream:true, max_tokens,
  temperature, priority, request_id} -> SSE deltas + usage
GET  /healthz (liveness)  GET /readyz (model loaded, KV headroom)
GET  /metrics -> queue depth, running seqs, KV occupancy, TTFT/ITL histograms,
  prefix cache hit rate, preemptions
POST /admin/drain {node}  POST /admin/load-model {weights_ref, version}
```

```sql
-- control plane state (serving path is in-memory)
deployments(model, version, weights_ref, quantisation, tp_degree, replicas, state)
nodes(node_id, gpu_type, pool, model_version, state, last_heartbeat)
request_log(request_id, tenant, in_tokens, out_tokens, ttft_ms, itl_ms, replica, ts)
```

PagedAttention block tables live in GPU/host memory per replica; durable state is only deployment and request logs.

## Diagram

```text
Gateway: admission control (KV estimate, tenant quotas) -> 429s
Load balancer routes by queue depth / KV occupancy / prefix affinity
Replica (TP=2): vLLM continuous batching, paged KV, prefix cache
  chunked prefill interleaved with decode (protect inter-token lat.)
Batch traffic fills spare KV/compute only; preempted by interactive
```

## Architecture

Load balancer routes by replica load signals (queue depth, KV occupancy, prefix-cache affinity for shared system prompts) rather than round-robin. Each replica runs vLLM with continuous batching: scheduler admits requests when KV blocks available, decodes all running sequences per step, preempts lowest-priority sequences (recompute or swap) under memory pressure. Chunked prefill interleaves long prompt processing with decode steps so a 32k-context arrival does not stall 64 streaming users. Prefix caching reuses KV for shared prefixes; cache-aware routing sends same-tenant/system-prompt requests to replicas holding that prefix.

Admission control at gateway: estimate KV need from prompt length plus max_tokens cap, reject/queue beyond fleet headroom with 429 and retry-after; per-tenant concurrency and token quotas. Batch traffic admitted only into spare KV/compute, preemptible by interactive. Speculative decoding optional per pool after measuring acceptance and ITL impact. Quantisation FP8 default after eval; FP16 pool for quality-sensitive tenants if evals demand.

Rollout: new model version loads on fresh replicas (weights from object storage, warm-up requests), traffic shifts by weight, old replicas drain (finish streams, accept no new), rollback is weight shift back. Node failure: streams on that replica error with resumable request_id; gateway retries idempotent non-streaming, clients resume streaming from last token where product supports. Autoscaling on queue depth plus KV occupancy with warm headroom, because replica start (weights load) takes minutes.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| vLLM TP=2 FP8 replicas (recommended) | Throughput/cost, mature continuous batching | Extreme latency needs TP=4/8 |
| TensorRT-LLM compiled engines | Maximum per-GPU throughput, stable model | Engine rebuild per model/shape change, ops complexity |
| Managed API | Low/variable volume | Cost at 480k tok/s, residency, custom weights |

## Scaling and failure handling

Fleet scales by replicas; hot tenant contained by quotas. KV exhaustion handled by preemption policy visible in metrics — rising preemptions mean under-provisioned or context abuse. Long-context pool separate so 32k requests do not fragment interactive KV. Driver/GPU faults detected by health checks and error rates; node quarantined automatically. Load shedding order: batch, low-priority tenant, then queue interactive with honest estimates.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| GPU fleet | EKS + EC2 P5 (H100) | GKE + A3 H100 | AKS + ND H100 |
| Weights | S3, fast local NVMe cache | GCS, local SSD | Blob, local NVMe |
| Routing | ALB + custom scheduler | Cloud LB + custom | App Gateway + custom |
| Metrics | Prometheus/Grafana, CloudWatch | Prometheus, Cloud Monitoring | Prometheus, Azure Monitor |

NCCL/tensor-parallel topology is intra-node; keep TP groups within one host unless interconnect justifies otherwise.

## Traps

- Benchmarking throughput at batch 256 then promising ITL at that load; SLO throughput is lower.
- Round-robin routing ignoring KV occupancy and prefix affinity.
- No admission control: TTFT collapses for everyone instead of 429 for excess.
- Mixing 32k-context batch with interactive on same replicas.
- Autoscaling expecting minute-scale GPU replica starts from cold weights.

## Follow-ups, with answers

**ITL p95 spikes every few minutes.** Look for long prefills without chunking, preemption storms, or a noisy replica; correlate with context-length distribution of arrivals.

**Prefix cache hit rate near zero.** System prompts differ per request (timestamps, user data early in prompt); restructure prompt so stable prefix comes first, route by prefix hash.

**New model version uses 20% more KV.** Recompute concurrency per replica, adjust admission and replica count before rollout; canary with KV occupancy alarms.

**GPU supply halved for a month.** Protect interactive SLO: shed batch, route easy traffic to smaller model, tighten max_tokens/context quotas, burst to managed API.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: linear GPU maths, non-linear operational pain

Tripling peak starts to 3,600/s at 400 output tokens each demands 1.44M output tokens/s; at the assumed 2,560 tok/s per TP=2 replica that is about 564 replicas, or 1,128 GPUs, with prefill load rising to 5.4M input tokens/s. At $10\times$ — 12,000 starts/s — the requirement is 4.8M output tokens/s, roughly 1,880 replicas and 3,760 GPUs, and 18M input tokens/s of prefill:

$$\text{replicas} = \frac{\text{starts/s} \times \text{output tokens}}{\text{per-replica tok/s at SLO}} = \frac{12{,}000 \times 400}{2{,}560} \approx 1{,}880.$$

The formula is linear; everything around it is not. GPU supply, power and rack networking become the first constraint — 3,760 H100-class GPUs is a datacentre programme with procurement lead times, so capacity planning replaces autoscaling as the control loop, and warm headroom of even 10% is 376 idle GPUs. Second, KV pressure depends on context mix, not starts: if p95 context drifts from 8k toward 16k as agent workloads arrive, per-request KV roughly doubles from the 623 MB average, concurrency per replica halves, and replica count doubles again without traffic changing. Third, failure rate scales with fleet size: at 1,880 replicas, node failures are a daily background event, so drain, quarantine and stream-resume paths must be fully automatic rather than operator-assisted. Fourth, the load balancer's view of queue depth and KV occupancy across thousands of replicas goes stale faster than it can be polled, pushing routing toward hierarchical or gossip-based load signals. Batch backfill also shrinks as a fraction: at $10\times$ interactive load, spare KV is scarcer relative to batch demand, and preemption storms become likelier unless batch admission is capped by absolute KV share.

### Failure drill: a replica pool starts preempting under long-context surge

Monthly in staging, and once per quarter as a controlled production game day on one pool, inject a surge of 32k-context requests at three times the normal long-context share while interactive traffic runs at peak shape. Detection: KV occupancy per replica, preemption rate, TTFT and inter-token latency p95 by pool, queue depth, and prefix-cache hit rate. Thresholds: inter-token p95 above 60 ms for five minutes, preemptions above 1% of running sequences per minute, or TTFT p95 above 700 ms each page the serving on-call. Response: admission control tightens for long-context requests first (429 with retry-after), batch traffic is shed entirely, long-context arrivals are steered to the dedicated pool, and if latency still breaches, max_tokens and context quotas tighten per tenant. Rollback in this context is config: scheduler parameters, chunked-prefill budget and admission thresholds revert to the last known-good set; a bad model version rolls back by traffic-weight shift to the previous replica set. Pass criteria: interactive SLOs recover within 10 minutes, no interactive request is preempted more than once, shed batch jobs resume without data loss, and the post-drill report quantifies how much long-context headroom the pool actually had.

### Rollout and operating plan

Phase 0 (serving team): single-pool TP=2 FP8 deployment behind admission control, shadow traffic from the incumbent path, SLO dashboards on TTFT, inter-token latency, KV occupancy and preemptions. Phase 1 (capacity owner plus product owners): interactive/batch pool split, per-tenant quotas, prefix-aware routing. Phase 2 (model release owner): weekly model rollout by replica replacement with canary weights and automatic rollback on SLO or eval regression. Phase 3 (platform team): long-context pool, speculative decoding where acceptance rates justify it, multi-region capacity with procurement-led planning. Named owners: serving on-call, capacity/procurement owner, model release owner, tenant-quota owner for abuse and fairness. Success gates: p95 TTFT under 700 ms and inter-token p95 under 60 ms at forecast peak, GPU utilisation above 60% at peak without SLO breach, preemption rate below 0.1% of sequences, and cost per million output tokens within 10% of plan. Abort criteria: SLO breach sustained 30 minutes during a rollout step, KV-exhaustion errors reaching interactive tenants, or a model version failing eval gates — each halts traffic shift and returns weight to the previous version.

### Sources

- [Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [vLLM documentation](https://docs.vllm.ai/en/latest/)

## Rubric

KV/throughput maths 30; scheduler/admission design 25; routing and prefix cache 15; rollout/failure handling 15; quantisation/parallelism choices 15.

## 60-90 second closing

"FP8 70B replicas with tensor parallelism across two GPUs, continuous batching with paged KV cache, chunked prefill so long prompts do not stall streaming users, and admission control based on KV headroom. Routing follows queue depth, KV occupancy, and prefix-cache affinity; batch traffic backfills spare capacity and preempts first. Capacity comes from required output tokens per second divided by measured per-replica throughput at SLO — at a hypothetical 480k tokens a second, that arithmetic, plus warm headroom for minute-scale replica starts, is the fleet plan."
