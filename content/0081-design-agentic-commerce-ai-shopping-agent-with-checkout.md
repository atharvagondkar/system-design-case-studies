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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: sessions scale, merchant goodwill does not

Start from 900k sessions/day with 18% reaching cart, i.e. about 162k carts/day, and inference/search at \$0.045/session. The arithmetic is unforgivingly linear:

$$C_{\mathrm{day}} = S_{\mathrm{sessions}} \times \$0.045, \qquad \mathrm{carts} = 0.18 \times S_{\mathrm{sessions}}$$

At $3\times$ (2.7M sessions) that is \$121.5k/day of inference and roughly 486k carts; at $10\times$ (9M sessions) it is \$405k/day — about \$12.2M/month before payment and fraud tooling — and 1.62M carts/day. Note the exhibit already assumes $4\times$ sale-event peaks, so a $10\times$ business must survive a 36M-session-equivalent peak day, not merely a 9M average. The 14M-SKU catalogue, by contrast, barely grows with sessions; embedding index cost is nearly scale-invariant, which is why cost per session must fall through caching of comparison evidence and routing simple replenishment intents to small models, or inference eats the conversion lift.

The first thing to break is not compute but the merchant edge: price/stock re-verification at cart and again at payment means roughly two authoritative calls per cart, so $10\times$ implies over 3.2M re-checks/day concentrated on whichever partners run the sale. Partner rate limits, stale-feed TTL violations and inventory contention on promoted SKUs will breach the 8-second checkout p95 long before the search tier saturates. Second is trust economics: on \$38M daily GMV, a one-point return-rate increase was already enough to erase inference savings; at $10\times$ GMV (\$380M/day on the same basket maths) that same point is a returns-logistics and support-contact flood — dispute handling, not model serving, becomes the staffing constraint. Spend caps also stop being a footnote: with a \$250 default daily cap and \$75 confirm threshold, the fraction of orders needing step-up authentication determines checkout completion, so cap policy is a capacity variable, not just a fraud control.

### Failure drill: stale partner feed sells items that are not there

Scenario: a partner's stock feed silently freezes for six hours during a sale; the agent keeps recommending and carting an out-of-stock hero SKU at yesterday's price. Detection: price/stock delta rate at re-verification spikes above 2% of carts for that merchant (baseline under 0.3%), checkout abandonment after re-confirmation jumps, and feed heartbeat age exceeds its TTL. Response: circuit-break that merchant to browse-only (no carting), surface honest unavailability rather than substituting silently, and honour the displayed price or offer penalty-free cancellation for orders already confirmed against the stale feed — the evidence bundle decides which. Degradation path for the wider agent: fall back to own-catalogue plus healthy partners, with comparison tables explicitly marking the missing merchant. Pass criteria: detection within 15 minutes of feed freeze in the drill, zero charges above the confirmed total, duplicate-charge rate stays at zero under forced checkout retries, and affected users receive proactive notification before they discover it via a cancelled delivery.

### Rollout and operating plan

Phase 1 (propose-and-confirm, own catalogue): product owner for commerce and the trust-and-safety lead jointly own the gate — at least 85% task completion on the 2,500-task eval set, injection tests via listings all failing safe, and return rate no worse than the non-agent baseline in a randomised holdout. Phase 2 (partner checkout): payments lead owns tokenisation, idempotency and dispute evidence; merchants onboard one at a time behind feed-freshness SLAs, and any merchant breaching delta-rate thresholds is automatically demoted to browse-only. Abort criteria: a single confirmed unauthorised purchase, or dispute rate above baseline for two consecutive weeks, halts expansion and disables auto-buy. Phase 3 (scoped auto-buy for replenishment): growth owner may expand categories only where return rates and overspend complaints stay at or below baseline for a full sale cycle. Standing operation: weekly review of constraint-violation samples, monthly merchant ranking-policy audit so sponsored placement never masquerades as best match.

### Sources

- [Stripe, Idempotent requests (safe checkout retries)](https://docs.stripe.com/api/idempotent_requests)
- [PCI Security Standards Council, PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/)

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
