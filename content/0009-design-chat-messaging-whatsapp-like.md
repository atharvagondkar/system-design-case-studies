---
title: Design Chat / Messaging (WhatsApp-like)
group: Core System Design
order: 9
---
# Design Chat / Messaging (WhatsApp-like)

> All scale figures are hypothetical teaching numbers.

## Requirements

1:1 and group chat (up to 1,024 members), text/media/voice notes, delivery + read receipts, typing/presence, offline delivery, multi-device sync, end-to-end encryption (E2EE) for message content. Ordering within a conversation must be consistent for all participants; duplicates must not display twice. Out of scope: voice/video calls (separate media plane), channels/broadcast (pub/sub case).

Targets: send-to-delivered p95 < 500 ms when recipient online; message loss effectively zero once server acknowledges; presence may be stale by seconds. Availability over consistency for presence/typing; durability over latency for message storage.

## Capacity estimation, step by step

Assume 2B users, 500M DAU, 100B messages/day. Average 100B/86,400 ≈ 1.16M msg/s; peak ~3M/s. Average message 100 B text; with metadata/indexing ~500 B stored per recipient-copy. If stored once per conversation plus per-user inbox pointers: 100B × 500 B = 50 TB/day before replication; ×3 replication = 150 TB/day. Retention drives fleet size, so messages are deleted from servers after delivery to all devices where product policy allows (E2EE systems minimise server retention), keeping undelivered + recent sync window (e.g. 30 days) hot.

Connections: 500M DAU, ~200M concurrent sockets at peak. One server holds ~500k–1M idle WebSocket connections with tuned buffers (each ~10 KB state → 5–10 GB RAM per million). Fleet: 200M/750k ≈ 270 gateway servers minimum; provision ~600 across regions for headroom and AZ loss. Media: 10B media messages/day × 300 KB average = 3 PB/day upload — direct-to-object-storage with CDN download, never through chat servers; dedupe by content hash (forwarded videos stored once).

Group fan-out: average group 10 members; a 1,024-member group message = 1,023 deliveries. Write amplification is the hidden cost: 100B messages × average 3 recipients ≈ 300B delivery operations/day.

## API and data model

```text
WS: send {conv_id, client_msg_id, ciphertext, type} -> ack {server_msg_id, seq}
WS push: {conv_id, seq, sender, ciphertext, ts}; receipts {conv_id, seq, state}
REST: POST /groups, GET /conversations/{id}/messages?before_seq&limit (sync)
```

```sql
messages(conv_id, seq, msg_id, sender_id, ciphertext, ts, PRIMARY KEY(conv_id, seq))
inbox(user_id, conv_id, last_seq, unread_count)       -- per-user conversation list
devices(user_id, device_id, push_token, identity_key)  -- E2EE keys, per device
group_members(group_id, user_id, role, joined_seq)
```

`client_msg_id` (UUID from sender) makes sends idempotent; `seq` is a per-conversation sequence assigned by the server shard owning the conversation, giving total order per conversation without global ordering.

## Diagram

```text
Client --WSS--> connection gateway (socket, auth, heartbeat)
  -> chat svc (shard by conv): assign seq -> persist -> ack sender
  -> fan-out: online? recipient gateway : store + push notify
Media -> presigned upload -> object store/CDN (key+hash in message)
Presence/typing -> ephemeral pub/sub (never persisted)
```

## Architecture

```text
Client --WSS--> connection gateway (holds socket, auth, heartbeat)
   -> chat service (sharded by conv_id): assign seq, persist, ack sender
   -> fan-out: recipient online? push via their gateway : store + push notification
Media: client -> presigned upload -> object store/CDN; message carries media key+hash
Presence/typing: ephemeral pub/sub, never persisted
```

Gateways are stateful only in sockets; a routing table (Redis) maps user_id → gateway node(s). Chat service shards by conversation so sequencing is single-writer per conversation. Persistence before ack: sender's single tick means "stored durably", double tick means "delivered to recipient device", blue means read — receipt semantics users actually understand.

## Deep dives

