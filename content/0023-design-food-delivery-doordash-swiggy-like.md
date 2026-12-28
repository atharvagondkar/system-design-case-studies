---
title: Design Food Delivery (DoorDash / Swiggy-like)
group: Core System Design
order: 23
---
# Design Food Delivery (DoorDash / Swiggy-like)

> All scale figures are hypothetical teaching numbers.

## Requirements

Customers browse restaurants near them, order with customisations, pay, track order live; restaurants accept/prepare; delivery partners are assigned, navigate pickup→drop, complete with OTP/photo proof. Pricing: item prices, delivery fee by distance, surge/rain fees, offers. Cancellations/refunds by stage. Out of scope: restaurant POS depth, fleet vehicle routing optimisation beyond assignment heuristics.

Targets: order placement correct (no paid order lost), assignment within ~1 min of restaurant acceptance, live tracking updates every 5–10 s, ETA honest within minutes. Peak: lunch/dinner spikes 5x average, rain events spike demand while supply drops.

## Capacity estimation, step by step

Assume 5M orders/day in a large market: average 58/s, peak 500/s orders. Browsing: 50M sessions/day, restaurant list queries 200M/day ≈ 2,300/s average, 15k/s peak — geo + menu caching problem. Location pings: 500k active riders × ping every 5 s = 100k writes/s of tiny updates; store latest location in memory/Redis (500k × 100 B = 50 MB) and sampled history for analytics — never write every ping to relational DB.

Assignment: each order considers riders within ~3 km; in dense zones 500 candidate riders, scoring each (distance to restaurant, current load, direction) at 500 orders/s peak = 250k scores/s — trivial compute if candidate retrieval is geo-indexed (geohash cells), expensive if scanning all riders. Menus: 500k restaurants × 200 items = 100M items; menu reads cacheable, price/availability changes stream in.

Tracking fan-out: each active order has customer (+restaurant) watching; 500k concurrent orders × update/5 s = 100k pushes/s — pub/sub gateway tier, coalesced.

## API and data model

```http
GET /v1/restaurants?lat&lng&filters -> list with ETA, fee, rating, offers
GET /v1/restaurants/{id}/menu
POST /v1/orders {restaurant_id, items, address, payment, idempotency_key}
GET /v1/orders/{id} + WS tracking {status, rider_location, eta}
Rider app: POST /v1/rider/location; POST /v1/tasks/{id}/accept|picked|delivered
Restaurant: POST /v1/orders/{id}/accept {prep_time} | reject
```

```sql
restaurants(id, geo, open_hours, prep_time_avg, rating, commission_tier)
menu_items(id, restaurant_id, name, price_minor, available, customisation_groups)
orders(id, user_id, restaurant_id, status, totals, address_geo, eta, idempotency_key)
order_items(order_id, item_id, qty, price_snapshot, customisations)
riders(id, status, current_geo, vehicle, rating); assignments(order_id, rider_id, state)
payments/refunds linked to order; offers/coupons with usage counters
```

Order status machine: placed → accepted → preparing → rider_assigned → picked_up → delivered; cancelled/refunded branches with stage rules.

## Architecture

```text
Customer app -> API: discovery (geo index + menu cache), order service, payments
Order placed -> restaurant notification (app/POS) -> accept + prep time
Dispatch service: candidate riders (geo cells) -> scoring -> offer to rider (timeout)
   -> accept -> assignment; decline/timeout -> next candidate / batching pool
Rider location stream -> Redis latest + tracking pub/sub -> customer/restaurant
ETA service: prep estimate + travel time (maps/traffic) -> quoted & live ETA
Events -> analytics, fraud, rider earnings, restaurant settlements
```

Dispatch timing: assign rider so arrival at restaurant ≈ food ready time — too early wastes rider, too late food cools. Dispatch may trigger before acceptance for predicted prep, with cancellation cost accounted.

## Diagram

```text
[Customer app] -> [Discovery: geo index + menu cache] -> [Order svc]
                                                              | idempotent
[Rider app: GPS/5 s] -> [Redis latest location]               v
        ^                        |                   [Restaurant accept/prep]
        |                        v                            |
        +---- offer/accept -- [Dispatch: score ~3 km riders] <-+
                                 | batching cap, fairness
                                 v
                          [Assignment] -> [Pickup -> drop, OTP proof]
[ETA svc: prep model + live traffic] -> quoted/live ETA to customer
[Payments/refunds/settlements] <- order events -> [Fraud + analytics]
```

## Deep dives

