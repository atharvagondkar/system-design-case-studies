---
title: Design a Distributed Key-Value Store (Dynamo-style)
group: Core System Design
order: 30
---
# Design a Distributed Key-Value Store (Dynamo-style)

> All scale figures are hypothetical teaching numbers.

## Requirements

Highly available key-value store for shopping-cart/session/catalogue-class workloads: get/put/delete by key, tunable consistency per request, always-writable during network partitions and node failures (AP in CAP terms), incremental scale-out, no single point of failure. Values up to ~1 MB. Out of scope: secondary indexes/transactions (mention limits), strong consistency as default.

Targets: p99 read/write < 50 ms intra-region, availability 99.99%+ for writes, durability via replication across AZs, predictable behaviour under failure over perfect consistency.

## Capacity estimation, step by step

Assume 10B keys, average value 1 KB → 10 TB logical; replication factor N=3 → 30 TB physical, plus version metadata/tombstones/compaction headroom ×1.5 → ~45 TB. Nodes with 4 TB NVMe usable → ~12 nodes minimum for storage; throughput drives more: 2M ops/s peak (70% reads), node handling ~50k ops/s with quorum coordination → 40+ nodes. Provision ~60 nodes across 3 AZs: 45 TB / 60 = 0.75 TB and 2M / 60 ≈ 33k ops/s per node, leaving headroom below the hypothetical 50k ops/s node limit.

Quorum maths: N=3, write quorum W=2, read quorum R=2 → R+W>N, a strict-quorum read intersects the write quorum and sees the latest acknowledged write, absent concurrent versions or sloppy-quorum writes. Latency is set by the second-fastest of 3 responses (p99 of 2-of-3 beats waiting for 3-of-3). Sloppy quorum + hinted handoff during failures keeps writes available when a replica is down (write to next healthy node with hint to deliver later).

Vector clock metadata per key small (few entries); sibling versions from concurrent writes stored until reconciled — application or last-writer-wins policy decides.

## API and data model

```text
PUT key value {context: vector_clock, W} -> ok / siblings conflict info
GET key {R} -> value(s) + context; DELETE key (tombstone)
Client library: coordinator selection, quorum, retries, sibling reconciliation hooks
```

```text
Partitioning: consistent hashing ring, virtual nodes (vnodes) per physical node
Replication: key -> preference list of N nodes on ring (AZ-aware placement)
Storage engine per node: LSM tree (memtable + SSTables, Bloom filters, compaction)
Versioning: vector clocks; tombstones with grace period before purge
Membership: gossip protocol, failure detection (phi accrual), Merkle-tree anti-entropy
```

## Architecture

```text
Client -> coordinator node (any node / client-side routing to preference list)
Write: coordinator -> N replicas in parallel; ack after W replicas persist (fsynced WAL + memtable; memtable alone is RAM)
Read: coordinator -> R replicas; return newest by vector clock; read repair stale
Background: hinted handoff delivery, anti-entropy (Merkle trees), compaction, rebalancing
Ring membership via gossip; vnode tokens balance load and speed recovery
```

LSM storage suits write-heavy quorum replication: sequential WAL + memtable flush, Bloom filters avoid disk reads for absent keys, compaction merges SSTables dropping tombstones/superseded versions after grace.

## Deep dives

