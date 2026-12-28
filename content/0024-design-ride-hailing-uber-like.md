---
title: Design Ride-Hailing (Uber-like)
group: Core System Design
order: 24
---
# Design Ride-Hailing (Uber-like)

> All scale figures are hypothetical teaching numbers.

## Requirements

Rider requests trip A→B, sees upfront fare/ETA, matched to nearby driver, live tracking, trip lifecycle (arriving, started, completed), payment, rating, receipt. Drivers go online, receive offers, navigate, earnings. Surge/dynamic pricing by supply-demand per area. Safety: trip sharing, SOS, driver/rider verification. Out of scope: mapping/routing engine internals, autonomous vehicles.

Targets: match p95 < 10 s in dense areas, location freshness < 5 s, fare quote honoured (upfront pricing), no double-assignment of driver, trip state survives app/phone failure.

## Capacity estimation, step by step

Assume 20M trips/day globally: average 230/s, peak 2,000/s requests. Concurrent online drivers 2M, location ping every 4 s → 500k location updates/s. Latest-location store: 2M × 100 B = 200 MB in memory sharded by geo cell; ping ingestion is a stream-processing workload, not DB writes. Riders tracking: 1M concurrent trips × update/5 s = 200k pushes/s.

Matching: request considers drivers within expanding radius; dense cell may hold 5,000 online drivers. Candidate retrieval via geohash/S2 cells + filtering (vehicle type, rating, direction, acceptance likelihood) then scoring top ~50 with road-network ETA (routing calls are expensive: 2,000 req/s × 50 ETA calls = 100k routing queries/s — use precomputed road travel-time matrices / approximate ETA from cell graph, exact routing only for chosen driver and rider display).

Supply-demand pricing: per geo zone (hexagon grid) compute demand/supply ratio every minute: zones maybe 100k globally; trivial compute, careful smoothing to avoid oscillation.

Trip records: 20M/day × 2 KB = 40 GB/day; location trails sampled/compressed for disputes/fraud, retained per policy.

## API and data model

```http
POST /v1/trips:quote {pickup, dropoff, product} -> {fare, eta_min, surge, quote_id, expires}
POST /v1/trips {quote_id, payment_method, idempotency_key} -> {trip_id, status: matching}
WS trip updates {status, driver, location, eta}
Driver: POST /v1/driver/location (batch), WS offers {trip, pickup_eta, fare} accept/decline
POST /v1/trips/{id}/cancel; rating; receipt
```

```sql
trips(id, rider_id, driver_id, pickup_geo, dropoff_geo, status, fare_minor,
      quote_snapshot, requested_at, started_at, completed_at)
drivers(id, vehicle, rating, status, current_cell); riders(id, payment_methods, rating)
zones(cell_id, demand, supply, surge_multiplier, updated_at)
payments(trip_id, amount, method, status); earnings(driver_id, trip_id, amount)
```

Trip status machine: matching → driver_assigned → arriving → in_progress → completed/cancelled; transitions are compare-and-swap in trip service, driver assignment atomic (one active trip per driver enforced).

## Architecture

```text
Rider app -> API -> pricing/quote (distance/time estimate, surge by zone)
Request -> matching service: candidate drivers from geo index (Redis cells)
        -> scoring (pickup ETA, acceptance prob, fairness) -> offer to driver
        -> accept: atomic assign; decline/timeout: next candidate / widen radius
Driver location stream -> geo index (latest) + trip tracking pub/sub
Trip service: lifecycle, fare finalisation, payment, ratings, receipts
Supply/demand service: zone ratios -> surge multipliers -> quotes + driver heatmaps
```

Geo index: drivers stored in S2/geohash cells in Redis-like store; location updates move driver between cells; matching queries neighbouring cells expanding until enough candidates.

## Diagram

```text
[Rider app] --quote: fare+surge--> [Pricing: zone supply/demand]
     | request (idempotent)                  |
     v                                       v
[Matching svc] <-candidates-- [Geo index: S2/geohash cells in Redis]
     | score top ~50 by road ETA        ^ driver GPS every 4 s
     | batch-optimise in dense zones    |
     +--offer--> [Driver app] --accept--> [Atomic assignment: CAS]
                                              |
[Live tracking pub/sub] <--- trip state ------+
     |                                        v
     +--> rider map                    [Trip svc -> payment, rating]
[City-sharded cells/trips]   [Safety: share link, SOS, verification]
```

## Deep dives