**Dispatch/assignment.** Greedy nearest-rider fails systemically (steals rider needed for next order, ignores direction/batch). Score = pickup ETA + drop ETA + load penalty + batching bonus (second order same restaurant/route) − fairness terms (rider idle time, earnings balance). Offer model: sequential offers with 15–30 s timeout vs broadcast-first-accept (faster, cherry-picking, unfair). Batching/stacking orders improves rider utilisation and fee economics but risks food quality/lateness — cap stack by added delay per order (e.g. ≤ 8 min). Reassignment when rider stalls/cancels; surge incentives to pull supply into deficit zones.

**ETA and prep prediction.** Quoted ETA = prep prediction (restaurant historical by load/time/items, updated by accept-time prep quote) + rider travel (routing engine with live traffic) + buffer. Live ETA recomputed on events (accepted, picked) and rider movement. Honest ETAs with ranges beat optimistic precision; measure ETA error by stage to fix the worst predictor.

**Discovery ranking.** Geo-filtered (delivery radius/feasibility), ranked by rating, ETA, fee, offers, personalisation, and restaurant reliability (acceptance rate, prep accuracy). Closed/busy restaurants demoted or paused (kitchen capacity throttling: restaurant can pause orders; system auto-throttles when prep times blow out). Menu availability/price sync from POS; order revalidation at placement against current menu.

**Payments, refunds, settlements.** Prepaid + cash-on-delivery (rider cash reconciliation), refunds by cancellation stage (before accept full; after prep partial/none per policy), rider earnings per task with incentives, restaurant settlement cycles net of commission. Idempotency on order placement and payment; duplicate order from retry is a classic — dedupe key + cart fingerprint window.

**Fraud and abuse.** Fake orders/COD abuse (address/device velocity), rider GPS spoofing (impossible movement, emulator signals), restaurant fake-order collusion for offers, coupon abuse (account farming). Risk checks at order placement; earnings holds for anomalous patterns with appeal path.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Own rider fleet dispatch (chosen) | Control, tracking, utilisation | Fleet ops cost, supply management |
| Restaurant self-delivery marketplace | Asset-light, suburbs | Tracking/ETA quality, accountability |
| Aggregator + 3PL delivery | Fast launch | Margin, experience control |
| Scheduled/pre-order focus | Predictable demand | Impulse market missed |

## Scaling and failure handling

Dinner peak + rain: demand surge pricing/fees, rider incentives, order throttling per zone/restaurant, honest ETAs lengthen rather than accepting orders that will fail. Dispatch service degradation: fallback greedy nearest assignment. Location pipeline lag: tracking shows last known with timestamp. Payment provider failure: COD fallback where viable, orders held pre-acceptance. City-level isolation: geo-sharded services so one metro incident does not cascade.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Compute | EKS + ALB | GKE + Cloud LB | AKS + Front Door |
| Geo/discovery | OpenSearch + ElastiCache | Vertex AI Search + Memorystore | Azure AI Search + Managed Redis |
| Orders DB | Aurora PostgreSQL sharded | AlloyDB/Spanner | Azure SQL/Cosmos DB |
| Location/tracking | ElastiCache + MSK + WebSocket gateways | Memorystore + Pub/Sub | Azure Managed Redis + Event Hubs + SignalR |
| Maps/ETA | Amazon Location Service | Google Maps Platform | Azure Maps |

Service check: the AWS mapping row uses Amazon Location Service, whose current developer guide is at https://docs.aws.amazon.com/location/ ; routing/ETA quotas and traffic coverage there decide whether it can replace a dedicated maps provider per city.

## Traps

- Nearest-rider greedy dispatch with no batching/fairness.
- Every GPS ping written to relational DB.
- ETA = distance/speed ignoring prep and traffic.
- Accepting orders beyond kitchen/rider capacity, then failing late.
- No idempotency: double orders, double charges.
- Menu price trusted from client cart at checkout.

## Follow-ups, with answers

**Grocery/quick commerce variant?** Dark-store inventory, pick/pack stage, smaller radius, slot capacity; dispatch similar, inventory exactness harder.

**Scheduled orders?** Future dispatch pool, prep triggered by ETA back-calculation, rider pre-assignment window.

**Rider earnings fairness?** Minimum per-hour guarantees in some markets, transparent per-task breakup, idle-time compensation policy as dispatch input.

**Restaurant goes offline mid-order?** Escalation timers, support intervention, auto-cancel+refund if unaccepted beyond threshold.

**Multi-city launch?** City config (fees, radius, incentives), geo-sharded data, local supply ops dashboards.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: physics before compute

