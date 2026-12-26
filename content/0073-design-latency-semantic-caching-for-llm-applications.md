---
title: Design Latency & Semantic Caching for LLM Applications
group: AI System Design
order: 73
---

# Design Latency & Semantic Caching for LLM Applications

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

An LLM application suite has p95 latency of 4.8 s and repeated similar questions. Design latency optimisation with semantic caching: tiered caches, safe similarity thresholds, invalidation, and streaming — without serving stale or cross-user answers.

**Objective.** North-star: p95 latency under 1.8 s and cache hit rate 25% on eligible traffic (hypothetical). Guardrails: stale-answer rate under 0.5% on audit, zero cross-tenant cache leakage, quality parity on cached vs fresh answers.

## Clarifying questions (with the answers assumed)

- **Which traffic is cacheable?** FAQ/support/search-style questions with stable answers; exclude personalised, transactional and time-sensitive queries by policy tag.
- **Freshness tolerance per domain?** Product docs hours, pricing minutes, status never — TTLs set per content class.
- **Similarity risk appetite?** High threshold (cosine >=0.93) initially; loosening requires audit evidence.

## Capacity exhibit

Start from demand, not from a diagram for “Design Latency & Semantic Caching for LLM Applications”. These hypothetical volumes drive every later choice about queues, fleets and review staffing.

| Quantity | Value | Derivation |
|---|---|---|
| Traffic | 6.5M requests/day, 55% cache-eligible (hypothetical) | Peak 410 req/s |
| Latency budget | Cache lookup p95 60 ms vs LLM p95 4.8 s | Embedding 25 ms + vector search 35 ms |
| Hit economics | 25% hit on eligible = 894k avoided LLM calls/day | At $0.012/call saves ~$10.7k/day |
| Cache size | 2.1M entries, 1,024-dim embeddings + payload | ~9 GB hot tier with metadata |

## Diagram

```text
Request -> exact cache (normalised prompt hash) --hit--> answer
  -> semantic cache (embedding + tenant/language/policy filters)
     |- hit (admission-checked, no PII/personalised spans) -> answer
     |- miss -> LLM (streaming) -> quality check -> cache admission
Invalidation bus: doc/policy updates purge entries by source tag
Shadow auditor samples hits, regenerates, scores divergence
```

## Architecture

Components for “Design Latency & Semantic Caching for LLM Applications” are split by latency and trust boundary; each box below has one job and a measurable failure mode.

- Exact cache first (normalised prompt hash) for deterministic repeats; semantic cache second with embedding similarity plus metadata filters (tenant, language, policy version, content class).
- Cache admission policy: only responses passing quality checks (grounding, no refusal, no PII) are stored; personalised spans block admission.
- Invalidation bus: document/policy updates emit events that purge affected entries by source-document tag; TTLs as backstop per class.
- Latency stack beyond cache: streaming first token under 400 ms, speculative routing to fast model for simple queries, context trimming, provider region pinning.
- Shadow auditor samples cache hits, regenerates fresh answers, and scores divergence to tune thresholds per domain.

## Data and model design

Similarity is not equivalence: 'refund for order A' vs 'order B' embed closely but must never share answers — entity extraction blocks caching when identifiers differ. Thresholds tuned per domain from labelled pairs (paraphrase vs near-miss). Cached payload stores citations and generation metadata so a hit can be audited and purged by source. Embedding model version is part of the key; upgrades dual-write then cut over.

## Evals, safety and observability

Offline: labelled pair set measures false-hit rate at candidate thresholds; gate false-hit <0.3% before launch per domain. Online: hit rate, latency percentiles, stale-answer audit (fresh regeneration divergence), user feedback on cached answers. Alert when hit rate jumps abnormally — often a sign of threshold or keying bugs, not success.

## Cost exhibit

Cache infra (vector store, embedding inference) ~$2.9k/day; avoided LLM spend ~$10.7k/day; latency improvement lifts completion/conversion in support deflection terms. Net saving ~$7.8k/day at target hit rate; below 8% hit rate the semantic tier barely pays and exact cache plus routing should carry the design.

## Recommendation and phased rollout

**Recommendation.** Ship exact cache plus high-threshold semantic cache for eligible domains only. Phase 1: labelled paraphrase/near-miss pairs per domain; gate false-hit rate under 0.3% at chosen thresholds. Phase 2: admission policy, entity checks and invalidation bus live; shadow auditor regenerates sampled hits. Phase 3: threshold loosening per domain only with audit evidence; precompute head questions. Report hit rate, false-hit rate, staleness and latency together — hit rate alone is not a success metric.

## Alternates — and when each wins

- Exact-match cache only: wins on safety and simplicity; loses most hit rate where users paraphrase.
- Precompute answers for top-N questions offline: wins for stable FAQ head; loses on long tail and freshness unless regeneration pipeline is disciplined — often combined with semantic cache for tail.

## Scaling and failure handling

Hot entries replicate per region; vector index shards by tenant/domain to keep search latency flat. Cache stampede protection: single-flight regeneration for expired popular entries. During provider outage, cache serves eligible traffic with staleness banner policy per class — graceful degradation by design.

## Cloud deployment (AWS / GCP / Azure)

AWS: ElastiCache/Redis with vector search, Bedrock embeddings. GCP: Memorystore + Agent Platform Vector Search. Azure: Azure Managed Redis (vector search; verify current module support), Azure OpenAI embeddings. Keep cache keys and policy tags cloud-neutral; the vector store is replaceable, the admission/invalidation logic is the asset.

## Traps that fail this case

- One global similarity threshold across domains with different risk.
- Caching answers containing user-specific data or identifiers.
- No invalidation path when source docs change — TTL-only freshness.
- Measuring hit rate without false-hit and staleness audits.

## Interview follow-ups

**A wrong cached answer goes viral — response?** Purge by entry and source tag, identify admission/threshold cause, add near-miss pairs to labelled set, tighten domain threshold until audit clears.

**How do you handle multi-turn context?** Cache only first-turn or context-free sub-questions; conversational state makes most later turns ineligible.

**Embedding model upgrade?** Dual-index with versioned keys, backfill hot entries, cut over when hit-rate parity proven.

**Personalisation vs cache tension?** Cache the shared core answer, personalise presentation layer separately; never cache the merged result.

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

Semantic caching is a correctness problem wearing a latency costume: admission policy, entity checks, invalidation and false-hit audits matter more than the vector store. Hit rate times avoided cost, minus stale-answer risk, is the equation to report weekly.
