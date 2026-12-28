---
title: Design GPU Inference Fleet Deployment, Capacity & Cost Across Clouds
group: Core System Design
order: 45
---
# Design GPU Inference Fleet Deployment, Capacity & Cost Across Clouds

> Hypothetical teaching numbers for case 45; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Plan GPU capacity for LLM inference across three clouds: forecast demand, choose instance types and commitment levels, place workloads by latency/residency/cost, keep utilisation high without breaking latency SLOs. Objective: cost per million tokens down 25% year over year at equal quality, p95 TTFT SLO held at peak, no single cloud quota able to halt growth. Constraints: GPU supply is rationed by quota and region; demand grows 8%/month with launch spikes; spot capacity is cheap but preemptible; finance wants commitments, engineering wants flexibility.

## Clarifying questions, with assumed answers

- Demand shape? Assume peak 400k output tok/s today, growing 8%/month, diurnal peak/valley 3.5x.
- Model mix? 70B flagship 50% tokens, 8B models 40%, embeddings/rerank 10%.
- SLOs? Interactive TTFT p95 800 ms; batch completion windows in hours.
- Residency? 30% tokens pinned to EU, rest placeable by cost.

## Capacity maths

```text
Flagship: 200k tok/s peak / 2,500 tok/s per H100-class GPU = 80 GPUs
  +30% headroom/failover = ~104 GPUs; at $2.20/GPU-hr committed =
  $229/hr = ~$167k/month for flagship peak capacity
8B tier: 160k tok/s / 12k per GPU = 14 GPUs; embeddings on L4-class: 8 GPUs
Utilisation trap: diurnal 3.5x -> average utilisation of peak-sized fleet
  ~35-40% unless batch backfill and multi-region follow-the-sun routing
Growth: 8%/month compounds to 2.5x in a year; quota requests lead by a quarter
Spot saving: 50-70% discount, preemption 5-15%/day -> batch only, checkpointed
Commitment: 60% base on 1-yr committed, 25% on-demand, 15% spot/batch
  blended rate vs all on-demand: roughly 30-40% saving at same capacity
```

The fleet is sized for peak but paid for around the clock; every design choice — batch backfill, routing across time zones, small-model deflection — is really a utilisation choice.

## API and schema

```text
Internal capacity service:
GET  /capacity/forecast?weeks=12 -> tokens/s by model/region, confidence band
POST /capacity/plan {commitments[], placements[]} -> projected cost/token, risk flags
GET  /fleet/utilisation -> GPU-hours, tokens, cost per M tokens by pool/cloud
POST /routing/policy {weights by cloud/region, latency caps, residency rules}
```

```sql
pools(pool_id, cloud, region, gpu_type, model_tier, commitment_type, hourly_rate)
fleet_nodes(node_id, pool_id, state, model_version, kv_occupancy, tokens_served)
demand_daily(date, model_tier, region, peak_tok_s, avg_tok_s, tokens_total)
cost_ledger(date, pool_id, gpu_hours, cost, tokens, cost_per_m_tokens)
```

Cost per million tokens by pool is the unit metric every placement and commitment decision is judged on.

## Diagram

```text
Demand forecast (peak tok/s by tier/region) -> capacity plan
  -> placement optimiser (cost s.t. residency, latency, quota,
     no cloud >60% of flagship) -> GPU pools across clouds
Request router -> pool by latency + headroom; follow-the-sun shift
Batch/evals backfill troughs + spot (preemptible, checkpointed)
Measured tok/s/GPU per model/quant feeds back into the plan
```

## Architecture

Demand forecasting combines product launches, tenant pipelines, and trend, producing peak tok/s by model tier and region with confidence bands; capacity plan converts tokens to GPUs using measured tokens/s/GPU per model/quantisation/latency class from load tests, not vendor benchmarks. Placement optimiser assigns pools to clouds/regions minimising cost subject to residency, latency (user-to-region RTT), quota ceilings, and a diversification cap (no cloud above 60% of flagship capacity). Routing at request time sends traffic to pools by latency and headroom; follow-the-sun shifting moves placeable load to regions in their valley, raising fleet utilisation.

