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

## Deep dive — sensitivity, failure drills and operating plan

### Contention, not data volume

For the stadium case, $2$ million fans in ten minutes is $3{,}300$ arrivals/s, polling every five seconds would be $400{,}000$ seat-map reads/s, and $500{,}000$ hold attempts in the first minute is about $8{,}300$/s against $60{,}000$ seats. Triple the audience and arrivals reach roughly $10{,}000$/s, naive polling $1.2$ million reads/s, and hold attempts about $25{,}000$/s. CDN snapshots make reads boring, as intended. The contest is admission: if checkout sustainably completes $2{,}000$ admissions/min, a $6$-million-person queue is mostly a fairness and communication problem, because at most $60{,}000$ people can succeed. Letting everyone hammer holds merely converts disappointment into database lock queues and payment timeouts.

At $10\times$, $20$ million arrivals in ten minutes means $33{,}000$ arrivals/s and, without snapshot caching, $4$ million map reads/s:

$$
\frac{20{,}000{,}000}{600}\approx33{,}333\ \mathrm{arrivals/s},\qquad
\frac{20{,}000{,}000}{5}=4{,}000{,}000\ \mathrm{polls/s}
$$

Hold attempts near $83{,}000$/s would be aimed at rows that can satisfy under $1\%$ of demand. What breaks first is not storage — bookings remain about $10$ GB/day at baseline volume — but trust mechanics: queue-position estimates, bot filtering, per-account limits and the payment provider's $5{,}000$/s platform peak. Seat-map deltas also grow because held seats churn as holds expire; versioned snapshots with one-to-two-second TTL keep that bounded. Dynamic pricing must freeze at hold time, otherwise a demand surge changes prices for people already paying and creates support cases no database constraint can fix.

### Drill: the expiry sweeper dies at on-sale plus nine minutes

Kill the sweeper just as the first eight-minute holds should return to inventory, while payment webhooks continue normally. Detection is specific: oldest expired-but-still-held seat age exceeds $60$ s, available-seat count flatlines despite abandonment, and hold success rate falls while queue admissions continue. The ticketing SRE pauses new admissions rather than admitting fans to a map full of zombie holds, restarts the sweeper in idempotent batches ordered by expiry, and extends holds with a payment attempt genuinely in progress. Seats are released only where `expires_at` has passed and no payment reference exists; a late webhook for a resold seat triggers automatic refund, never a second ticket. Recovery is declared when expired-hold age returns under $15$ s, seat-map version advances normally, and reconciliation shows every seat in exactly one of available, held, sold or blocked.

### Launching a waiting room for a new venue

Venue operations supplies capacity, presale rules and accessibility inventory; anti-abuse owns device and velocity signals; ticketing engineering owns admission tokens; payments owns provider limits. Start with a lower-demand show, randomising early queue positions and admitting at half the measured checkout completion rate. Raise admission only while hold p95, payment success and queue-position error stay inside agreed bands. Success means no double-sold seat, bot-flagged purchases below the venue's threshold, accessible seats protected until their release window, and fans receiving honest wait estimates. Abort to a ballot or paused sale if duplicate QR issuance appears, if admission tokens can be replayed, or if payment success drops ten points below the venue baseline. A slower sale that fans believe was fair beats a fast one they screenshot as rigged.

### Accessibility and resale change the maths

Not every seat is interchangeable inventory. Accessible seats with companion places, obstructed-view seats and presale allocations fragment the map, so headline capacity overstates what a general queue can buy. Protect those classes in the hold transaction itself rather than by convention in the user interface. Transfers and resale, if allowed, must reissue the QR credential and invalidate the old one atomically with the ownership change. Otherwise the system can be perfectly correct about seats and still admit two people waving screenshots of the same ticket at the gate.

### Sources

- [Cloudflare documentation, Waiting Room](https://developers.cloudflare.com/waiting-room/)
- [PostgreSQL documentation, transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

## Rubric and closing

Rubric: requirements/fairness (15), contention maths (20), atomic hold + expiry/payment race (30), seat-map caching/deltas (15), anti-bot/queue (10), failure handling (10).

Closing: "Reads are approximate and cached — versioned seat-map snapshots with deltas — while writes are exact: a multi-seat hold is one conditional transaction, all-or-nothing, with ordered locking. Holds expire and sweep back to inventory, payment webhooks confirm or auto-refund, and idempotency keys make retries safe. For a stadium on-sale, a waiting room admits fans at checkout-sustainable rate with randomised early positions, because fairness and not crashing are features. The database row, never a cache or lock service, decides who got the seat."