**E2EE (Signal-style).** Each device has identity + prekeys published to server; sender establishes session (X3DH) and ratchets keys per message (Double Ratchet), so server stores only ciphertext and cannot read content — which also means server-side search, spam content scanning, and message recovery are impossible by design; search is on-device, abuse handling relies on user reports with voluntarily forwarded plaintext. Group E2EE: sender-keys (one symmetric key per sender per group, distributed via pairwise channels) to avoid encrypting 1,023 copies. Multi-device: each device is its own endpoint; sender encrypts per recipient device or syncs via encrypted device-to-device channel.

**Offline and sync.** Undelivered messages queue per device; on reconnect, client sends last-seen seq per conversation, server streams the gap. Push notifications (APNs/FCM) carry no content (or encrypted payload) — just "wake and sync" — because push providers are not trusted with plaintext and delivery is best-effort. Ordering edge: messages arriving while syncing must interleave by seq, handled by client buffering until gap fills.

**Presence/typing at scale.** Presence is write-heavy and low-value when exact: heartbeat every 30 s from 200M clients = 6.7M updates/s if naively stored. Instead, gateway knows socket liveness; "online" is computed from connection table on demand, "last seen" updated at disconnect (one write), typing indicators are ephemeral pub/sub to conversation participants only, dropped under load. Privacy controls (hide last seen) enforced at read.

**Hot groups and abuse.** A 1,024-member active group: fan-out 1k deliveries/message; shard fan-out workers, batch receipts (read receipts in large groups are aggregated or disabled — 1,023 blue ticks per message is receipt spam). Spam: rate limits per account/device, new-account sending caps, block/report flows, phone-number reputation; E2EE limits content-based detection, so metadata signals carry the load.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Server-stored plaintext (Slack-like) | Search, compliance, recovery | Privacy; breach impact |
| E2EE (chosen) | Consumer trust, minimal retention | No server search/recovery; multi-device complexity |
| Federated (Matrix/XMPP) | Openness, no single operator | Abuse control, consistent UX, scale ops |

## Scaling and failure handling

10x messages: shard chat service by conv_id (already), gateways scale by connections. Gateway death: clients reconnect with jittered backoff to another node; messages in flight are re-synced by seq, duplicates deduped by msg_id. Storage shard failure: replicas with synchronous ack for message writes (durability promise), async for receipts. Regional failure: conversations homed in a region fail over with data replication; accept minutes of send delay rather than split-brain sequencing.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Gateways/chat | EKS + NLB | GKE + Cloud LB | AKS + Front Door |
| Message store | DynamoDB / Cassandra on EC2 | Bigtable | Cosmos DB |
| Media | S3 + CloudFront | Cloud Storage + CDN | Blob + Front Door |
| Routing/presence | ElastiCache Redis | Memorystore | Azure Managed Redis |

## Traps

- Global message ordering (unneeded, unscalable); order per conversation only.
- Acking before durable storage; losing acknowledged messages.
- Presence writes per heartbeat into a database.
- Read receipts fan-out in huge groups.
- Push notifications containing plaintext in an E2EE product.
- No idempotency key: retry on flaky network double-sends.

## Follow-ups, with answers

**Message editing/deletion?** New event referencing original msg_id, fanned out like a message; "delete for everyone" is time-boxed and best-effort on recipient devices — say so honestly.

**Disappearing messages?** TTL metadata in ciphertext envelope; clients delete, server deletes undelivered after TTL. Screenshots remain possible; it is hygiene, not security.

**Backup/restore with E2EE?** Client-encrypted backup to cloud storage with user-held key/password-derived key; server cannot restore for you — the support cost of E2EE.

**How do you shard groups vs 1:1 uniformly?** Both are conversations with member lists; 1:1 is a group of two with special UX. One code path.

**Exactly-once delivery?** Impossible end-to-end; at-least-once transport + idempotent dedupe by msg_id + seq gives effectively-once display.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: deliveries multiply faster than messages

The baseline is $100$ billion messages/day: about $1.16$ million/s average and $3$ million/s at peak. Triple message volume and the chat service must sequence roughly $3.5$ million/s on average, $9$ million/s at peak. Tenfold volume implies $1$ trillion messages/day, about $11.6$ million/s average and $30$ million/s peak. Storage follows the retention policy. At $500$ bytes stored per message before replication, one day is $50$ TB, or $150$ TB replicated three ways. That becomes $150$ TB/day logical and $450$ TB/day replicated at $3\times$, then $500$ TB/day logical and $1.5$ PB/day replicated at $10\times$, unless delivered messages are deleted sooner.

