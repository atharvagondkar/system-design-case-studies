---
title: Design E-Commerce: Catalogue, Cart & Orders
group: Core System Design
order: 11
---
# Design E-Commerce: Catalogue, Cart & Orders

> All scale figures are hypothetical teaching numbers.

## Requirements

Browse/search a catalogue of 100M products from many sellers, product pages with price/stock by region, cart (guest + logged-in, merged on login), checkout with address/payment, order placement with inventory reservation, order tracking/cancellation/returns initiation. Sale events: 10x traffic spikes, flash deals on few SKUs. Out of scope: seller onboarding, logistics routing, recommendation ranking depth.

Targets: catalogue/search p95 < 200 ms, product page < 300 ms, checkout correctness absolute — never oversell paid orders, never double-charge, order placement idempotent. Availability: browsing 99.99%, checkout 99.95% with graceful queueing during sales. Consistency: price/stock shown may be seconds stale; price/stock at payment must be exact and revalidated.

## Capacity estimation, step by step

Assume 100M DAU on sale day, 1B product-page views/day ≈ 11,600/s average, 100k/s peak. Orders: 20M/day normal, 100M on sale day ≈ 1,160/s average, 10,000/s peak checkout. Read:write ratio ~50:1 — catalogue is a caching/search problem; orders are a correctness problem.

Catalogue storage: 100M products × ~2 KB structured data = 200 GB plus images (CDN/object storage, ~5 images × 200 KB × 100M = 100 TB). Search index with facets: several TB sharded. Price/stock updates: sellers update 10M SKUs/day; flash-sale stock decrements concentrate on few SKUs — one hot SKU selling 100k units in a minute = 1,700 decrements/s on one row, which serialises badly in a naive `UPDATE stock=stock-1`.

Cart: 50M active carts × ~1 KB = 50 GB — Redis-sized. Orders: 20M/day × ~2 KB = 40 GB/day; years of orders = tens of TB, partitioned by time/customer, archived cold.

## API and data model

```http
GET /v1/search?q&filters&cursor
GET /v1/products/{id}?region=IN -> price, stock_status, delivery_estimate
POST /v1/cart/items {sku, qty}; GET /v1/cart
POST /v1/checkout {cart_id, address_id, payment_token, idempotency_key}
 -> 201 {order_id, status: confirmed|payment_pending}
GET /v1/orders/{id}; POST /v1/orders/{id}/cancel
```

```sql
products(id, seller_id, title, attributes JSONB, category_id, status)
offers(sku, seller_id, price_minor, currency, region)   -- multiple sellers per product
inventory(sku, warehouse_id, available, reserved)       -- source of truth, transactional
carts(user_or_guest_id, items JSONB, updated_at)        -- Redis + DB persistence
orders(id, user_id, status, total_minor, idempotency_key UNIQUE, created_at)
order_items(order_id, sku, qty, unit_price_minor, seller_id, status)
payments(order_id, provider_ref, status, amount_minor)
```

Money in integer minor units; order_items snapshot price/title at purchase (catalogue changes must not rewrite history).

## Diagram

```text
Browse/search -> CDN -> catalogue/search (index + cache)
Product page -> cache -> offer svc (price/stock, short TTL)
Cart -> cart svc (Redis, async persist)
Checkout saga: validate -> reserve stock -> order -> payment
  -> confirm allocation  |  failure -> release stock / void pay
Order events -> Kafka -> fulfilment, notifications, analytics
```

## Architecture

```text
Browse/search -> CDN -> catalogue/search service (index + cache) 
Product page  -> cache -> product service; price/stock via offer service (short TTL)
Cart          -> cart service (Redis, persisted async)
Checkout      -> order service: validate -> reserve inventory -> create order
              -> payment provider -> confirm/release reservation (saga)
              -> Kafka events: order_confirmed -> fulfilment, notifications, analytics
Inventory     -> reservation service (sharded counters for hot SKUs)
```

Checkout is a saga, not a distributed transaction: reserve stock (TTL 10 min) → authorise payment → confirm order + convert reservation to allocation; any failure compensates (release stock, void payment). Each step idempotent; a reconciler fixes stuck sagas.

## Deep dives

**Inventory and overselling.** Source of truth is transactional per SKU/warehouse. Normal SKUs: conditional update `UPDATE inventory SET available=available-:q WHERE sku=:s AND available>=:q` — atomic, no oversell. Hot SKUs: pre-split stock into buckets (e.g. 64 counters) across nodes; checkout decrements a random bucket, rebalance when buckets skew; or queue flash-sale purchases through a per-SKU sequencer that admits exactly stock-many buyers. Displayed stock ("only 3 left") is cached/approximate; reservation is exact. Multi-warehouse: allocate nearest warehouse with stock, split shipments when needed, promise delivery date from allocation result.