Baseline peak is $500$ orders/s, $15$k restaurant-list queries/s, $500$k active riders pinging every five seconds for $100$k location writes/s, about $250$k dispatch scores/s and $100$k tracking pushes/s. Triple demand and those become $1{,}500$ orders/s, $45$k list queries/s, $1.5$M riders, $300$k pings/s and $300$k tracking pushes/s. Tenfold growth implies $5{,}000$ orders/s, $150$k list queries/s, $5$M riders, $1$M pings/s and $1$M tracking pushes/s. Dispatch scoring can grow faster than orders if growth densifies the same neighbourhoods:

$$\text{scores/s}=\text{orders/s}\times\text{candidates within }3\,\mathrm{km}$$

If candidates per order rise from $500$ to $1{,}500$ while orders triple, scoring jumps from $250$k/s to $2.25$M/s, a ninefold increase. Geo-index pruning, precomputed rider features and scoring only a shortlist are therefore mandatory. Yet the first thing to break is usually physical: kitchen prep capacity, rider supply in rain, and offer-acceptance latency. A perfectly scaled API that accepts orders no rider can fulfil merely manufactures refunds. Location storage itself stays small — latest positions are about $50\,\mathrm{MB}$ at baseline, $150\,\mathrm{MB}$ at $3\times$ and $500\,\mathrm{MB}$ at $10\times$ before overhead — provided pings stay in Redis and only sampled history is persisted.

### Drill: dinner peak, rain, dispatch degradation

Run the drill on a rainy Friday pattern: order rate doubles in twenty minutes, rider online count falls $15\%$, and dispatch p95 latency rises. Detection thresholds are operational: assignment taking over $60$ seconds for more than $5\%$ of accepted orders, unassigned orders older than three minutes, prep-time prediction error beyond eight minutes, location freshness worse than $15$ seconds, and cancellation rate up two percentage points. Marketplace operations lengthens quoted ETAs, raises rider incentives in deficit zones, pauses or throttles restaurants whose prep queues blow out, and narrows delivery radius where rider density is thin. Engineering degrades dispatch to greedy nearest-rider with batching caps tightened, sheds menu personalisation before order placement, and coalesces tracking pushes. Rollback restores full scoring zone by zone once assignment p95 returns under a minute and late deliveries stop climbing; abort the drill — and in production, stop accepting orders in a zone — if paid orders cannot be assigned within the promised window.

### Rollout and ownership

Launch dispatch or ETA changes city by city, never globally at dinner. Dispatch engineering owns scoring and offer timeouts, marketplace operations owns incentives and zone throttling, restaurant operations owns prep-time honesty and pause controls, rider operations owns supply response, and payments owns refund policy by stage. Start with one mid-density city at lunch, compare against a holdout, then expand. Success means assignment within about a minute, ETA error and late rate no worse than control, rider utilisation up without earnings per hour falling, and cancellation rate flat. Abort if stacked orders add more than eight minutes to the first drop, if restaurant rejection spikes, or if customer refunds rise by more than $0.5$ percentage points.

Menu and catalogue reads hide a second peak. A viral restaurant or a city-wide offer can concentrate list and menu traffic on a few thousand items; cache stampedes at offer start, when thousands of clients request the same menu as its cached copy expires, are best handled with request coalescing and stale-while-revalidate rather than bigger databases. Cash-on-delivery changes the failure economics too: a failed assignment for a prepaid order is a refund, but for COD it is also rider cash exposure and fake-order risk, so COD share by zone should feed dispatch and fraud thresholds. Batching economics deserve explicit limits — stacking a second order saves a rider trip only if the first customer's food does not cool past quality thresholds, which is why the added-delay cap, not rider utilisation alone, should govern the stack. Restaurant pause behaviour is a supply signal, not an error: when kitchens pause en masse during a festival peak, discovery should demote long-prep restaurants early and quote honest ETAs, instead of letting acceptance rate collapse after customers have paid.

### Sources

- [Redis geospatial data type](https://redis.io/docs/latest/develop/data-types/geospatial/)
- [Amazon Location Service developer guide](https://docs.aws.amazon.com/location/)

## Rubric and closing

Rubric: requirements/order lifecycle (15), capacity incl. location/tracking maths (20), dispatch scoring/batching (25), ETA/prep prediction (15), payments/fraud (15), peak/failure handling (10).

Closing: "Discovery is geo-indexed and cached; orders run a strict status machine with idempotent placement and stage-based refunds. Dispatch scores candidate riders on pickup and drop ETAs, load, batching and fairness, timed so the rider meets the food as it is ready, while location pings land in Redis and fan out as coalesced tracking updates. ETAs combine predicted prep with live travel time and lengthen honestly under rain-peak load, with throttling protecting kitchens and riders from orders the system cannot fulfil."
