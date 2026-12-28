---
title: Design Pub/Sub for Live Updates (Fan-out to Millions)
group: Core System Design
order: 18
---
# Design Pub/Sub for Live Updates (Fan-out to Millions)

> All scale figures are hypothetical teaching numbers.

## Requirements

Publishers emit events on topics (match score, stock tick, breaking news, live comments); millions of subscribers receive updates in near real time over WebSocket/SSE/mobile push. Subscribers join/leave topics dynamically; slow consumers must not block publishers or other subscribers. Delivery: at-most-once for ephemeral updates (score ticks supersede), at-least-once with short replay for important events (goal alerts). Ordering per topic. Out of scope: durable event log/analytics (Kafka case), chat between users.

Targets: publish-to-subscriber p95 < 1 s, support 50M concurrent subscribers, topics from 1 subscriber to 20M (World Cup final), graceful degradation: drop/coalesce updates for slow clients rather than collapse.

## Capacity estimation, step by step

Assume 50M concurrent connections, average fan-out: 100k events/s published across topics, average subscribers per event 1,000 → deliveries = 100M/s. At 500 B per update, egress = 50 GB/s = 400 Gbps. That bandwidth, not CPU, is the bill and the bottleneck — hence update coalescing (send latest score 4x/s max per subscriber, not every tick), delta encoding, and binary framing.

Connections: 50M sockets; a tuned server holds ~500k–1M idle-mostly connections → 50–100 gateway servers minimum, provision 3x across regions for peaks/failures. Per-connection state must be tiny: subscriptions per user ~20 topics; subscription index = 50M × 20 = 1B entries — cannot centralise naively; shard by topic and by gateway.

Hot topic: 20M subscribers, 10 updates/s → 200M deliveries/s for one topic = 100 GB/s egress. No single node fans that out; need a distribution tree: publisher → regional relays → gateway servers → clients, each relay replicating to many children, so origin sends O(relays) copies, not O(subscribers).

## API and data model

```text
WS connect (auth) -> subscribe {topics:[...]} / unsubscribe
Server push: {topic, seq, ts, payload} ; heartbeat ping/pong
REST publish: POST /v1/topics/{id}/events {payload, ttl, coalesce_key}
Resume: connect with {topic: last_seq} -> replay missed (if retained) or snapshot
```

```text
Topic registry: topic_id, owner, retention (ring buffer size), coalescing policy
Subscription routing: topic -> set of gateway nodes with subscribers (not per-user lists)
Per-topic ring buffer: last N events / last T minutes for resume
Connection state (gateway-local): user, topics, last_seq per topic, send queue
```

Key abstraction: brokers track which gateways have subscribers for a topic, gateways track their own clients. Fan-out cost scales with gateways, not subscribers, until the last hop.

## Diagram

```text
Publisher -> ingest API -> topic broker (seq, ring buffer)
  -> distribution tree: regional relays -> gateway servers
  -> per-client bounded queues (coalescing) -> WebSocket/SSE
Background mobile -> push bridge (APNs/FCM), high priority only
Gateways report aggregated topic interest upstream, not per user
```

## Architecture

```text
Publisher -> ingest API -> topic broker (assign seq, ring buffer)
   -> distribution tree: regional relays -> gateway servers (subscribed topics only)
   -> per-client send queues (bounded, coalescing) -> WebSocket/SSE clients
Mobile background: push notification bridge (APNs/FCM) for high-priority topics
Control plane: topic registry, gateway membership, subscription routing gossip
```

Gateways subscribe upstream only to topics their clients want; a gateway with zero subscribers for a topic receives nothing. Subscription changes propagate gateway→broker as aggregated interest (first subscriber joins topic, last leaves), not per-user churn.

## Deep dives

**Fan-out tree and hot topics.** Tree fan-out: broker → 20 regional relays → each → 50 gateways → each → 20k clients. Each level replicates; total copies still equals subscribers at last hop (unavoidable — bytes must reach clients), but no single node sources more than its children count. For mega-topics, pre-provision tree, use multicast-friendly placement (gateways in same AZ share relay), and coalesce aggressively. Alternative pull model (clients poll CDN-cached topic snapshot every few seconds) wins for huge audiences with seconds-level freshness — a score page polling a CDN is brutally efficient; push wins for latency and interactivity. Hybrid: push for engaged/foreground, CDN snapshot polling as fallback and for overflow.

