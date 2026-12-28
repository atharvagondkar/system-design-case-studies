---
title: Design a Distributed Message Queue (Kafka-like)
group: Core System Design
order: 17
---
# Design a Distributed Message Queue (Kafka-like)

> All scale figures are hypothetical teaching numbers.

## Requirements

Publish/subscribe log: producers append messages to topics; consumers read in order per partition, at their own pace, with replay from any offset within retention. Consumer groups: each group gets every message, partitions split among group members. Durability: acknowledged messages survive broker loss. Throughput over per-message latency; ordering per key (same key → same partition → ordered). Out of scope: per-message routing/filtering, transactions across topics (mention exactly-once semantics), request-reply.

Targets: produce p99 < 50 ms with acks=all, consumer lag visible, retention 7 days default, no acknowledged data loss with single broker/AZ failure.

## Capacity estimation, step by step

Assume 10M messages/s peak ingest, average 1 KB → 10 GB/s ingress. Replication factor 3 → 30 GB/s of disk writes cluster-wide. Retention 7 days: 10 GB/s × 604,800 s ≈ 6 PB logical, 18 PB with replication — before compression (batch compression typically 3–5x on text/JSON, bringing physical to ~4–6 PB). Consumers: fan-out to 5 groups average → egress up to 50 GB/s. These numbers demand sequential disk I/O, zero-copy reads, batching everywhere, and many brokers: at ~500 MB/s sustained write per broker (NVMe, replicated), ingest alone needs ~60 brokers; provision ~150 across 3 AZs for egress, rebuild headroom and failure.

Partitions: parallelism unit. If a consumer instance processes 10k msg/s, a topic at 1M msg/s needs ≥100 partitions for one group to keep up. Cluster-wide maybe 200k partitions; per-broker partition count limits (metadata, file handles, leader election time) become a real constraint — thousands per broker is the practical ceiling, driving broker count as much as throughput.

## API and data model

```text
Producer: send(topic, key, value, headers) -> {partition, offset} (async, batched)
Consumer: subscribe(group, topics); poll() -> records; commit(offset per partition)
Admin: create_topic(name, partitions, replication, retention); alter retention
```

```text
Topic -> partitions (append-only logs); partition -> segments (files, e.g. 1 GB)
Record batch: base_offset, timestamp, producer_id, sequence, compressed records
Offset index: sparse (offset -> file position); time index: timestamp -> offset
__consumer_offsets: group -> partition -> committed offset (compacted topic)
Metadata: controller quorum (KRaft/Raft) holds topic/partition/leader state
```

## Diagram

```text
Producers --batch, hash(key)--> partition leaders (brokers)
Leaders append segment log; followers fetch-replicate; ISR set
acks=all -> ack after ISR replication (min.insync.replicas=2)
Consumers fetch + commit offsets; controller (Raft): elections
Old segments -> tiered object storage; brokers keep hot tail
```

## Architecture

```text
Producers --batch, partition by hash(key)--> partition leaders (brokers)
Leaders append to segment log; followers replicate (fetch); ISR tracks in-sync set
acks=all: ack after ISR replication; min.insync.replicas=2
Consumers fetch from leaders (or followers for rack-aware reads), commit offsets
Controller: leader election, partition assignment, metadata via Raft quorum
Tiered storage: old segments -> object storage, brokers keep hot tail
```

The log is the design: append-only sequential writes, consumers read sequentially, page cache serves hot reads, `sendfile` zero-copy moves bytes disk→socket without user-space copies.

## Deep dives

**Replication and durability.** Leader appends, followers fetch and append; in-sync replicas (ISR) are those caught up within lag bound. `acks=all` + `min.insync.replicas=2` (RF=3) means acknowledged writes survive one broker loss and writes refuse rather than under-replicate silently when ISR shrinks — availability traded for durability, configurable per topic. Unclean leader election (promoting out-of-sync follower) risks acknowledged loss; disable by default. High watermark = min ISR offset; consumers only read up to it, so they never see messages that later vanish.

**Producer semantics.** Idempotent producer: producer_id + per-partition sequence numbers; broker dedupes retries, giving exactly-once append per partition session. Transactions: atomic writes across partitions/topics + offset commits (consume-transform-produce exactly-once) via transaction coordinator and markers; consumers read_committed skip aborted data. Cost: latency and complexity — offer it, default to at-least-once + idempotent consumers for most.

