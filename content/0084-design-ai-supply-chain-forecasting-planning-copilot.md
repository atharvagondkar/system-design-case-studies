---
title: Design AI Supply-Chain Forecasting & Planning Copilot
group: AI System Design
order: 84
---

# Design AI Supply-Chain Forecasting & Planning Copilot

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A supply-chain forecasting and planning copilot predicts demand by SKU/location, recommends inventory and replenishment, and explains drivers to planners who can override with reasons that feed back into models.

**Objective.** North-star: forecast accuracy (WMAPE) improved 15% relative and stockouts down 20% without inventory value rising (hypothetical). Guardrails: planner override always possible with reason codes; service-level targets per category respected; no silent auto-orders beyond agreed thresholds.

## Clarifying questions (with the answers assumed)

- **Which horizon and granularity?** SKU x location, daily for 12 weeks, weekly to 52 weeks for capacity.
- **What drives demand here?** Promotions, price, seasonality, weather, local events, competitor actions — data availability per driver checked.
- **Decision rights?** Copilot recommends; planners approve orders above value threshold; auto-replenish only for stable C-class items.

## Capacity exhibit

Size the system for “Design AI Supply-Chain Forecasting & Planning Copilot” before choosing components. The exhibit below uses labelled hypothetical volumes; replace them with measured traffic in a real interview and recompute the same way.

| Quantity | Value | Derivation |
|---|---|---|
| Assortment | 85k SKUs x 420 locations (hypothetical) | Sparse long tail: 61% SKU-locations sell <1/week |
| Forecast volume | 35.7M SKU-location series | Hierarchical reconciliation required |
| Planning cycle | Weekly S&OP, daily exception alerts | Exception queue target <800/day |
| Inventory at stake | $640M working capital | 1% reduction = $6.4M cash released |

## Diagram

```text
Sales/inventory/promo/price/weather -> point-in-time data platform
  -> forecast ensemble (GBM dense series, Croston sparse series)
  -> hierarchical reconciliation (SKU sums = category/region)
  -> probabilistic quantiles -> safety-stock optimisation
Planner copilot: driver explanations, scenarios, override capture
Exception engine: stockout/overstock ranked by margin impact
```

## Architecture

The “Design AI Supply-Chain Forecasting & Planning Copilot” architecture separates the fast path from the judgement path, so expensive or human steps only touch the traffic that needs them.

- Data platform unifies sales, inventory, promotions, price, weather/events with point-in-time correctness (promo known-at-planning-time, not final).
- Forecasting ensemble: gradient boosting for dense series, intermittent-demand methods (Croston-style) for sparse, hierarchical reconciliation so SKU sums match category/region totals.
- Probabilistic outputs (quantiles) feed inventory optimisation: safety stock from demand variability, lead time and service-level target per category.
- Planner copilot explains drivers (promo uplift, trend, weather), shows scenarios, captures overrides with reason codes that become training signals.
- Exception engine surfaces stockout/overstock risks ranked by margin impact, not raw variance.

## Data and model design

Promotional uplift estimation needs causal care: promo weeks confounded with display/price; use matched baselines and uplift models, not naive comparisons. New products forecast from analogues with wide intervals. Overrides analysed for bias (planners systematically over-forecast their categories) and fed back as features or coaching. External signals (weather, events) joined at location-day grain with forecast-vintage timestamps to avoid leakage.

## Evals, safety and observability

Backtesting with rolling-origin evaluation across 12 months including promo and holiday periods; WMAPE and bias by category/location tier. Inventory simulation replays policies to estimate stockout/inventory trade-off before live rollout. Online: forecast accuracy, override rate and override value-add (did human beat model?), stockouts, waste for perishables, inventory turns.

## Cost exhibit

Compute/platform ~$74k/month; planner time saved on exception-based workflow ~30%. Value: stockout reduction on $2.9B annual sales (hypothetical) at 1% recovered = $29M revenue; inventory release $6.4M per point. Business case tracked via finance-verified working capital and availability, not forecast accuracy alone.

## Recommendation and phased rollout

**Recommendation.** Deploy probabilistic forecasting with inventory optimisation and override learning, category by category. Phase 1: data platform with point-in-time promo/price history, rolling-origin backtests across promo/holiday periods. Phase 2: planner copilot with driver explanations and exception queue for pilot categories; inventory simulation before live orders. Phase 3: auto-replenish for stable C-class items, S&OP integration. Gate on WMAPE, bias, stockouts and inventory value jointly, verified with finance.

## Alternates — and when each wins

- Statistical forecasting suite (ERP add-on): wins on integration and audit familiarity; loses driver explanation, probabilistic inventory optimisation and override learning.
- Planner spreadsheets with better data: wins for small assortments; loses at 35.7M series — exception management becomes impossible.

## Scaling and failure handling

Forecast batch parallelises by category; daily exceptions stream from inventory/sales feeds. Sparse-series methods keep compute tractable — deep models only where density justifies. Regional data residency for sales data; planning UI responsive via pre-aggregated hierarchies.

## Cloud deployment (AWS / GCP / Azure)

