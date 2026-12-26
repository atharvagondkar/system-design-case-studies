---
title: Design AI Content Moderation at Platform Scale
group: AI System Design
order: 63
---

# Design AI Content Moderation at Platform Scale

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A consumer platform ingests text posts, images and short video across 40 languages and must stop policy-violating content before it spreads, while keeping false removals low enough that creators do not churn. Enforcement ranges from silent downranking to removal and account strikes, with an appeals path.

**Objective.** North-star: violating impressions per 1,000 views below 0.5. Guardrails: false-removal rate under 0.3% of actions, p95 decision latency 800 ms for text at upload, appeal overturn rate tracked weekly by policy area.

## Clarifying questions (with the answers assumed)

- **Pre-publication or post-publication?** Text and known-hash media pre-publication; novel video post-publication with distribution held until scored.
- **Which policies are zero-tolerance vs judgement calls?** CSAM/terror hashes zero-tolerance and auto-remove; harassment, misinformation and borderline nudity are scored with human review bands.
- **What does a wrong decision cost each way?** A missed viral violation costs trust and advertiser risk; a wrong removal costs creator revenue, so thresholds differ by reach tier.

## Capacity exhibit

Size the system for “Design AI Content Moderation at Platform Scale” before choosing components. The exhibit below uses labelled hypothetical volumes; replace them with measured traffic in a real interview and recompute the same way.

| Quantity | Value | Derivation |
|---|---|---|
| Uploads | 48M items/day (hypothetical) | 35M text, 9M images, 4M videos; peak factor 2.8x over daily mean |
| Peak ingest | ~1,560 items/s | 48M/86,400 x 2.8 |
| Human review queue | 1.9% of items = 912k/day | Score band 0.35-0.85 routed to reviewers; above 0.85 auto-action |
| Reviewer capacity | ~1,754 reviewers/shift-equivalent | 912k x 45 s = 11,400 hrs / 6.5 productive hrs, before tiering cuts it (below) |

## Diagram

```text
Upload -> ingest gateway (normalise, EXIF strip, hash checks <20ms)
  -> tier-1 classifiers score everything
  -> policy engine (score + reach/account context, versioned config)
     |- clear -> allow        |- zero-tolerance/high -> auto-action
     |- uncertain band -> large multimodal model / human review
Video: frame+transcript sampling; viral velocity triggers re-score
Appeals -> evidence bundle -> overturns feed labelled data (24h)
```

## Architecture

The “Design AI Content Moderation at Platform Scale” architecture separates the fast path from the judgement path, so expensive or human steps only touch the traffic that needs them.

- Ingest gateway normalises media, strips EXIF, computes perceptual hashes (PhotoDNA-style) and exact hashes checked against known-bad lists in under 20 ms.
- Tier-1 cheap classifiers (distilled transformer for text, small CNN for image frames) score everything; only the uncertain band escalates to a large multimodal model, cutting GPU spend roughly 12x.
- Policy engine maps scores plus context (account history, reach velocity, reports) to actions: allow, downrank, age-gate, remove, strike — thresholds are versioned config, not code.
- Video path samples 1 frame/2 s plus audio transcript; a viral-velocity trigger re-scores content whose views/hour crosses 50k.
- Appeals service re-queues with full evidence bundle; overturns feed a labelled dataset within 24 h.
- Every decision writes an immutable audit record: model version, scores, policy version, reviewer ID if any.

## Data and model design

Feature store holds account age, prior strikes, follower count and report rate with point-in-time correctness for training. Training data mixes human labels, appeal outcomes and synthetic edge cases per language; low-resource languages get multilingual embeddings plus native-speaker review rather than machine-translated labels, which silently import English policy nuances. Labels carry policy-version tags so a policy change does not poison older training rows.

## Evals, safety and observability

Offline: per-policy precision/recall on a frozen 200k-item gold set, sliced by language and media type; launch gate is recall >=0.92 on zero-tolerance classes at precision >=0.98. Online: sampled human audit of 5,000 decisions/day estimates prevalence and false-removal rate; shadow mode for two weeks before any threshold change. Drift alarms fire when score distribution PSI exceeds 0.2 or a language slice's overturn rate doubles.

