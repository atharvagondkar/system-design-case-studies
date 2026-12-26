---
title: Design Ticket Booking (Concerts / Movies, Seat Selection)
group: Core System Design
order: 13
---
# Design Ticket Booking (Concerts / Movies, Seat Selection)

> All scale figures are hypothetical teaching numbers.

## Requirements

Browse events/shows, view seat map with real-time availability, select specific seats, hold them while paying (e.g. 8 minutes), pay, receive e-tickets (QR). Release holds on timeout/abandon. Prevent double-selling a seat absolutely; prevent bots/scalpers from hoarding during on-sales. Support general-admission (quantity-only) inventory too. Out of scope: resale marketplace, venue entry scanning hardware (QR validation API only).

Targets: seat-map read p95 < 200 ms even during on-sale; hold/confirm correctness over speed; fairness under contention — a queue for hot events rather than a thundering herd crashing checkout for everyone.

## Capacity estimation, step by step

Assume 10M tickets/day normal; a stadium on-sale: 60,000 seats, 2M fans arriving in 10 minutes = 3,300 arrivals/s for one event, each refreshing seat maps. Seat-map reads: if every fan polls every 5 s, 400k reads/s for one event — must be cached/CDN-served with versioned snapshots, not DB queries. Holds: at most 60k seats can be held; hold attempts maybe 500k in first minute ≈ 8,300/s contending on 60k rows — row-lock contention on popular sections is the core problem.

Data sizes are small: events 100k/day, seats per show ≤ 100k, bookings 10M/day × 1 KB = 10 GB/day. This is not a big-data problem; it is a contention, fairness and abuse problem. Design effort goes there, not sharding.

Payment: 10M/day, peak checkout 5,000/s platform-wide; provider limits and 3-D Secure latency (30–120 s user time) mean hold TTL must cover payment, with extension while payment is genuinely in progress.

## API and data model

```http
GET /v1/shows/{id}/seatmap -> {version, sections:[{seats:[{id,row,num,price,status}]}]}
POST /v1/shows/{id}/holds {seat_ids:[...], idempotency_key} -> {hold_id, expires_at, total}
POST /v1/holds/{id}/pay {payment_token} -> {booking_id, tickets:[qr_payload]}
DELETE /v1/holds/{id}
```

```sql
shows(id, event_id, venue_id, starts_at, onsale_at, status)
seats(show_id, seat_id, section, row, num, price_minor, status, hold_id, version)
  PRIMARY KEY(show_id, seat_id); status: available|held|sold|blocked
holds(id, user_id, show_id, expires_at, status, idempotency_key UNIQUE)
bookings(id, user_id, show_id, total_minor, status, payment_ref)
tickets(id, booking_id, seat_id, qr_secret, status)
```

Seat status transitions are conditional updates with version check; the database row is the arbiter — no cache or lock service is trusted for the final claim.

## Diagram

```text
Fans -> waiting room (hot events) -> admission tokens (rate-capped)
Seat map <- CDN snapshots (1-2s TTL) + delta updates (WS/poll)
Hold svc -> transactional DB (conditional seat update, all-or-none)
Payment webhook -> seats held->sold -> tickets issued
Hold-expiry sweeper -> release seats -> seat-map version bump
```

## Architecture

```text
Fans -> waiting-room/queue (hot events) -> admission tokens at controlled rate
Seat map: CDN cache (1-2s TTL, versioned) + delta updates via WebSocket/poll
Hold service -> transactional DB (conditional seat updates, all-or-nothing)
Payment -> provider; webhook confirms -> seats held->sold, tickets issued
Hold expiry sweeper -> release expired holds -> seat map version bump
Anti-bot: device signals, CAPTCHA on queue entry, per-account/IP velocity limits
```

Queue admission rate is tuned to checkout capacity (e.g. admit 2,000/min for a show whose payment/hold path sustains it), converting a crash into a fair wait with position estimates.

## Deep dives

**Atomic multi-seat hold.** User picks 4 adjacent seats; hold must succeed for all or none. Transaction: `UPDATE seats SET status='held', hold_id=? WHERE show_id=? AND seat_id IN (...) AND status='available'` and check affected rows = 4, else rollback. Lock seats in seat_id order to prevent deadlocks between overlapping selections. Contention on the same seats serialises briefly — correct behaviour; losers get "seats just taken" plus nearest-alternative suggestions (precomputed adjacency) instead of a dead end.