Workload classes fill valleys: offline batch (evals, synthetic data, backfills) is scheduled into troughs and onto spot, preemptible with checkpointing. Model-tier routing deflects easy requests to 8B models; quantisation (FP8) and speculative decoding raise tokens/s/GPU after eval gates. Fleet operations: node provisioning with pre-pulled weights (70B weights load in minutes; warm pools for flagship), health checks on tokens/s and error rate, drain-before-terminate, driver/CUDA version matrix tested per cloud image.

Procurement rhythm: quarterly quota and commitment reviews with each cloud, using forecast bands; commitments laddered (staggered start dates) so a demand miss does not strand a year of GPUs. Showback to product teams by tokens and tier makes demand owners see marginal cost before launches.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Multi-cloud fleet, committed base + spot batch (recommended) | Quota risk, residency, price leverage | Ops complexity across three stacks |
| Single cloud deep commitment | Best discount, simplest ops | Quota/region failure, negotiating leverage gone |
| Managed APIs, no fleet | Demand uncertain, utilisation would be low | Unit cost at sustained 400k tok/s peak |

## Scaling and failure handling

Region GPU capacity loss: routing shifts placeable traffic, pinned traffic degrades batch first, interactive SLO protected by headroom. Spot preemption storm: batch checkpoints resume elsewhere; interactive never on spot. Demand spike beyond forecast: burst to managed APIs under pre-negotiated rate limits, tighten batch, expedite quota. Forecast miss downward: laddered commitments and batch backfill absorb; renegotiate at quarter boundary with utilisation evidence.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| GPU pools | EC2 P5/G6, EKS | A3/H100, L4 on GKE | ND/NC series on AKS |
| Commitments | Savings Plans / capacity reservations | Committed use discounts | Reserved instances / savings plan |
| Spot | EC2 Spot | Spot VMs | Spot VMs |
| Cost data | Cost Explorer / CUR | Billing export BigQuery | Cost Management export |

Normalise instance names to measured tokens/s and dollars; cloud marketing units do not compare.

## Traps

- Sizing on average demand, then missing TTFT SLO every daily peak.
- Committing 100% for the discount; growth mix shifts and stranded GPUs eat the saving.
- Benchmark tokens/s from vendor slides instead of your prompts, batch sizes, and latency class.
- Interactive traffic on spot to hit a cost target.
- Ignoring weights-load and warm-up time in autoscaling assumptions.

## Follow-ups, with answers

**Finance wants 3-year commitments for maximum discount.** Counter with laddered 1-year commitments plus options; model mix in 3 years is unknowable, show stranded-capacity cost under a 30% demand-miss scenario.

**One cloud offers 40% cheaper GPUs in a far region.** Check RTT against TTFT budget and residency; place batch and placeable async there first, interactive only if latency maths passes.

**Utilisation is 32% despite backfill.** Look at diurnal shape per region, routing weights, and batch backlog depth; if batch demand is insufficient, sell capacity internally via cheaper batch pricing or cut on-demand pool.

**New model doubles tokens/s/GPU.** Re-run capacity plan before renewing commitments; hardware refresh is a chance to shrink fleet, not just grow throughput.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: quota and valleys at three and ten times demand