## Cost exhibit

Tier-1 inference at $0.0004/item x 48M = $19.2k/day; escalated 6% to large model at $0.006 = $17.3k/day. Human review dominates: after auto-action bands and duplicate-hash suppression, 380k reviews/day x $0.55 loaded = $209k/day. Total ~$246k/day, i.e. $5.10 per 1,000 items moderated; reviewer tooling that cuts handling time 45 s to 35 s saves ~$46k/day, more than any model optimisation.

## Recommendation and phased rollout

**Recommendation.** Ship the tiered design with auto-action above 0.85, human band 0.35-0.85, and distribution hold for novel video. Phase 1 (weeks 1-6): hash matching plus tier-1 classifiers in shadow mode, measuring prevalence and false-removal on the daily audit sample. Phase 2: enable auto-action for zero-tolerance and spam classes only; harassment/misinformation stay human-banded until per-language overturn rates are stable for four weeks. Phase 3: expand auto-action by policy area where precision exceeds 98% in audit, and reinvest reviewer savings into low-resource language coverage. Gate each phase on violating-impressions rate and false-removal rate jointly; a phase that improves one by worsening the other beyond guardrail does not advance.

## Alternates — and when each wins

- All-human review for everything above a low threshold: wins only for small platforms under ~1M items/day where reviewer cost beats ML platform fixed cost.
- Fully automated with no human band: wins for hash-matched and spam classes where precision exceeds 99.5%; loses on harassment/misinformation where context flips labels and appeal overturns spike.

## Scaling and failure handling

Bottleneck is reviewer throughput during viral events, not inference: a 10x spike in one policy area saturates queues, so priority = expected harm (reach velocity x severity) and low-severity queues degrade to downrank-only. Kafka partitions by content ID; classifier fleet autoscales on queue lag, with spot capacity for video frame extraction.

## Cloud deployment (AWS / GCP / Azure)

AWS: S3 + Rekognition-style custom models on SageMaker endpoints, MSK for ingest, DynamoDB for decision audit. GCP: Pub/Sub + Agent Platform (formerly Vertex AI), BigQuery for prevalence analytics. Azure: Event Hubs + Azure AI Content Safety as tier-1 with custom models behind AKS. In all three, keep hash-list matching in-region for legal reporting duties.

## Traps that fail this case

- Optimising aggregate accuracy while a low-resource language slice fails silently.
- Training on reviewer labels without appeal outcomes, baking in reviewer bias.
- Auto-removing at one global threshold regardless of creator reach or policy severity.
- Letting report brigading trigger removal — reports are a signal, never a verdict.

## Interview follow-ups

**How do you handle a new viral harmful format?** Hash and cluster near-duplicates from confirmed cases within hours, ship a temporary rule plus targeted classifier, then fold into training data with a dated policy version.

**How do you prove fairness across languages?** Publish per-language false-removal and overturn rates from the daily audit sample; block launches where any slice regresses >20% relative.

**What if reviewers disagree with each other?** Measure inter-rater agreement per policy; below kappa 0.6 the policy guidance, not the reviewers, gets rewritten and gold examples added.

**How do you stop adversaries probing thresholds?** Return coarse reason codes, jitter borderline actions with downranking, and monitor accounts whose content clusters just below thresholds.

## Scoring rubric

| Dimension | What earns full marks |
|---|---|
| Problem framing | Constraints, objective and guardrails stated with numbers before components |
| Capacity maths | Peak load, storage and human capacity derived, not asserted |
| Architecture | Trust/latency boundaries clear; failure modes per component named |
| Evals and safety | Offline gates, online audits and slice metrics defined |
| Economics | Cost per successful outcome with the dominant cost identified |
| Trade-offs | Alternates with explicit win conditions; traps avoided |

## 60–90 second closing

The design spends compute where uncertainty lives: cheap models clear the obvious 94%, humans judge the contested band, and audit sampling keeps both honest. Cost per 1,000 items and violating-impressions rate move together on one dashboard, so threshold changes are economic decisions, not vibes.
