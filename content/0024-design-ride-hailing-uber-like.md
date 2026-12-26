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

## Rubric and closing

Rubric: requirements/trip lifecycle (15), location/matching capacity maths (25), geo index + matching optimisation (25), surge/ETA/fare integrity (20), safety/fraud (10), failure isolation (5).

Closing: "Drivers live in a geo-cell index fed by half a million location updates a second; matching retrieves candidates by cell, ranks by road-network pickup ETA, and in dense zones batches requests for a few seconds to optimise assignment globally. Assignment is atomic, fares are quoted upfront with surge from smoothed zone supply-demand, and trip state is a strict machine that survives phones dying. Cities shard independently, location frequency sheds before matching does, and safety tooling is part of the platform, not an afterthought."