**Consistent hashing and vnodes.** Key hashed to ring position; next N distinct physical nodes (skipping same-AZ duplicates) hold replicas. Vnodes (tens of tokens/node; Apache Cassandra's current `num_tokens` default is 16, legacy clusters used 256) smooth load imbalance and let a joining node take small slices from many nodes, parallelising rebalance. Adding capacity = add nodes, ring rebalances incrementally, no downtime, no rehash-everything.

**Quorum and consistency tuning.** R=W=1: fastest, stale reads, write conflicts likely. R+W>N: read-your-acknowledged-write absent concurrency. W=N: durable writes, unavailable if any replica down. Per-operation choice lets cart writes favour availability (merge siblings: union of items) while payment-adjacent reads use stronger settings. Sloppy quorum sacrifices strict guarantee during failures for availability — state exactly when (only when preference-list nodes unreachable).

**Conflicts and reconciliation.** Concurrent writes create siblings (vector clocks incomparable). Application merge functions: cart union, counter increments as commutative ops, or LWW with timestamps (clock skew can silently drop writes — acceptable only where loss is tolerable). Read repair and anti-entropy converge replicas; sibling explosion monitored as application bug signal. Delete = tombstone version; purge only after all replicas acknowledge + grace period, else deleted keys resurrect from a stale replica rejoining.

**Failure detection and recovery.** Gossip membership with phi-accrual suspicion; temporary failure → hinted handoff (coordinator stores hint, delivers on return; hints expire). Permanent loss → replica repair streams ranges from surviving replicas, throttled. Merkle trees per token range compare replica state efficiently to find divergent keys without full scans.

**Hot partitions and skew.** Celebrity key / hot tenant overloads its replicas: client-side caching, key splitting for counters, adaptive replication (extra copies of hot keys served for reads). Partition size variance from value-size skew handled by vnode load metrics and token movement.

## Diagram

```text
 Client --> coordinator (any node)
                | hash(key) -> ring position
                v
        preference list N=3 (AZ-aware, vnodes)
        /             |              \
 [Replica AZ-1] [Replica AZ-2] [Replica AZ-3]
  WAL+memtable   WAL+memtable   WAL+memtable
  SSTables       SSTables       SSTables
 Write ack at W=2; read R=2, newest vector clock,
 then read-repair stale replicas.
 Down replica: sloppy quorum -> hinted handoff on return
 Background: gossip, Merkle anti-entropy, compaction
 Siblings -> app merge (cart union) or LWW if loss is OK
```

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Dynamo-style AP (chosen) | Always-writable, scale-out, partition tolerance | Conflicts/siblings; no transactions/indexes |
| CP store (Spanner/Cockroach/etcd-class) | Strong consistency, SQL/transactions | Write availability under partition, latency |
| Single-primary DB + replicas | Simplicity, queries | Write scaling, failover windows |
| Managed DynamoDB/Cassandra | Ops offload, proven | Cost model, tuning limits, lock-in |

Decision rule: if the business can merge concurrent versions (carts, sessions, catalogues), AP wins; if it cannot (balances, inventory), choose CP and pay availability/latency.

## Scaling and failure handling

Node join/leave: token ranges stream, quorum operations continue. AZ loss: N=3 across AZs, W=2/R=2 still satisfiable in surviving AZs. Network partition: both sides accept writes (sloppy quorum), siblings reconciled after heal — availability chosen explicitly. Disk failure: replica rebuilt from peers; WAL + synchronous quorum ack bounds loss. Compaction debt: monitor pending bytes; throttle writes before read latency collapses.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Managed equivalent | DynamoDB (not the Dynamo paper system; eventual/strong reads, no exposed vector clocks) | Bigtable / Firestore (stronger consistency; not AP equivalents) | Cosmos DB (five tunable consistency levels) |
| Self-hosted | EC2 NVMe + Cassandra/Scylla | Compute Engine + Cassandra | VMs + Cassandra |
| Backup | S3 snapshots | Cloud Storage | Blob Storage |
| Monitoring | CloudWatch + Prometheus | Cloud Monitoring | Azure Monitor |

Sources (verify current docs): Apache Cassandra configuration https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html#commitlog_directory ; AWS DynamoDB consistency https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/CostOptimization_TableUsagePatterns.html ; Microsoft Cosmos DB consistency levels https://learn.microsoft.com/mt-mt/azure/cosmos-db/consistency-levels .

## Traps

- LWW everywhere by default; silent lost updates under clock skew.
- Tombstones purged too early; deleted data resurrects.
- N=3 all in one AZ (replication theatre).
- No sibling handling in application; conflicts become errors/loss.
- Ring without vnodes: brutal rebalance and hot nodes.
- Treating AP store as transactional database.

## Follow-ups, with answers

**Secondary index / query by attribute?** Materialised views/index tables maintained async (eventual), or choose a CP/SQL store; scatter-gather queries do not scale.

**Multi-region active-active?** Replication across regions async with vector clocks; conflict rate rises with latency; region-local quorum + cross-region anti-entropy.

**Read latency optimisation?** R=1 with read repair, client-side coordinator near replicas, hedged requests, Bloom filters + block cache tuning.

**Backup/restore point-in-time?** Snapshots per node coordinated by token range + WAL archive; restore is a rebuild, test it.

**When to choose CP instead?** Money, inventory, uniqueness constraints — anywhere merge is impossible or regulated.

## Rubric and closing

Rubric: requirements/AP stance (20), capacity/quorum maths (20), hashing/vnodes/replication placement (20), conflicts/tombstones/repair (25), failure/partition behaviour (10), alternates judgement (5).

Closing: "Consistent hashing with virtual nodes spreads ten billion keys across the fleet; each key lives on three AZ-separated replicas, writes ack at W=2 and reads at R=2 so acknowledged writes are visible, and sloppy quorum with hinted handoff keeps the store writable through node and AZ failures. Vector clocks expose concurrent versions as siblings for the application to merge — carts union, counters commute — while tombstones, read repair and Merkle anti-entropy converge replicas. It trades strict consistency for always-on writes, and I would only pay that trade where merge semantics exist."