**Slow consumers and backpressure.** Per-client bounded send queue; policy per topic type: coalesce (replace pending update with newer — scores, prices), drop oldest (comments), or disconnect (client too slow to be useful; it can resume). Never let one client's TCP buffer stall a gateway's fan-out loop: non-blocking writes, per-connection byte budgets, evict chronic laggards. Publisher isolation: ingest acks after broker accepts, never waits for delivery.

**Ordering, dedupe, resume.** Per-topic sequence numbers; clients detect gaps. Ring buffer retains e.g. last 1,000 events or 5 minutes per topic; reconnecting client sends last_seq, broker/gateway replays gap or sends snapshot + "resync" marker if gap too old. At-most-once topics skip replay; important topics retain longer. Duplicate delivery after reconnect deduped by seq on client.

**Presence of interest and churn.** Flash crowds (goal scored, everyone opens app): connection storms — accept rate limiting, jittered client reconnect, pre-scaled gateway capacity for scheduled events, and admission control shedding to snapshot polling. Subscription churn aggregated at gateway; broker sees interest changes at gateway granularity.

**Auth and topic access.** Subscribe authorised per topic (private topics: signed subscription tokens with expiry, checked at gateway, cached). Publisher auth separate; rate limits per publisher/topic; payload size caps. Revoking a user mid-connection: control message to gateways to drop subscriptions.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Push tree + WebSocket (chosen) | Sub-second, interactive, many topics | Connection fleet cost/complexity |
| CDN snapshot polling | Mega-audience, seconds freshness OK | Latency; poll load if uncached |
| Managed (Pusher/Ably/Firebase) | Speed, moderate scale | Cost at 50M connections; control |
| Kafka + consumer per client | Durable replay needed | Connection fan-out not its job |

## Scaling and failure handling

Gateway death: clients reconnect (jitter) to other gateways, resume by seq; subscription interest re-registers in aggregate. Relay/broker failure: tree re-routes via alternate parents; brief duplicate/gap handled by seq. Region failure: clients steered to other regions, topics replicated with seq continuity per region (accept regional seq spaces with epoch). Load shedding order: reduce update frequency (coalesce harder), drop low-priority topics, shed to polling, protect connection acceptance for already-connected clients.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Gateways | EKS + NLB | GKE + Cloud LB | AKS + Front Door |
| Broker/relay | EKS + MSK for ingest | GKE + Pub/Sub | AKS + Event Hubs |
| Snapshot/CDN fallback | CloudFront + S3 | Cloud CDN + Storage | Front Door + Blob |
| Push bridge | SNS / AWS End User Messaging | FCM | Notification Hubs |
| Routing state | ElastiCache Redis | Memorystore | Azure Managed Redis |

## Traps

- Broker tracking per-user subscriptions centrally (1B-entry bottleneck).
- Unbounded per-client queues; one slow phone OOMs a gateway.
- Sending every tick to every subscriber with no coalescing.
- Publisher blocked on subscriber delivery.
- Reconnect storm without jitter after gateway restart.
- No sequence numbers: gaps/duplicates undetectable.

## Follow-ups, with answers

**Live comments with moderation?** Topic per stream, coalesce/drop policy, moderation filter before broker, slow-mode rate limits per user; replay short.

**Exactly-once alerts?** Persist alert events, per-user delivery tracking + push fallback; that is notification system territory — pub/sub carries the live copy.

**Per-user private topics (order updates)?** Topic per user/order with signed tokens; fan-out tiny, routing still gateway-aggregated.

**Bandwidth cost reduction?** Delta encoding, binary protocol, coalescing, CDN polling for mega-topics, regional egress placement.

**Ordering across topics?** Not guaranteed; embed timestamps/versions in payload if client must merge.

## Deep dive — sensitivity, failure drills and operating plan

### Fan-out arithmetic and the egress bill

