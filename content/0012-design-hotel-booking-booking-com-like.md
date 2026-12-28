---
title: Design Hotel Booking (Booking.com-like)
group: Core System Design
order: 12
---
# Design Hotel Booking (Booking.com-like)

> All scale figures are hypothetical teaching numbers.

## Requirements

Search hotels by destination/dates/guests with filters (price, stars, amenities, free cancellation), view property/room details, book a room type for date range with instant confirmation or request-to-book, cancel/modify per policy, manage bookings. Inventory comes from hotels via channel managers/extranet and from own allotments; rates vary by date, room, occupancy, cancellation policy, and customer segment (member/mobile prices).

Targets: search p95 < 500 ms, booking confirmation correct — no confirmed booking without inventory held; overbooking handled by policy, not accidents. Availability: search 99.99%, booking 99.95%. Price shown in search may be cached minutes; price at booking revalidated with supplier before charging.

## Capacity estimation, step by step

Assume 50M searches/day ≈ 580/s average, 5,000/s peak (holiday planning spikes 3x). Each search scans a destination: a city may have 5,000 properties × 10 room types × 30 nights of rates. Precompute nightly rate/availability per room type: properties 2M worldwide × 10 room types × 365 nights = 7.3B rate rows — too many to keep fully hot; keep 180-day horizon for active properties and compress: 2M × 10 × 180 = 3.6B cells × ~20 B (price, allotment, restrictions) = 72 GB in a columnar/in-memory store, sharded by destination. Feasible; the update stream is the challenge: channel managers push rate/availability changes constantly, say 100M updates/day ≈ 1,160/s average, bursty per supplier.

Bookings: 2M/day ≈ 23/s average, 200/s peak — trivial throughput, extreme correctness per transaction. Search:booking ratio ~25:1; most searches are anonymous price checks, heavily cacheable by (destination, dates, guests) with short TTL.

Images: 2M properties × 30 photos × 300 KB = 18 TB originals; CDN-served derivatives dominate egress but are standard.

## API and data model

```http
GET /v1/search?dest=GOA&checkin&checkout&guests=2&filters -> [{property, room_offers, total_price}]
GET /v1/properties/{id}?dates&guests
POST /v1/bookings {offer_id, guest, payment_token, idempotency_key} -> confirmed|pending
POST /v1/bookings/{id}/cancel -> refund per policy
```

```sql
properties(id, destination_id, name, geo, stars, amenities, policies)
room_types(id, property_id, name, max_guests, bed_config)
rate_calendar(room_type_id, night, price_minor, allotment, min_stay, closed)
offers: signed token encoding room_type, dates, price, policy, expiry (minutes)
bookings(id, user_id, property_id, room_type_id, checkin, checkout, status,
         total_minor, cancellation_policy_snapshot, supplier_ref, idempotency_key)
```

An `offer_id` is a short-lived signed snapshot so booking revalidates against exactly what was shown; if supplier price changed, fail with fresh offer rather than silently charging more.

## Diagram

```text
Supplier feeds/extranet -> ingestion (normalise) -> rate store
Search -> cache (dest+dates) -> geo index + rate/availability
  -> ranking (price, quality, conversion) -> results
Booking -> revalidate offer -> hold rooms -> payment/guarantee
  -> confirm with supplier -> booking record + notifications
```

## Architecture

```text
Supplier feeds/extranet -> ingestion (normalise, dedupe) -> rate/availability store
Search -> cache (dest+dates) -> search service: geo/destination index + rate store
       -> ranking (price, quality, conversion, margin) -> results
Booking -> revalidate offer with supplier/allotment -> hold inventory
        -> payment (prepay or pay-at-property guarantee) -> confirm with supplier
        -> booking record + notifications; cancellation reverses per policy
```

Two inventory models coexist: allotment (we hold N rooms, decrement ourselves, instant confirm) and free-sale via supplier API (query/book in real time, slower, may fail). Search merges both; booking path differs by source, hidden behind offer type.

## Deep dives

**Availability search.** Query pattern is destination + date range: index properties by destination/geo cell; for each candidate room type check every night in range (allotment > 0, not closed, min-stay satisfied, occupancy fits). Precompute per room type a 180-night bitmap of sellable nights + nightly prices in arrays; range check is bitmap AND + price sum — fast in memory. Filters (pool, breakfast, free cancellation) as bitmaps/facet indexes. Ranking blends price, review score, distance, conversion history, and margin — with sponsored placement labelled.