Tripling peak demand to $1.2$M output tokens/s makes the flagship tier $600{,}000$ tokens/s, or $240$ H100-class GPUs at $2{,}500$ tokens/s each, about $312$ with $30\%$ headroom. At the assumed committed $2.20$ per GPU-hour that is roughly $686$ per hour, near $501{,}000$ per month for flagship peak capacity alone; the $8$B tier needs about $42$ GPUs and embeddings about $24$. At $10\times$ — $4$M output tokens/s peak — flagship alone requires $2{,}000$ GPUs before headroom and about $2{,}600$ with it, roughly $5{,}720$ per hour or $4.18$M monthly at the same rate, plus about $140$ GPUs for $8$B models and $80$ for embeddings. Long before that, quota by cloud and region, power and weights-load time break the plan, and the $3.5\times$ diurnal swing means a peak-sized fleet still idles near $35$–$40\%$ average utilisation unless batch backfill and follow-the-sun routing genuinely move work. Growth at $8\%$ monthly compounds to about $2.5\times$ in a year, so a $3\times$ sensitivity is next year's forecast error, not a thought experiment; commitments must ladder accordingly.

$$GPUs_{flagship} \approx \frac{PeakTokensPerSecond}{TokensPerSecondPerGPU} \times 1.3$$

The $1.3$ headroom factor is where latency SLOs live; removing it to hit a cost target converts every peak into a TTFT incident.

### Failure drill: spot preemption storm plus a regional capacity loss

Combine two rehearsed failures: spot pools lose $15\%$ of batch capacity in an hour while one region's flagship pool is drained for a driver fault. Detection thresholds are pool-level tokens/s per GPU falling $10\%$ below the measured baseline, TTFT p95 approaching the $800$ ms SLO, queue age for interactive requests rising for five consecutive minutes, and preemption rate exceeding the $5$–$15\%$ daily planning band. Routing shifts placeable interactive traffic to healthy regions inside latency and residency caps, EU-pinned load degrades batch first, and checkpointed batch resumes on surviving spot or on-demand capacity. Interactive traffic never lands on spot to recover cost. Rollback is gradual re-admission of the drained region after driver matrix validation and warm-pool weights loading, with canary traffic proving tokens/s before full weight returns. The drill passes if TTFT SLO holds, cost per million tokens for the incident window is reported honestly rather than averaged away, and no commitment decision is made from panic pricing. Forecast bands and quota requests are updated from what the drill revealed.

### Rollout and ownership

Expand in quarterly capacity cycles: refresh demand forecast with confidence bands, load-test measured tokens/s per model and quantisation, place pools under residency, latency and no-cloud-above-$60\%$ constraints, then commit in laddered tranches. Capacity engineering owns forecast and placement, inference platform owns serving efficiency and routing, finance owns commitment structure, and product teams own demand signals and showback response. Success is cost per million tokens falling toward the $25\%$ yearly improvement goal while TTFT p95 holds at peak, utilisation rises above the $35$–$40\%$ trap through backfill, and quota headroom covers at least one quarter of growth. Abort or defer a commitment if utilisation stays near $32\%$ despite backfill, if a new model generation is about to double tokens/s per GPU, or if demand-miss scenarios strand more capacity than the discount saves. Managed-API burst contracts are negotiated before launch spikes, with rate limits tested, so overflow is a routing policy rather than an emergency purchase.

Model-mix sensitivity can invalidate a sound fleet plan faster than demand growth. If flagship share rises from half of tokens to two thirds because a product launch defaults to the largest model, GPU needs jump without any change in total tokens, and deflection to $8$B models becomes a product decision with quality evidence. Routing defaults, tier pricing and launch reviews therefore belong inside capacity governance, not beside it.

### Sources

- [vLLM inference engine documentation](https://docs.vllm.ai/en/latest/)
- [Kubernetes GPU scheduling documentation](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)

## Rubric

Token-to-GPU capacity maths 25; utilisation strategy 25; commitment/spot economics 20; placement constraints 15; failure and quota risk 15.

## 60-90 second closing

"Convert forecast tokens per second to GPUs using measured throughput per model and latency class, commit roughly 60% as base across clouds with a diversification cap, run on-demand for growth and spot only for checkpointed batch. Follow-the-sun routing and batch backfill attack the real enemy: a peak-sized fleet idling at 35% average utilisation. Every pool reports cost per million tokens, commitments are laddered quarterly against forecast bands, and burst to managed APIs is pre-negotiated so a launch spike is a routing decision, not an outage."
