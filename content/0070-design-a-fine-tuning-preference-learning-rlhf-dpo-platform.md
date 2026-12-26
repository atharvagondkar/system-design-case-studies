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