**Consumer groups and rebalancing.** Group coordinator assigns partitions to members; membership change triggers rebalance (stop-the-world in old protocol, cooperative/incremental in new — revoke only moved partitions). Static membership avoids rebalance on brief restarts. Committed offset semantics: commit after processing (at-least-once, duplicates on crash) vs before (at-most-once, loss) — default after, with idempotent sinks. Lag = log-end offset − committed; alert on lag growth rate, not absolute lag alone.

**Retention and compaction.** Time/size retention deletes whole segments. Log compaction keeps latest value per key forever (changelog/state topics): cleaner rewrites segments dropping superseded keys; tombstones (null value) delete keys after grace period. Tiered storage moves sealed segments to object storage, decoupling retention from broker disks — retention becomes cheap, broker disk sizes for throughput and hot window.

**Hot partitions.** Key skew (one celebrity/tenant key) overloads one partition: producer-side key salting for aggregate streams, more partitions (but repartitioning breaks key ordering continuity), or custom partitioner spreading hot keys while accepting ordering loss for those keys. Monitor per-partition throughput; a partition is a single-leader bottleneck by design.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Log-based (Kafka-like, chosen) | Replay, high throughput, stream processing | Per-message ack/routing; small scale ops |
| Queue (SQS/RabbitMQ) | Task distribution, per-message delete/DLQ | Replay, ordering at scale, consumer pace control |
| Managed (MSK/Kinesis/Pub/Sub) | Ops offload | Cost, limits (shard/partition), lock-in |
| DB outbox + polling | Low volume, transactional source | Throughput, latency, replay ergonomics |

## Scaling and failure handling

Add brokers, reassign partitions (throttled replication to avoid saturating network). Broker death: leaders fail over to ISR followers in seconds; under-replicated partitions alert. AZ loss: RF=3 across AZs keeps ISR≥2 if min.insync=2 — writes continue. Disk full is the classic self-inflicted outage: retention enforcement, per-topic quotas, alerts at 70%. Controller quorum loss: metadata frozen, data path continues for existing leaders until elections needed.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Managed log | MSK / Kinesis | Pub/Sub / Managed Kafka | Event Hubs (Kafka API) |
| Self-hosted | EKS/EC2 NVMe | GKE/Compute Engine | AKS/VMs |
| Tiered storage | S3 | Cloud Storage | Blob Storage |
| Schema registry | Glue Schema Registry | Pub/Sub schemas | Schema Registry |
| Monitoring | CloudWatch + Prometheus | Cloud Monitoring | Azure Monitor |

## Traps

- acks=1 or min.insync=1 silently losing acknowledged data on leader death.
- Too few partitions: consumer parallelism capped forever (increasing partitions breaks key ordering).
- Committing offsets before processing, then crashing.
- No compression/batching: 10x cost for same throughput.
- Treating it as a task queue with per-message deletes.
- Unbounded retention filling broker disks.

## Follow-ups, with answers

**Ordering across keys?** Not provided; use one partition (throughput cap) or key design that co-locates what must be ordered.

**Exactly-once end to end?** Idempotent producer + transactions + read_committed + idempotent/external sink coordination; outside the log, the sink must participate or dedupe.

**Schema evolution?** Registry with compatibility checks (backward/forward), Avro/Protobuf; producers/consumers deploy independently.

**Multi-region replication?** Async mirroring (MirrorMaker-style) with offset translation; active-active same-topic writes conflict on ordering — prefer region-local topics + aggregation.

**Consumer poison message?** Skip after N failures to DLQ topic with original headers; partition must not stall forever on one record.

## Deep dive — sensitivity, failure drills and operating plan

### Throughput is a disk and network budget

At $10$ million messages/s of $1$ KB, ingress is $10$ GB/s, replication factor three makes $30$ GB/s of writes, seven days is about $6$ PB logical and $18$ PB replicated before compression, and five consumer groups can pull $50$ GB/s. Roughly $60$ brokers cover ingest at $500$ MB/s each; about $150$ are provisioned for egress, rebuilds and failure. Triple ingest to $30$ million messages/s and those become $30$ GB/s in, $90$ GB/s replicated, $18$ PB logical retention, $54$ PB replicated, and perhaps $150$ GB/s of consumer egress. Broker count for ingest alone rises toward $180$, with a realistic fleet near $450$. Compression at $3$–$5\times$ rescues storage and network only if producers actually batch; small unbatched records from chatty clients quietly remove that assumption.

