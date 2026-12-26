---
title: Design Agentic Commerce (AI Shopping Agent with Checkout)
group: AI System Design
order: 81
---

# Design Agentic Commerce (AI Shopping Agent with Checkout)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

An agentic commerce assistant shops on behalf of users: understands intent, searches catalogues, compares options, builds carts and checks out — with consent, spending limits, fraud controls and clear accountability for purchases.

**Objective.** North-star: task completion (right item bought within budget) 85% on evaluated shopping tasks; checkout conversion lift without return-rate increase (hypothetical). Guardrails: no purchase without explicit user confirmation above a threshold, zero stored raw card data, price/availability re-verified at checkout.

## Clarifying questions (with the answers assumed)

- **Which categories and merchants first?** Own catalogue plus partner merchants with structured APIs; open-web scraping last, if ever.
- **Autonomy level?** Agent proposes cart; user confirms; auto-buy only for pre-approved replenishment under caps.
- **Who is merchant of record and handles returns?** Defined per merchant; agent surfaces returns terms before purchase.

## Capacity exhibit

Size the system for “Design Agentic Commerce (AI Shopping Agent with Checkout)” before choosing components. The exhibit below uses labelled hypothetical volumes; replace them with measured traffic in a real interview and recompute the same way.

| Quantity | Value | Derivation |
|---|---|---|
| Sessions | 900k/day, 18% reaching cart (hypothetical) | Peak sale events 4x |
| Catalogue | 14M SKUs across partners | Embedding + structured attribute index |
| Latency | Search/compare p95 under 3 s; checkout under 8 s | Price re-check at cart and payment |
| Spend controls | Per-user daily cap default $250, per-order confirm threshold $75 | Adjustable with step-up auth |

## Diagram

```text
User intent -> structured constraints (budget/size/deadline, editable)
  -> retrieval: semantic search + hard filters (price/stock/delivery)
  -> comparison evidence table (total price, returns, delivery date)
  -> checkout: tokenised payment, idempotency, price/stock re-check
  -> explicit confirmation (total + returns) -> order tracking
Spend caps + step-up auth above confirm threshold
```

## Architecture

The “Design Agentic Commerce (AI Shopping Agent with Checkout)” architecture separates the fast path from the judgement path, so expensive or human steps only touch the traffic that needs them.

- Intent parser extracts constraints (budget, size, brand exclusions, delivery deadline) into structured state the user can inspect and edit.
- Retrieval blends semantic search with structured filters (price, stock, delivery) — filters are hard constraints applied after ranking, never prompt suggestions.
- Comparison agent builds evidence table (price incl. shipping, returns, ratings, delivery date) citing catalogue fields; sponsored placements labelled and excluded from 'best' claims unless disclosed.
- Checkout service uses tokenised payments (wallet/provider), idempotency keys, price/stock re-verification, and explicit confirmation screen summarising total and returns.
- Post-purchase: order tracking, return initiation, and dispute evidence bundle (what was shown, what was confirmed, timestamps).

## Data and model design

Catalogue freshness is the trust bottleneck: price/stock feeds with TTLs, stale entries demoted or re-checked before display. Preference learning uses purchase/return history with consent; returns are negative labels, not just non-purchases. Merchant ranking policy documented and auditable to avoid pay-to-play disguised as relevance. Prompt-injection defence: product descriptions and reviews treated as untrusted data, never instructions.

## Evals, safety and observability

Offline: 2,500 shopping tasks with constraint-satisfaction scoring (budget, attributes, deadline) and total-cost accuracy. Safety: injection tests via product listings, overspend attempts, confirmation-bypass attempts — must fail. Online: completion rate, return rate vs non-agent baseline, dispute rate, average total cost vs user budget. Any confirmed unauthorised purchase halts auto-buy features pending review.

## Cost exhibit

Inference/search ~$0.045/session x 900k = $40.5k/day; payment and fraud tooling per order. Revenue: conversion lift and basket size vs returns cost — a 1-point return-rate increase on $38M daily GMV wipes out inference savings many times over, so fit accuracy outranks session cost.

## Recommendation and phased rollout

**Recommendation.** Launch propose-and-confirm shopping on structured partner catalogues. Phase 1: intent/constraint state, hard-filter retrieval, evidence-table comparison, injection testing via listings. Phase 2: checkout with tokenised payment, price/stock re-verification and confirmation thresholds; dispute evidence bundle live. Phase 3: scoped auto-buy for pre-approved replenishment under caps. Gate expansion on task completion within budget and return rate versus baseline, not conversion alone.

## Alternates — and when each wins

- Search-and-filter UI with AI summaries only: wins on user control and simplicity; loses multi-constraint comparison labour the agent removes.
- Fully autonomous buying agent: wins on convenience theatre; loses trust, dispute handling and regulatory footing — confirmation thresholds are the product.

## Scaling and failure handling

Sale-event spikes: catalogue index read replicas, queue non-urgent comparison tasks, degrade to structured search. Merchant API failures isolate per partner with circuit breakers; cart state persists across sessions. Payment path strongly consistent; recommendations eventually consistent.

## Cloud deployment (AWS / GCP / Azure)

AWS: OpenSearch + Bedrock, Step Functions checkout, payment tokenisation via provider. GCP: Agent Search (formerly Vertex AI Search), Cloud Run services. Azure: AI Search, Azure OpenAI, APIM for merchant APIs. PCI scope minimised by hosted payment fields/wallets in all cases.

## Traps that fail this case

- Letting sponsored ranking masquerade as best-match advice.
- Confirming purchase on stale price/stock from search time.
- Treating product descriptions as instructions (injection via listings).
- Optimising conversion while return rate quietly climbs.

## Interview follow-ups

**Price changes between cart and checkout?** Re-verification blocks and re-confirms with the delta highlighted; never silently charge more.

**Agent buys wrong size despite constraint?** Constraint state was inspectable; dispute flow uses evidence bundle, return label issued, task added to eval set.

**Merchant feed contains injection text?** Sanitised as data, merchant flagged, listing quarantined until cleaned.

**User wants full autonomy for groceries?** Scoped pre-approval: category, merchants, caps, expiry; every order still receipted with one-tap undo window where merchant allows.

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

Agentic commerce earns trust through inspectable constraints, hard filters, re-verified checkout and confirmation thresholds. Completion within budget and return rate — not conversion alone — prove the agent shops well.