The baseline is $50$ million concurrent connections, $100{,}000$ published events/s, average fan-out of $1{,}000$, hence $100$ million deliveries/s and, at $500$ B each, $50$ GB/s or $400$ Gbps of egress. Gateways holding $500{,}000$ to $1$ million connections imply $50$–$100$ servers minimum and roughly three times that provisioned. Triple connections and deliveries together and the system faces $150$ million sockets, $300$ million deliveries/s and $150$ GB/s egress. Gateway count rises to perhaps $450$–$900$ provisioned, but the harder problem is subscription churn and reconnect behaviour: $150$ million clients each interested in about $20$ topics is $3$ billion logical subscriptions, tolerable only because brokers track gateway-level interest, not per-user lists.

At $10\times$:

$$
500\mathrm{M\ connections},\qquad
1\mathrm{B\ deliveries/s}\times500\ \mathrm{B}=500\ \mathrm{GB/s}=4\ \mathrm{Tbps}
$$

A single hot topic with $20$ million subscribers at ten updates/s already needs $200$ million deliveries/s and $100$ GB/s; scale that audience tenfold and coalescing stops being an optimisation and becomes the product. Sending the latest score four times per second per subscriber still multiplies by audience, so delta encoding, binary framing and CDN snapshot polling for overflow are economic necessities. What breaks first is egress cost and gateway memory for send queues, followed by relay-tree imbalance when one region holds a disproportionate share of fans. Publishers remain easy to protect: ingest acknowledges at the broker and never waits for a phone on a train to acknowledge a score tick.

### Drill: a goal, then a gateway availability zone fails

During a final, drop one gateway AZ holding several million subscribers seconds after a goal event. Detection: connection count falls off a cliff, reconnect attempts exceed five times baseline, per-topic sequence gaps appear in client telemetry, and surviving gateways show send-queue depth and coalescing rates climbing. Load balancers steer reconnects with jitter enforced by client backoff; admission control sheds new low-priority subscriptions to CDN snapshot polling while protecting already-connected clients. Gateways replay from per-topic ring buffers where `last_seq` is recent, otherwise send a snapshot with a resync marker rather than pretending continuity. Important alerts also go through the mobile push bridge, because a dead WebSocket must not swallow a goal notification. Recovery requires reconnect rate normal, p95 publish-to-subscriber latency back under one second, duplicate deliveries deduplicated by sequence, and no gateway above its per-connection byte budget.

### Rolling out harder coalescing for mega-topics

Real-time platform owns gateways and relays; product owns which topics may coalesce and how stale a score may feel; mobile engineering owns reconnect jitter and snapshot fallback; SRE owns event-day pre-scaling. Start with a high-volume but non-final match, capping score updates at four per second per subscriber and comparing perceived freshness, egress per connected user, battery complaints and alert latency against control. Success is at least a $40\%$ egress reduction on the hot topic with p95 latency still under one second and no increase in sequence-gap resyncs. Abort if clients show visibly stale scores beside broadcast, if coalescing accidentally applies to at-least-once alert topics, or if slow-consumer evictions rise. The policy is per topic class, reviewed before each marquee event, and never improvised mid-final by whoever is holding the pager.

### Presence is not the same as interest

It is tempting to reuse connection state for presence, typing indicators or viewer counts, but each has different freshness and privacy properties from topic subscription. Viewer counts for a hot topic can be approximated from gateway aggregates with deliberate rounding; exact counts invite both cost and manipulation. Presence should expire aggressively and never be inferred from a socket that a mobile operating system has quietly frozen. Keeping these signals separate prevents a fan-out system optimised for scores from becoming an accidental surveillance system for people.

### Sources

- [RFC 6455, The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455)
- [Firebase documentation, Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)

## Rubric and closing

Rubric: requirements/delivery classes (15), fan-out and bandwidth maths (25), tree distribution + gateway aggregation (25), backpressure/coalescing (15), resume/ordering (10), failure/shedding (10).

Closing: "Brokers route by gateway interest, not per-user lists, and a distribution tree replicates hot topics region by region so no node sources 20M copies. Gateways hold the sockets, enforce per-client bounded queues, and coalesce superseded updates — a score tick replaces the pending one instead of queueing behind it. Per-topic sequences plus a short ring buffer make reconnects resumable, publishers never wait for subscribers, and when load exceeds push capacity we shed to CDN snapshot polling rather than fall over."
