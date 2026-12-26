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

## Rubric and closing

Rubric: requirements/order lifecycle (15), capacity incl. location/tracking maths (20), dispatch scoring/batching (25), ETA/prep prediction (15), payments/fraud (15), peak/failure handling (10).

Closing: "Discovery is geo-indexed and cached; orders run a strict status machine with idempotent placement and stage-based refunds. Dispatch scores candidate riders on pickup and drop ETAs, load, batching and fairness, timed so the rider meets the food as it is ready, while location pings land in Redis and fan out as coalesced tracking updates. ETAs combine predicted prep with live travel time and lengthen honestly under rain-peak load, with throttling protecting kitchens and riders from orders the system cannot fulfil."