Connections impose a different ceiling. Two hundred million concurrent sockets across roughly $600$ provisioned gateways is about $333{,}000$ sockets per gateway in normal operation, leaving headroom below the $500{,}000$–$1$ million a tuned server might hold. If concurrency triples to $600$ million, the same headroom needs about $1{,}800$ gateways; at $2$ billion concurrent sockets it needs roughly $6{,}000$, plus regional imbalance. Media grows from $3$ PB/day to $9$ PB/day and $30$ PB/day. Fan-out is the hidden multiplier:

$$
D = M \times \bar{r}, \qquad 100\ \text{billion} \times 3 = 300\ \text{billion deliveries/day}
$$

At $10\times$ messages with the same average recipients, deliveries reach $3$ trillion/day. Larger groups make this worse without any increase in sends. What breaks first is likely gateway reconnect capacity and per-conversation sequencing for hot groups, then push-notification quotas for offline users. Presence must remain derived from sockets; turning heartbeats into database writes would fail long before message storage does.

### Drill: an AZ loss triggers a reconnect storm

Terminate gateways holding $30$ million sockets and watch clients reconnect while message sends continue. Alarms fire when connection attempts exceed twice forecast for three minutes, send-to-ack p95 passes $500$ ms for online recipients, sequence-gap sync requests spike, or push backlog age exceeds two minutes. The SRE lead enforces jittered reconnect backoff at the load balancer and temporarily sheds typing indicators, presence updates, and read-receipt fan-out in large groups. Message sends, delivery receipts for 1:1 chats, and offline sync keep priority. Conversation shards whose sequencer was in the lost AZ fail over only after the old writer is fenced, preventing two servers from assigning the same sequence number. Clients dedupe by message id and buffer out-of-order arrivals until gaps fill. Rollback returns traffic to the recovered AZ in slices, watching socket churn and ack latency at each step. The drill passes only if no acknowledged message is lost and duplicate displays stay at zero in sampled clients.

### Raising the group limit beyond 1,024

The messaging PM owns the product promise, the cryptography lead owns sender-key distribution, the SRE lead owns fan-out capacity, mobile leads own sync behaviour, and Abuse owns spam controls for very large groups. Rollout starts with internal groups, then $1\%$ of eligible communities, measuring delivery latency by group size, receipt volume, key-rotation failures, and report rates. Sender-key rotation on member removal is tested explicitly, because a departed member retaining future keys would be a security failure rather than a performance bug. Promotion requires send-to-delivered p95 under $500$ ms for online members, no rise in decryption failures, and fan-out workers keeping lag below thirty seconds during peak. Abort caps new joins at the old limit and disables receipt aggregation changes if delivery lag or abuse reports climb. Existing oversized groups are grandfathered read-only for announcements rather than silently split, and rollback never weakens encryption to regain performance.

Cost reporting should distinguish socket fleet, message sequencing, media storage, and push wake-ups, because each scales with a different user behaviour. A rise in group size can increase delivery work sharply even when message count is flat, so finance and capacity reviews need deliveries, not sends alone, as their denominator.

### Sources

- [Signal Double Ratchet specification](https://signal.org/docs/specifications/doubleratchet/)
- [Signal X3DH specification](https://signal.org/docs/specifications/x3dh/)

## Rubric and closing

Rubric: requirements/receipt semantics (15), capacity — messages, sockets, fan-out (25), sequencing/idempotency (20), E2EE and its consequences (20), presence/offline sync (10), failure handling (10).

Closing: "Conversations are sharded so each has a single sequencer; senders get an ack only after durable storage, and delivery/read ticks map to real device events. Gateways hold 200M sockets and route via a Redis table, media bypasses chat servers entirely, and presence is derived from live sockets instead of heartbeat writes. Content is end-to-end encrypted with per-device keys and sender-keys for groups, which buys privacy at the honest cost of server search and recovery. Duplicates are absorbed by client message ids, so the user sees effectively-once, in-order chat."