**Booking correctness.** Allotment: transactional decrement per night (`allotment>=1` for all nights, all-or-nothing across nights — one transaction locking room_type rows in night order to avoid deadlock). Supplier free-sale: hold/confirm API with supplier reference; timeout ambiguity resolved by querying supplier by our idempotency reference before retrying, never blind rebook. Payment: prepay (charge now), pay-at-property (card guarantee, possible pre-authorisation), or partial deposit; cancellation policy snapshot stored on booking (free until T, then first-night fee, etc.) and refund executed per snapshot, not current policy.

**Overbooking and relocation.** Hotels themselves overbook; supplier confirmations can still fail at check-in ("walked" guest). System support: overbooking allowance per property based on historical no-show/cancellation, alerts when allotment goes negative, relocation workflow (alternative property + compensation) as an ops tool. Distinguish our bug (sold beyond allotment) from supplier overbooking in metrics and contracts.

**Rate parity and caching.** Prices differ by channel/segment legitimately (member, mobile, geo). Cache keys include segment; search cache TTL 1–5 min for prices, longer for property content. Stale price that fails revalidation is a conversion killer — track revalidation failure rate per supplier and demote suppliers whose cached prices routinely lie.

**Content and reviews.** Property content (photos, amenities, descriptions) versioned from suppliers + own curation; reviews only from completed stays, moderated, aggregated with recency weighting. Duplicate property detection across suppliers (same hotel, multiple feeds) via geo+name matching — showing it twice with different prices destroys trust.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Own allotments only | Instant confirm, price control | Capital/commitment; limited supply |
| Supplier API free-sale only | Huge supply, no commitment | Latency, failure modes, price drift |
| Hybrid (chosen) | Coverage + reliability where it matters | Two booking paths, dedupe complexity |
| Metasearch (redirect out) | No booking ops | No conversion control/data |

## Scaling and failure handling

Search scales with destination-sharded replicas + cache; a viral destination (festival city) is a hot shard — replicate read-heavy destinations. Supplier feed outage: serve last rates with freshness timestamps, demote stale suppliers, stop selling allotment-expired inventory. Booking supplier timeout: booking stays pending, reconciler polls supplier, user informed with deadline; never charge for unconfirmed prepay (authorise, capture on confirm). Payment failure after inventory hold: release hold immediately.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Compute | EKS + ALB | GKE + Cloud LB | AKS + Front Door |
| Search/rate store | OpenSearch + ElastiCache | Agent Search (formerly Vertex AI Search) + Memorystore | Azure AI Search + Azure Managed Redis |
| Bookings DB | Aurora PostgreSQL | AlloyDB/Spanner | Azure SQL |
| Feeds/events | MSK + S3 | Pub/Sub + Cloud Storage | Event Hubs + Blob |
| Media | S3 + CloudFront | Cloud Storage + CDN | Blob + Front Door |

## Traps

- Selling nights independently and confirming partial stays.
- Charging before supplier confirmation on prepay.
- Blind retry after supplier timeout → duplicate bookings.
- Search cache key ignoring segment/dates → wrong prices.
- Cancellation refund using today's policy instead of snapshot.
- Duplicate properties from multiple suppliers.

## Follow-ups, with answers

**Modify dates?** Cancel-and-rebook under the hood with price difference settlement, preserving original policy terms where required; atomicity via hold new before releasing old.

**Group bookings (20 rooms)?** Allotment check ×20 per night, partial-confirm rules, separate supplier negotiation flow; do not let one group drain public allotment silently.

**Currency/taxes display?** Store price components (base, taxes, fees) per night in property currency; display conversion with rate timestamp; charge currency explicit at booking.

**No-show handling?** Policy-driven charge, allotment released for remaining nights after first-night no-show per supplier rules, guest notified.

**Ranking fairness to small properties?** Exploration slots, conversion normalised by impressions (position bias), quality signals beyond review count.

## Deep dive — sensitivity, failure drills and operating plan

### Where the rate calendar bends

