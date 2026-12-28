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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: hit rate is a share, false hits are a count

At $3\times$ traffic the suite sees 19.5M requests/day with peak near 1,230 req/s; at $10\times$, 65M/day and about 4,100 req/s. Eligible traffic scales from 3.575M/day to 10.7M and 35.75M. If the 25% hit rate on eligible traffic held, avoided LLM calls rise from 894k/day to 2.68M and 8.94M, and gross saving at $0.012/call from $10.7k/day to roughly $32k and $107k/day. Cache infra at $2.9k/day would not scale linearly — embedding inference and ANN search do scale with lookups (eligible peak rises from ~226/s to ~2,255/s at $10\times$), so assume infra reaches perhaps $15–20k/day; the margin still widens.

$$\bar{L}=(1-h_e)\,L_{\text{LLM}}+h_e\,L_{\text{cache}},\qquad h_e=0.55\times0.25\approx0.14$$

That equation exposes the uncomfortable point: hits are only about 14% of all requests, so mean latency barely moves and p95 is still determined by the miss path. The p95-under-1.8s objective therefore depends on streaming, fast-model routing and context trimming for misses, not on the cache alone — at any scale. What breaks first is absolute error volume. A stale-answer rate at the 0.5% guardrail is ~4,470 wrong answers/day today; at $10\times$ the same rate is ~44,700/day, each potentially screenshot-able. Audit sampling must grow in absolute terms to keep the same confidence interval per domain, and the shadow auditor's regeneration cost stops being negligible. Second, the index: 2.1M entries at ~9 GB becomes ~21M entries and ~90 GB if distinct questions scale with traffic, forcing sharding by tenant/domain earlier and making embedding-model upgrades a multi-day dual-write. Third, invalidation fan-out: a single pricing-document update purging entries by source tag touches $10\times$ the entries, and purge lag becomes the freshness bottleneck. Hit rate itself likely falls as growth brings long-tail questions, so plan on the 8% break-even being tested from above.

### Failure drill: stale pricing answers after a document update

Scenario: a pricing page changes, the invalidation event is dropped by a consumer lagging during a deploy, and the semantic cache keeps serving last month's prices at cosine $\geq 0.93$ because the questions barely changed. Detection: the shadow auditor's divergence rate for the pricing domain exceeds 2% over a rolling hour (against the 0.5% stale guardrail), source-version mismatches appear in sampled hits, and hit rate for pricing jumps abnormally because fresh questions match stale entries. Response: the cache on-call purges by source-document tag, disables semantic hits for the pricing content class (exact cache and fresh generation continue), and forces re-admission only from post-update generations. Rollback is therefore per-domain and does not sacrifice the whole cache. Pass criteria: purge completes within 15 minutes of detection, auditor divergence returns under 0.5% for two consecutive hours, no cross-tenant entries are found in the post-incident sample, and the dropped-event path gains a dead-letter alarm plus a periodic source-version sweep before the domain re-enables.

### Rollout and operating plan

Phase 0 (ML engineer + support-domain owner): build labelled paraphrase/near-miss pairs per domain; gate is false-hit rate under 0.3% at the chosen threshold, with entity-bearing questions excluded by construction. Phase 1 (platform engineer): exact cache everywhere eligible, semantic cache in shadow — lookups logged, answers not served — for two weeks to measure would-be hit and false-hit rates on live traffic. Phase 2 (platform + product): serve semantic hits for FAQ/support domains at cosine $\geq 0.93$, pricing-class TTLs in minutes, auditor sampling at a rate sized per domain. Phase 3: loosen thresholds domain by domain only with audit evidence; precompute head questions. Success gates: p95 under 1.8s, hit rate at least 25% of eligible, stale rate under 0.5%, zero cross-tenant leakage in audits. Abort triggers: false-hit rate above 0.3% in any domain reverts that domain to shadow; a leakage finding disables semantic serving globally pending review. Owners named per domain sign threshold changes, because a global threshold is exactly the trap this design avoids.

### Sources

- [Bang & Feng, GPTCache: An Open-Source Semantic Cache for LLM Applications (NLP-OSS 2023)](https://aclanthology.org/2023.nlposs-1.24.pdf)
- [Redis documentation, Vector search](https://redis.io/docs/latest/develop/ai/search-and-query/query/vector-search/)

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
