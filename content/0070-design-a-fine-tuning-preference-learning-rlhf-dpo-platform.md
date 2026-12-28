---
title: Design a Fine-Tuning & Preference-Learning (RLHF/DPO) Platform
group: AI System Design
order: 70
---

# Design a Fine-Tuning & Preference-Learning (RLHF/DPO) Platform

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A platform team must support fine-tuning and preference learning (SFT, DPO/RLHF-style) for several product models: data curation, GPU scheduling, training runs, checkpointing, evaluation gates and safe promotion to serving.

**Objective.** North-star: idea-to-evaluated-checkpoint under 5 days for a standard SFT+DPO run. Guardrails: no checkpoint promoted without eval gates and safety suite pass; GPU utilisation above 65% on the training fleet; every run reproducible from config + data snapshot.

## Clarifying questions (with the answers assumed)

- **Which model sizes and methods?** 7-70B open models; SFT and DPO primary, PPO only where reward modelling justifies complexity.
- **Where does preference data come from?** Human annotation, production feedback with consent, and synthetic pairs filtered by verifier models.
- **Serving handoff?** Promoted checkpoints export to the inference platform with model card and eval report attached.

## Capacity exhibit

Start from demand, not from a diagram for “Design a Fine-Tuning & Preference-Learning (RLHF/DPO) Platform”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Runs | ~90 training runs/month, 12 concurrent max (hypothetical) |  |
| GPU fleet | 256 H100s; a 70B SFT run uses 64 GPUs x 18 h | DPO run 32 GPUs x 6 h |
| Data | Preference pairs 400k per flagship run | Human-labelled 60k, synthetic filtered 340k |
| Checkpoint storage | 70B bf16 = 140 GB per checkpoint | Keep 3 per run plus promoted; lifecycle to cold storage |

## Diagram

```text
Data service: versioned SFT/preference sets (dedup, decontaminate)
  -> training orchestrator (gang-scheduled GPUs, preemption policy)
  -> trainer (full FT / LoRA, packing, checkpoint restart)
  -> eval harness (capability/safety/product) -> promotion gate
Preference loop: reward/verifier scoring -> pairs -> DPO run
```

## Architecture

Components for “Design a Fine-Tuning & Preference-Learning (RLHF/DPO) Platform” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Data service versions datasets (SFT mixes, preference pairs) with dedup, PII/toxicity filtering, decontamination against eval sets, and mixture-ratio config as code.
- Training orchestrator schedules gang-scheduled GPU jobs with preemption policy: experiments preemptible, flagship runs protected; spot capacity for sweeps.
- Trainer stack supports full fine-tune and LoRA/QLoRA, sequence packing, gradient checkpointing, and automatic restart from last checkpoint on node failure.
- Eval harness runs capability, safety, refusal-calibration and product-task suites on every candidate checkpoint; results gate promotion in the model registry.
- Preference pipeline: reward/verifier scoring, pair construction with margin thresholds, and human audit sample of synthetic pairs before training.

## Data and model design

DPO beta, reference model choice and pair margin distribution are first-class config because they drive style drift and length bias. Length-controlled win-rate evaluation prevents the classic failure where DPO teaches verbosity. Data mixture ablations tracked so a regression can be traced to a dataset version, not folklore. Human preference labels carry annotator agreement stats; low-agreement slices get guideline fixes, not more volume.

## Evals, safety and observability

Gates: product-task suite improvement or parity, safety suite no regression beyond noise, general capability (MMLU-style + reasoning) drop <1 point, length-controlled human win rate on 500 prompts. Shadow deployment at 1% traffic with task-success and refusal-rate monitoring before full promotion. Every promoted model ships a card: data versions, hyperparams, eval deltas, known weaknesses.

## Cost exhibit

Fleet 256 H100s at blended $1.90/GPU-hr reserved/spot mix = ~$355k/month; at 65% utilisation, effective $2.92 per used GPU-hr. A flagship SFT+DPO cycle (64x18 + 32x6 = 1,344 GPU-hr) costs ~$3.9k compute; human preference data at $1.20/pair x 60k = $72k dominates — data quality, not GPUs, is the budget line to defend.

## Recommendation and phased rollout

**Recommendation.** Standardise SFT+DPO with versioned data, gated promotion and length-controlled evaluation. Phase 1: data service with decontamination and mixture config; reproduce one existing model end-to-end. Phase 2: preference pipeline with verifier-filtered synthetic pairs plus human audit sample; gate on win-rate and safety suites. Phase 3: self-serve runs with GPU quotas and preemption classes. Human preference data budget is protected because it dominates cost and quality; GPU efficiency work targets utilisation above 65% before fleet expansion.

## Alternates — and when each wins

- LoRA-only fine-tuning service: wins for many small product adaptations on shared base models; loses where deep behaviour change or full-model quality is required.
- Vendor fine-tuning APIs: win for speed and no GPU ops; lose on data control, DPO customisation, reproducibility and per-token serving lock-in at scale.

## Scaling and failure handling

Bottleneck shifts from GPUs to eval throughput and data curation as runs multiply; eval harness parallelises across inference GPUs with cached generations. Checkpoint I/O throttled to avoid storage storms when 12 runs save simultaneously. Queue fairness: per-team GPU quotas with borrowing when idle.

## Cloud deployment (AWS / GCP / Azure)

AWS: SageMaker HyperPod / EKS with FSx for Lustre, S3 checkpoints. GCP: Agent Platform (formerly Vertex AI) training, GKE with TPU/GPU, GCS. Azure: Azure ML / AKS, Blob + Azure Managed Lustre. Keep training code framework-standard (PyTorch) so fleet placement follows GPU availability and price across clouds.