AWS: S3 lakehouse, SageMaker forecasting, QuickSight planner views. GCP: BigQuery, Agent Platform (formerly Vertex AI), Looker. Azure: Fabric, Azure ML, Power BI. ERP integration (SAP/Oracle) and master-data quality decide timeline more than cloud choice.

## Traps that fail this case

- Reporting accuracy on dense head SKUs while long tail drives stockouts.
- Training with final promo data that planners could not have known.
- Overrides accepted without reason codes — no learning loop.
- Point forecasts feeding safety stock without variability.

## Interview follow-ups

**Planner overrides beat the model in one category — response?** Measure override value-add by category; harvest planner knowledge as features/rules and retrain; celebrate, don't fight.

**Promotion effect misestimated causing overstock?** Post-event review with causal baseline; uplift model recalibrated, promo-flag data quality fixed at source.

**Supplier lead times suddenly double?** Scenario mode re-optimises safety stock and order timing; exception queue reprioritises by margin at risk.

**New product launch with no history?** Analogue-based forecast with wide quantiles, rapid weekly reforecast as sales land, launch inventory staged.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: series multiply, planners do not

The assortment maths is 85k SKUs across 420 locations, giving 35.7M SKU-location series, of which 61% — about 21.8M series — sell less than once a week. A daily forecast over the 12-week horizon means roughly

$$P_{\mathrm{cycle}} = 35.7\mathrm{M\ series} \times 84\ \mathrm{days} \approx 3.0\mathrm{B\ forecast\ points}$$

per planning cycle. Grow the business $3\times$ (more locations, wider assortment, or both) and that becomes 107M series and about 9.0B points; at $10\times$ it is 357M series and 30B points, with the sparse long tail alone reaching roughly 218M series. Compute at \$74k/month extrapolates to \$222k and \$740k, but that is the easy part: hierarchical reconciliation across SKU, category, region and location must still close exactly, and reconciliation cost grows with the number of hierarchy nodes and constraints, not just leaf series. Safety stock is where errors turn into cash:

$$SS = z_{\alpha}\,\sigma_{\mathrm{demand\ over\ lead\ time}}$$

so a 10% overestimate of $\sigma$ inflates safety stock by 10% on every series it touches; against \$640M of working capital, each 1% of inventory is \$6.4M, and at $10\times$ scale the same percentage error is \$64M of trapped cash.

The first break is human, again: the exception queue is targeted below 800/day, and if the exception rate per series merely stays constant, $3\times$ growth produces about 2,400 exceptions/day and $10\times$ about 8,000 — an order of magnitude beyond planner review capacity. Exception ranking by margin impact must therefore get sharper as scale grows, or planners rubber-stamp and override quality collapses. The second break is data latency: promo, price and weather joins at location-day grain must remain point-in-time correct across 357M series, and a single late ERP feed silently poisons a whole category's vintage. Forecast accuracy itself is comparatively scale-robust — WMAPE on dense head SKUs may even improve with more data — which is why the sensitivity story is queue capacity and working-capital exposure, not model quality.

### Failure drill: a duplicated promo flag doubles a category forecast

Scenario: an ERP interface replay duplicates promotion flags for a beverage category across all 420 locations, and the uplift model reads a double promotion where none exists; the weekly forecast for the category jumps 38% and replenishment recommendations follow. Detection: forecast-vintage diffing alerts when any category's week-1 forecast moves more than 15% versus the prior vintage without a corresponding price or distribution change; promo-flag counts per category breach their historical envelope; inventory simulation shows cover weeks breaching category maxima. Response: freeze auto-replenishment for the category, revert planning to the previous forecast vintage, and require planner approval for orders above the value threshold until the feed is reconciled. Degradation is surgical — other categories keep the new vintage. Pass criteria: alert before purchase orders are released in the drill, zero auto-orders placed against the poisoned vintage, root cause identified to the specific interface replay, and a point-in-time data-quality check on promo flags added to the ingestion contract before the category unfreezes.

### Rollout and operating plan

Phase 1 (data platform and backtests): data-engineering owner accountable for point-in-time promo/price history; demand-planning lead owns rolling-origin backtests across promo and holiday periods. Gate: WMAPE and bias reported by category and location tier, including the sparse tail, not just head SKUs. Phase 2 (pilot categories with planner copilot): category planners own override reason codes; inventory simulation must show stockout reduction without inventory value rising before any live order uses the recommendations. Abort: override value-add persistently negative (planners beating the model and being ignored), or exception queue above 800/day sustained, pauses expansion. Phase 3 (auto-replenish stable C-class, S&OP integration): supply-chain VP owns service-level targets per category, finance verifies working-capital release; auto-replenish expands only where forecast bias stays within tolerance for a full quarter. Standing operation: monthly override-bias review by category, quarterly lead-time and service-level recalibration, and forecast vintages retained so every order can be traced to the exact forecast that justified it.

### Sources

- [Hyndman & Athanasopoulos, Forecasting: Principles and Practice (3rd ed.)](https://otexts.com/fpp3/)
- [Croston (1972), Forecasting and stock control for intermittent demands](https://doi.org/10.1057/jors.1972.47)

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

Probabilistic forecasts plus inventory optimisation plus planner override learning is the system; accuracy alone is a vanity metric. Stockouts, inventory value and override value-add, verified with finance, prove the copilot earns its place in S&OP.