Baseline search peaks at $5{,}000$ queries/s, bookings at only $200$/s, supplier updates at about $1{,}160$/s, and the $180$-night rate store at $3.6$ billion cells or roughly $72$ GB. Triple the holiday-planning peak and search reaches $15{,}000$/s while bookings reach $600$/s; destination-sharded replicas and the one-to-five-minute search cache absorb most of it, except for the one festival city everyone wants. That hot destination is the real sensitivity: average shard load can look calm while a single city's room types, filters and map viewport queries saturate their replicas. Supplier updates at about $3{,}480$/s are manageable as a stream, but bursty channel managers resending full calendars after an outage can exceed the steady figure by an order of magnitude for minutes.

A $10\times$ world means $50{,}000$ searches/s, $2{,}000$ bookings/s and roughly $11{,}600$ rate updates/s. Booking throughput is still modest for a transactional store; the scarce resources are supplier API quotas, revalidation latency and correctness under partial failure. If properties rather than traffic grew tenfold, storage would become

$$
20\mathrm{M}\times10\ \mathrm{room\ types}\times180\ \mathrm{nights}\times20\ \mathrm{B}
\approx720\ \mathrm{GB}
$$

before indexes, bitmaps and replicas — large but shardable. The sharper break is cache usefulness: ten times the searches across more date, guest, segment and filter combinations lowers hit ratio, so origin load grows faster than traffic. Ranking that scans $5{,}000$ properties $\times 10$ room types for a city must prune by availability bitmaps before scoring, or CPU per search, not bookings, sets the fleet size. Allotment decrement across nights remains cheap; arguing with a supplier whose price changed between search and booking is not.

### Drill: a channel manager shifts every decimal point

Inject a feed in which one supplier's prices arrive multiplied by $100$, alongside allotments set to zero for a popular weekend. Detection combines schema checks with business invariants: median price for the supplier moves more than $40\%$ in fifteen minutes, revalidation failures exceed $5\%$ of booking attempts, and zero-availability share jumps beyond its seasonal band. Ingestion quarantines that supplier's updates without touching the last known-good rate snapshot; search demotes the supplier and labels affected properties unavailable rather than displaying fantasy prices. Existing bookings are untouched because their policy and price snapshots are already stored. The supplier-integration owner contacts the channel manager with sample payloads, while revenue operations decides whether allotment-backed inventory can cover displaced demand. Release from quarantine requires a replayed feed matching spot-checked extranet prices and thirty minutes of revalidation failure below $1\%$.

### Rolling out a new supplier safely

Supplier integration owns normalisation and dedupe; search engineering owns ranking exposure; bookings engineering owns hold/confirm semantics; support owns the relocation playbook if a guest is walked. The supplier begins in shadow ingestion, then appears in search for one destination with allotment-free, request-to-book offers only, then instant confirmation for a capped share of bookings. Promotion requires duplicate-property rate below $0.5\%$, price-revalidation failure below $2\%$, supplier confirmation p95 inside its contracted bound, and no confirmed booking lacking a supplier reference. Abort criteria are stricter: any pattern of charging before confirmation, duplicate bookings from retries, or cancellation refunds computed from current rather than snapshot policy stops expansion immediately, regardless of conversion gains.

### Cancellation waves are load as well

Sensitivity analysis usually imagines demand arriving, but hotels also suffer demand leaving in formation: a storm, strike or event postponement can trigger mass cancellations and modification requests. Refund calculations must read the policy snapshot, release allotment nights in reverse order of the original hold, and notify suppliers without creating phantom availability that is resold before the supplier acknowledges. Precompute cancellation outcomes for common policies so support tooling does not improvise. Measure cancellation completion time and supplier acknowledgement lag alongside booking conversion; during a disruption, those are the product.

### Sources

- [PostgreSQL documentation, explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Stripe documentation, PaymentIntents](https://docs.stripe.com/payments/payment-intents)

## Rubric and closing

Rubric: requirements/inventory models (15), capacity incl. rate-calendar maths (20), search availability design (20), booking correctness across nights/suppliers (25), payments/cancellation snapshots (10), failure/reconciliation (10).

Closing: "Search is a precomputation problem — nightly rate and availability bitmaps for billions of room-nights, sharded by destination and cached by dates and segment. Booking is a correctness problem — all-or-nothing allotment decrement across nights, or supplier hold/confirm with idempotency references and reconciliation instead of blind retries. Offers are signed snapshots revalidated before charging, cancellation refunds follow the policy snapshot on the booking, and stale suppliers get demoted when their prices stop matching reality."