## Traps that fail this case

- Contaminating eval sets with training data and celebrating fake gains.
- DPO on unfiltered synthetic pairs, amplifying verifier biases and verbosity.
- No length control in win-rate evals.
- Promoting on aggregate scores while a safety slice regresses.

## Interview follow-ups

**DPO model gets more verbose and sycophantic — fix?** Length-controlled evals, margin filtering, lower beta or add SFT regularisation data; check pair construction for style confounds.

**GPU queue starves small teams?** Quotas with preemption classes and idle borrowing; publish wait-time SLOs.

**How do you reproduce a run from three months ago?** Config, data snapshot IDs, code commit and seed stored in registry; rerun tolerance defined for nondeterministic kernels.

**When is PPO worth it over DPO?** When online exploration or multi-step reward matters and you can afford reward-model ops; otherwise DPO's stability wins.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: data and evaluation saturate long before the GPU fleet

Hold the fleet at 256 H100s and the flagship cycle at 1,344 GPU-hours (64 GPUs $\times$ 18 h SFT plus 32 $\times$ 6 h DPO). Usable capacity at the 65% utilisation guardrail is:

$$256\times730\times0.65\approx121{,}472\ \text{used GPU-hours/month}$$

or roughly 90 flagship-equivalent cycles/month if nothing else ran — which is precisely the current 90 runs/month, except real runs are mostly smaller than flagship, so today's queue works only because the mix is heterogeneous. At $3\times$ demand, 270 runs/month with up to 36 concurrent, the same fleet either triples queue wait (breaking the five-day idea-to-evaluated-checkpoint objective) or needs roughly 768 GPUs at about \$1.07M/month; at $10\times$, 900 runs/month and 120 concurrent, roughly 2,560 GPUs and about \$3.55M/month at the blended \$1.90/GPU-hour. Those are purchasable numbers. The unpurchasable ones scale with run count, not GPU count.

Human preference data is the clearest: 60k human-labelled pairs at \$1.20 is \$72k per flagship run, dwarfing its \$3.9k of compute. If flagship-style runs scale with total runs, annotation spend and annotator capacity — including agreement auditing and guideline fixes for low-agreement slices — become the budget and the bottleneck, and the temptation to substitute unfiltered synthetic pairs grows exactly as verifier bias risk does. Checkpoint storage follows: keeping three 140 GB checkpoints per 70B run is 420 GB per run, so 90 runs/month is an upper bound near 37.8 TB/month of retained checkpoints before cold-storage lifecycle, rising toward 113 TB at $3\times$ and 378 TB at $10\times$ if model size mix held. Worse, simultaneous saves collide: 12 concurrent runs checkpointing at once move about 1.68 TB in one wave; 120 concurrent runs move roughly 16.8 TB, turning storage bandwidth into a training-throughput tax unless saves are staggered and throttled. Finally, evaluation: every candidate needs capability, safety, refusal-calibration and product suites plus a 500-prompt length-controlled human win-rate read, so eval throughput and human raters, not trainers, set the promotion rate at scale.

### Failure drill: DPO learns verbosity and the aggregate score applauds

Scenario: a new synthetic-pair pipeline quietly favours longer, more confident-sounding answers; the DPO run's raw win rate climbs, product-task scores hold, but length-controlled win rate is flat and refusal calibration on borderline prompts drifts toward over-compliance. Detection is designed into the gates: length-controlled human evaluation on 500 prompts, safety-suite slice reporting rather than aggregates, response-length distribution monitoring in shadow deployment at 1% traffic, and pair-margin/length-correlation statistics computed before training starts. In the drill, a deliberately length-confounded pair set must be caught either at pair-construction audit or at the promotion gate — promotion on aggregate score alone is the failure being tested. Response: the checkpoint is blocked in the registry, serving stays on the previous promoted model, the pair set is rebuilt with margin filtering and length-matched sampling, and the rerun uses stronger SFT regularisation data or a lower effective step count, with beta and reference-model choice reviewed as config, not folklore. Pass criteria: the confounded checkpoint never reaches shadow traffic beyond the drill's controlled slice, the blocking gate cites the length-controlled metric explicitly, rollback to the prior checkpoint is a registry operation completed in under an hour, and the incident produces a permanent pair-construction check.

### Operating plan: quotas, data budgets and promotion discipline

The platform lead owns the orchestrator, GPU quotas and preemption classes; the data lead owns versioned SFT/preference sets, decontamination and annotator quality; the eval lead owns capability/safety/product suites and length-controlled win-rate methodology; product model owners own promotion decisions for their models within the gates. Roll out self-serve access team by team, each first reproducing an existing model end-to-end from config plus data snapshot before receiving quota. Gates for widening access: GPU utilisation above 65% without queue-wait SLO breaches for small teams, every promoted checkpoint carrying a model card with data versions and eval deltas, safety suite no regression beyond noise, general-capability drop under one point. Abort or freeze a team's quota expansion if a checkpoint is promoted around a gate, if eval contamination is found in a training set, or if human-data spend grows without corresponding win-rate improvement — that pattern means buying labels instead of fixing guidelines. Monthly review tracks cost per evaluated checkpoint, split into compute, human data and evaluation, so the dominant line is never a surprise.

### Sources

- [Rafailov et al., Direct Preference Optimization (arXiv:2305.18290)](https://arxiv.org/abs/2305.18290)
- [Hugging Face TRL documentation](https://huggingface.co/docs/trl/index)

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

Treat preference data as the expensive asset and GPUs as schedulable commodity. Versioned data, gated promotion and length-controlled evaluation separate a platform from a pile of training scripts; cost per evaluated checkpoint is the number to manage.