**Hold expiry and payment race.** Hold TTL 8 min; sweeper releases expired holds in batches, bumping seat-map version. Payment in progress extends hold once (e.g. +5 min) when provider confirms attempt started. Payment webhook arriving after expiry: if seats were resold, refund automatically and notify — never double-issue. Idempotency keys on hold and pay prevent duplicate holds/charges from retries and double-clicks.

**Seat-map freshness vs load.** Exact real-time for 2M viewers is wasteful: snapshot cached 1–2 s at CDN, clients poll version and fetch deltas (changed seats only, usually small). The map is advisory; truth is decided at hold time. Optimistic UI greys seats the user selected locally. This separation — approximate reads, exact writes — is the central pattern, same as hotel/e-commerce cases but with far higher contention per item.

**Fairness and bots.** Virtual waiting room with randomised position for arrivals in the first minutes (first-come-first-served at millisecond scale rewards bots and fast connections, not fans). Per-account ticket limits (e.g. 8/event), device fingerprint + payment-instrument velocity checks, CAPTCHA/step-up on suspicious queue entries, and delayed seat-map data for unauthenticated scrapers. Resale/transfer rules enforced via ticket reissue (old QR invalidated) if transfer allowed.

**General admission and dynamic pricing.** GA inventory is a counter with conditional decrement, bucketed for hot shows. Dynamic/platinum pricing changes seat price by demand — price locked at hold time in the hold record; seat map shows current price; never change price mid-checkout for a held seat.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| DB conditional updates (chosen) | Correctness, moderate contention | Extreme hot-row contention needs queueing anyway |
| Redis locks per seat | Very fast hold attempts | Lock expiry/pause bugs can double-sell; DB still arbiter |
| Pre-allocated seat blocks per server | Offline box office | Fragmentation; stranded seats |
| Lottery/ballot sale | Fairness for mega-events | No instant gratification; ops complexity |

## Scaling and failure handling

Read scaling via CDN snapshots; write scaling is per-show contention, managed by admission queue rather than more DB nodes. DB primary failure during on-sale: pause admissions, fail over, resume — holds in flight reconcile by idempotency key. Payment provider outage: extend holds, queue payments, communicate; do not release seats of users mid-payment en masse. Sweeper failure: holds expire late, seats appear stuck — monitor oldest expired hold age, sweeper is idempotent and restartable.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Compute/queue | EKS + SQS, CloudFront waiting room | GKE + Pub/Sub, Cloud CDN | AKS + Service Bus, Front Door |
| Seats/bookings DB | Aurora PostgreSQL | AlloyDB/Spanner | Azure SQL |
| Cache/deltas | ElastiCache Redis | Memorystore | Azure Managed Redis |
| Tickets/media | S3 + CloudFront | Cloud Storage + CDN | Blob + Front Door |

## Traps

- Check-then-hold race double-selling seats.
- Seat map read from DB per viewer during on-sale.
- Hold TTL shorter than payment+OTP time.
- Blind payment retry creating duplicate bookings.
- No admission control: 2M fans crash checkout for the 60k who could buy.
- QR codes that are guessable or reusable after transfer/screenshot — signed, rotating where possible.

## Follow-ups, with answers

**Best-available auto-assignment?** Search adjacency runs by section preference; hold the run atomically; fall back to split seats with explicit user consent.

**Refunds/event cancellation?** Bulk refund job per show, tickets invalidated, payment reversal per booking; partial (postponed) offers credit vs refund choice.

**Season tickets / presales?** Presale codes as eligibility gate before queue; season seats pre-blocked in seat inventory per show.

**Entry validation offline at venue?** Signed QR verified with public key offline; scan events sync later; duplicate scan detection delayed — accept and flag.

**Accessibility seats?** Inventory class with companion seats, eligibility attestation, protected from general sale until late release window.

## Rubric and closing

Rubric: requirements/fairness (15), contention maths (20), atomic hold + expiry/payment race (30), seat-map caching/deltas (15), anti-bot/queue (10), failure handling (10).

Closing: "Reads are approximate and cached — versioned seat-map snapshots with deltas — while writes are exact: a multi-seat hold is one conditional transaction, all-or-nothing, with ordered locking. Holds expire and sweep back to inventory, payment webhooks confirm or auto-refund, and idempotency keys make retries safe. For a stadium on-sale, a waiting room admits fans at checkout-sustainable rate with randomised early positions, because fairness and not crashing are features. The database row, never a cache or lock service, decides who got the seat."