**Matching quality.** Nearest driver by straight-line distance is wrong (river, one-ways); pickup ETA via road network approximation ranks candidates. Batch matching: collect requests for a few seconds in a zone and solve assignment optimisation (min total pickup time) — better globally than greedy per-request, at small latency cost; used in dense areas/events. Acceptance prediction: offer order accounts for driver preferences/direction (destination filter), reducing declines. Fairness: idle-time and earnings balancing so new/returning drivers get trips; long-trip fairness after airport queues (FIFO queue zones).

**Surge pricing.** Multiplier from demand/supply ratio per zone with smoothing and caps; purpose is balancing (attract supply, defer discretionary demand), not pure extraction — show upfront fare, surge reason, notify-me-when-lower option. Driver incentives mirror rider surge so supply actually responds. Regulatory caps and emergency-event policies override algorithm. Oscillation control: hysteresis, gradual decay, zone size tuning (too small = noisy, too large = unfair).

**ETA and fare.** Quote uses predicted route distance/time with live traffic; upfront fare locks price, absorbing traffic variance (platform risk) with adjustments only for rider-changed destination/tolls. Pickup ETA displayed from driver location + routing; arrival detection via geofence + driver action. Fare finalisation: base + distance/time actuals vs upfront rules, cancellation fees by stage, driver earnings split transparent.

**Location pipeline.** Driver app batches pings, adaptive frequency (moving vs stationary, on-trip vs idle) to save battery/data; server validates plausibility (teleport detection for spoofing), map-matches to roads for display. Rider sees smoothed driver position; raw trail stored sampled for safety/disputes with retention limits and access controls.

**Safety and trust.** Identity verification, background checks (ops process), trip share links, SOS with location to support/authorities, audio recording opt-in where legal, rating mutual-blind, deactivation thresholds with appeal. Fraud: fake trips/GPS spoofing, payment fraud, account sharing — device and behaviour signals.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Greedy nearest matching | Simplicity, low density | Global inefficiency, driver starvation |
| Batch optimisation (chosen dense) | Dense zones, events | Added seconds latency, complexity |
| Scheduled/reserved rides | Airports, reliability | Fleet utilisation |
| Marketplace bidding (inDrive-style) | Price discovery, some markets | ETA/fairness predictability |

## Scaling and failure handling

City-sharded matching/trip services; a metro outage does not cascade globally. Location ingestion sheds ping frequency under load (10 s instead of 4 s) before dropping matching. Matching degradation: widen radius, fallback greedy. Payment failure at trip end: retry, rider account hold, driver still paid per policy. Event surge (stadium): pre-position incentives, batch matching, pickup zones, queue fairness.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Compute | EKS + NLB/ALB | GKE + Cloud LB | AKS + Front Door |
| Geo index/state | ElastiCache Redis | Memorystore | Azure Managed Redis |
| Trips DB | Aurora/DynamoDB sharded by city | AlloyDB/Spanner | Azure SQL/Cosmos DB |
| Streams | MSK/Kinesis | Pub/Sub/Dataflow | Event Hubs |
| Maps/routing | Amazon Location Service | Google Maps Platform | Azure Maps |

Library check: S2 cells come from Google's S2 geometry library for spatial indexing on the sphere (https://s2geometry.io/); cell level choice must be tuned so a dense downtown cell does not return thousands of drivers per request.

## Traps

- Straight-line nearest driver across a river/highway.
- Every location ping into relational DB.
- Surge oscillation from unsmoothed small zones.
- Double-assigning a driver via race between offers.
- Fare changing after quote without rider action.
- Exact routing call per candidate driver at peak.

## Follow-ups, with answers

**Airport queue?** FIFO virtual queue per airport zone, rematch priority if rider cancels, flight-aware scheduled pickups.

**Pool/shared rides?** Matching becomes route-insertion optimisation with detour caps; pricing split; complexity justified only in dense corridors.

**Driver destination filter / going home?** Preference input to scoring with usage limits so it does not cherry-pick the marketplace apart.

**Upfront fare dispute (traffic)?** Quote snapshot + route trace explain fare; adjustments policy for road closures/rider changes.

**EV fleet constraints?** Battery/range as driver state in matching; charging station routing between trips.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: cells get hot before stores get big

The baseline carries $20$M trips/day, $2{,}000$ requests/s at peak, $2$M online drivers pinging every four seconds ($500$k location updates/s), $200$k tracking pushes/s and a naive $100$k routing queries/s if fifty candidates were scored exactly per request. At $3\times$: $60$M trips/day, $6{,}000$ requests/s, $6$M drivers, $1.5$M location updates/s, $600$k pushes/s and $300$k naive routing queries/s. At $10\times$: $200$M trips/day, $20{,}000$ requests/s, $20$M drivers, $5$M updates/s, $2$M pushes/s and a million routing queries/s:

$$R_{\text{naive}}=\lambda_{\text{request}}\times 50,\qquad L=\frac{N_{\text{drivers}}}{4\,\mathrm{s}}$$

Latest-location memory is almost a rounding error by comparison — $200\,\mathrm{MB}$ becoming $600\,\mathrm{MB}$ and $2\,\mathrm{GB}$ before replication. What breaks first is locality: a stadium cell holding $5{,}000$ drivers turns candidate retrieval and batch assignment into a hotspot, while surge zones that are too small oscillate as demand and supply chase each other. Trip records grow from $40\,\mathrm{GB/day}$ to $120$ and $400\,\mathrm{GB/day}$, manageable with city sharding. The design responses are approximate road-ETA from cell graphs with exact routing only for the chosen driver, batch matching windows in dense zones, adaptive ping frequency, and surge smoothing with hysteresis. Adding database capacity does none of that.

### Drill: stadium exit plus a city-shard fault

Rehearse $30{,}000$ requests leaving one venue in fifteen minutes while one matching shard restarts. Detection: match p95 beyond the $10$-second target, offer acceptance falling below $60\%$, driver location freshness worse than $5$ seconds for on-trip drivers, double-assignment attempts rejected by compare-and-swap spiking, and surge multiplier changing more than twice in five minutes in adjacent zones. City operations opens designated pickup zones, pre-positions incentives and applies any regulatory or emergency fare cap. Engineering widens candidate radius, falls back from batch optimisation to greedy assignment for the affected cells, sheds idle-driver ping frequency from four to ten seconds while protecting on-trip tracking, and keeps assignment atomic even if that means queueing requests honestly. Rollback re-enables batch matching cell by cell after match p95 and acceptance recover for thirty minutes; abort and hold new requests with clear messaging if trip state cannot be persisted, because a matched ride that vanishes is a safety failure, not a latency event.

### Rollout and ownership

Roll matching changes out by zone type: airport queues, downtown grid and suburbs behave differently and should not share one launch verdict. Marketplace engineering owns matching and geo-index cells, pricing owns surge smoothing and caps, safety owns share-trip and SOS paths, city operations owns pickup zones and driver communication, and payments owns fare finalisation. Use geographic holdouts for at least two weekend peaks. Success means pickup ETA improves or holds, match p95 stays under $10$ seconds in dense areas, driver earnings dispersion does not widen materially, and upfront fares are honoured. Abort if cancellations after assignment rise by a percentage point, if destination-filter abuse concentrates long trips on a few drivers, or if surge oscillation complaints cluster in newly sized zones.

Shared rides and airport queues each bend the matching maths in opposite directions. Pooling turns assignment into route-insertion optimisation — every candidate rider adds detour checks against passengers already aboard — so compute per request rises sharply and only dense corridors justify it. Airports are the reverse: demand is predictable, supply queues for hours, and fairness (first-in-first-out with rematch priority after a rider cancellation) matters more than shaving seconds off pickup ETA. Electric fleets add state that decays: a driver at $15\%$ charge is not equivalent supply for a $40\,\mathrm{km}$ trip, so battery and charger proximity belong in matching features before low-charge drivers are offered trips they must decline. Fare disputes scale with trip volume even at a constant dispute rate; keeping the quote snapshot, route trace and surge inputs per trip turns most disputes into a lookup rather than an investigation. Safety tooling has a similar quiet scaling law — trip-share links and SOS events are rare per trip, but at $20$M trips/day even a $0.01\%$ rate is $2{,}000$ events/day needing staffed response paths.

### Sources

- [S2 geometry library](https://s2geometry.io/)
- [H3 geospatial indexing overview](https://h3geo.org/docs/core-library/overview/)

## Rubric and closing

Rubric: requirements/trip lifecycle (15), location/matching capacity maths (25), geo index + matching optimisation (25), surge/ETA/fare integrity (20), safety/fraud (10), failure isolation (5).

Closing: "Drivers live in a geo-cell index fed by half a million location updates a second; matching retrieves candidates by cell, ranks by road-network pickup ETA, and in dense zones batches requests for a few seconds to optimise assignment globally. Assignment is atomic, fares are quoted upfront with surge from smoothed zone supply-demand, and trip state is a strict machine that survives phones dying. Cities shard independently, location frequency sheds before matching does, and safety tooling is part of the platform, not an afterthought."