At $10\times$:

$$
100\mathrm{M\ msg/s}\times1\ \mathrm{KB}=100\ \mathrm{GB/s},\qquad
100\times3=300\ \mathrm{GB/s\ replicated\ writes}
$$

Seven-day retention reaches about $60$ PB logical and $180$ PB replicated before compression, while consumer fan-out could demand $500$ GB/s. Around $600$ brokers would be needed for ingest arithmetic and perhaps $1{,}500$ provisioned. What breaks first is not a single broker's NVMe; it is partition leadership balance, controller metadata for hundreds of thousands of partitions, and rebuild traffic after failures. A dead broker's partitions must re-replicate while live traffic continues, so headroom is a durability feature. Tiered storage changes the retention bill, moving sealed segments to object storage, but the hot tail, page cache and leader network still size the fleet. Hot keys remain immune to cluster size: one partition has one leader, however many brokers watch.

### Drill: an availability zone disappears during peak produce

Remove one AZ carrying a third of partition leaders while producers use `acks=all` and `min.insync.replicas=2`. Detection is immediate and specific: under-replicated partitions spike, ISR shrink events surge, produce p99 crosses $50$ ms, and consumer high watermarks stall on partitions electing new leaders. The streaming SRE confirms elections choose only in-sync replicas, refuses unclean leader election as a shortcut, and throttles partition reassignment so rebuild traffic does not strangle surviving leaders. Producers with insufficient ISR receive explicit errors and back off with jitter rather than retrying in lockstep. Consumers keep reading committed data up to the high watermark; lag alerts fire on growth rate, not merely absolute lag. Recovery is declared when under-replicated partitions return to zero, ISR sizes are restored, and an offset audit shows no acknowledged message missing. Only then are reassignment throttles relaxed.

### Rolling out tiered storage without losing replay

Streaming platform owns broker and tiering configuration; topic owners classify retention and replay needs; SRE owns rebuild throttles; data governance approves object-storage residency. Begin with a high-volume, low-criticality topic, tiering sealed segments while keeping the hot window on broker disks. Verify consumer replay from old offsets, segment deletion after retention, and restore behaviour when object storage is slow. Success requires produce p99 still under $50$ ms, replay throughput meeting incident-recovery needs, broker disk headroom above $30\%$, and cost per retained terabyte falling as modelled. Abort if remote reads stall consumer groups during a replay drill, if compaction topics behave unexpectedly across tiers, or if deletion lags create compliance risk. Expansion proceeds topic class by topic class; a flag day across $200{,}000$ partitions is how a storage saving becomes an outage.

### Consumer lag is a business signal

Lag in messages is an engineering number; lag in time is the one product teams understand. A group $10$ million messages behind on a topic producing $1$ million/s is ten seconds stale, while the same count on a slow topic may mean hours. Report both, with the age of the oldest unprocessed message and the catch-up rate at current consumer throughput. That framing prevents two opposite errors: paging for harmless backlog on an analytics topic, and calmly watching a fraud-detection consumer drift minutes behind payments.

### Sources

- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Confluent documentation, replication and in-sync replicas](https://docs.confluent.io/kafka/design/replication.html)

## Rubric and closing

Rubric: requirements/ordering scope (15), capacity incl. replication/retention maths (25), log/segment/zero-copy design (20), ISR durability semantics (20), consumer groups/offsets (10), failure/scaling (10).

Closing: "Topics split into partitioned append-only logs; producers batch and partition by key, leaders append sequentially and replicate to followers, and acks=all with min.insync=2 means acknowledged messages survive a broker loss. Consumers pull at their own pace, commit offsets after processing, and replay from retention when they need to — that replay is what separates a log from a queue. Compression, page cache and zero-copy reads make 10 GB/s ingest feasible, tiered storage makes retention cheap, and idempotent producers plus transactions are available where exactly-once justifies their cost."