**Search and catalogue.** Inverted index (OpenSearch-class) sharded by category/region, with facet aggregations, typo tolerance, and ranking by relevance × conversion × seller quality. Index updates stream from product DB via CDC; seconds of lag acceptable for title/attributes, but price/stock in search results are indicative — product page and checkout revalidate. Cache product pages at CDN with short TTL + purge on price change for hot items; personalised price (member discounts) bypasses shared cache or varies by segment key.

**Cart.** Redis hash per cart, TTL 30 days, persisted to DB async for logged-in users; guest cart merges on login (sum quantities capped by stock, keep latest price snapshot for display only). Cart stores sku+qty, never trusted price — checkout reprices everything and surfaces changes to the user before payment.

**Payments and order states.** Payment via provider token; 3-D Secure/OTP flows make payment asynchronous, so order states: created → payment_pending → confirmed / payment_failed → shipped → delivered / cancelled / returned. Webhooks from provider are source of truth for payment status, verified by signature, processed idempotently; never trust browser redirect alone. Refunds are new transactions linked to order, not edits.

**Sale-day scaling.** Pre-warm caches/indexes, autoscale stateless tiers, queue checkout admission (waiting room) when order rate exceeds safe downstream capacity — a fair queue beats cascading timeouts and double submissions. Read replicas and CDN absorb browsing; writes (orders/inventory) are the protected core with load shedding of non-essential features (recommendations, reviews) first.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Monolith + Postgres | < ~1k orders/s, small catalogue | Sale spikes; team scale |
| Microservices + saga (chosen) | Scale, independent deploy, flash sales | Operational and consistency complexity |
| Managed commerce platform | Standard retail, speed | Custom flash-sale/marketplace rules, fees |

## Scaling and failure handling

Search shard loss: replica serves, slight staleness. Payment provider down: orders queue in payment_pending, reservations extended briefly, users told honestly; failover provider for new attempts. Inventory service degradation: stop confirming orders rather than oversell — browsing continues. Region failure: catalogue reads from other regions; orders homed per region with replicated records; checkout may pause in affected region rather than risk split-brain stock.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Compute | EKS/ECS + ALB | GKE + Cloud LB | AKS + Front Door |
| Catalogue/search | OpenSearch + ElastiCache | Agent Search (formerly Vertex AI Search)/Elastic on GKE | Azure AI Search |
| Orders/inventory DB | Aurora PostgreSQL sharded | AlloyDB/Spanner | Azure SQL/Cosmos DB |
| Cart/cache | ElastiCache Redis | Memorystore | Azure Managed Redis |
| Events/media | MSK + S3/CloudFront | Pub/Sub + Cloud Storage/CDN | Event Hubs + Blob/Front Door |

## Traps

- Trusting cart price at checkout; not repricing.
- `SELECT stock` then `UPDATE` race overselling hot SKUs.
- Double-charge on checkout retry (no idempotency key).
- Treating browser payment redirect as proof of payment.
- Search index as source of truth for price/stock.
- No reservation TTL: abandoned checkouts lock stock forever.

## Follow-ups, with answers

**Coupon/promotion engine?** Rules evaluated at checkout server-side with usage counters reserved like inventory (global cap, per-user cap), discount snapshot on order.

**Partial cancellation/returns?** Order_items have own status; refund per item, restock on warehouse receipt/inspection, not on pickup promise.

**Seller price wars / buy-box?** Offers per seller; buy-box winner by price+delivery+seller rating computed async, cached; checkout binds to chosen offer.

**Fraud checks?** Risk scoring before payment capture (velocity, device, address mismatch); hold high-risk orders for review without blocking browsing.

**Exactly-once order confirmation email?** Outbox pattern: order event written in same DB transaction, relayed to Kafka; consumers dedupe by order_id.

## Rubric and closing

Rubric: requirements/consistency split (15), capacity maths (15), catalogue/search caching (15), inventory reservation and hot SKU (25), checkout saga/payments idempotency (20), sale-day failure handling (10).

Closing: "Browsing is a caching and search problem at 100k views a second; checkout is a correctness problem at 10k orders a second. I keep them separate: CDN and index for catalogue with indicative prices, exact repricing and atomic inventory reservation at checkout, a saga across reservation, payment and confirmation with idempotency keys throughout, and bucketed counters or a sequencer for flash-sale SKUs. If anything must fail on sale day, it is recommendations and then checkout admission queues — never oversold stock or double charges."
