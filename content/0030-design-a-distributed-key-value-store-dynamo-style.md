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

## Deep dive — sensitivity, failure drills and operating plan

### Recomputing the ring at 3x and 10x

The baseline stores 10B keys of 1 KB: 10 TB logical, 30 TB at replication factor $N=3$, and about 45 TB after metadata, tombstones, and compaction headroom. Sixty nodes carry roughly 0.75 TB and 33k ops/s each against a 2M ops/s peak. Triple both keys and traffic and the same headroom policy implies 30B keys, about 135 TB physical, 6M ops/s, and roughly 180 nodes. At ten times, it is 100B keys, about 450 TB physical, 20M ops/s, and around 600 nodes. Storage arithmetic stays linear; operations do not. Gossip membership, token-range repair, Merkle-tree comparison, and compaction scheduling all become fleet-management problems, and a rolling upgrade touches 600 nodes rather than 60.

A useful check separates capacity from quorum amplification. With $R=W=2$, each client operation contacts at least two replicas, so replica-side work is approximately

$$
\text{replica ops/s} \approx (R \text{ or } W) \times \text{client ops/s} = 2 \times 20\text{M} = 40\text{M/s at 10x,}
$$

before read repair, hinted handoff, and anti-entropy. If traffic triples while data stays fixed, adding nodes still helps throughput but leaves each node with less data; if data triples while traffic stays fixed, cheaper high-capacity nodes may win, yet repair time per failed node rises. The first break at 3x is likely compaction debt on write-heavy ranges: pending compaction bytes grow, read amplification rises, and p99 leaves the 50 ms target even though average ops/s looks safe. At 10x, sibling creation during partitions and tombstone accumulation become correctness-adjacent costs, because application merge queues and grace-period storage grow with concurrent-write rate, not merely key count.

### Drill: partition one AZ and keep accepting cart writes

Isolate one AZ for 30 minutes while writing the same cart keys from both sides, then heal the partition. Measure write availability, p99 latency, sibling rate per 1,000 reads, hinted-handoff backlog and oldest hint age, read-repair rate, tombstone count, and time for Merkle anti-entropy to report convergence. The expected behaviour is uncomfortable but designed: both sides accept writes, some reads return siblings, and cart merge unions items rather than picking a silent winner. Degrade by raising $W$ only for payment-adjacent keyspaces, shedding analytics scans, throttling repair so foreground quorum traffic keeps its latency budget, and pausing tombstone purge until every replica has acknowledged the delete. Rollback is not restoring one side over the other; it is stopping the faulty client or coordinator version, then letting repair converge. The drill fails if acknowledged writes disappear, deleted keys resurrect, sibling rate keeps rising after heal, or repair traffic pushes p99 beyond 50 ms for more than ten minutes.

### Migration plan and decision gates

Move a keyspace by creating the new ring or table, dual-writing from the client library, backfilling token ranges, comparing sampled keys and sibling counts, then shifting reads by tenant or key prefix. Storage engineering owns ring balance and repair throttles; application teams own merge functions and must sign off sibling semantics; SRE owns AZ placement and partition drills. Promote when p99 read and write latency remain under 50 ms at peak, error rate is below the agreed budget, repair lag is bounded, and no range exceeds its compaction-debt threshold. Abort the cutover if dual-write divergence grows for two consecutive checks, hot partitions exceed twice median node load, or merge failures appear in production-shaped data. Keeping the old store readable until anti-entropy and tombstone grace have both completed is slower, but it prevents a rollback from resurrecting deletes.

Read-heavy growth is cheaper than write-heavy growth in one specific way: extra replicas can absorb reads, but every additional replica also receives writes, compaction, and repair. If the 70% read share rises to 90%, consider read replicas or client caching for catalogue keys; if writes become the majority, protect WAL fsync and compaction bandwidth before buying more read capacity.

### Sources

- [DeCandia et al., Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)
- [Apache Cassandra configuration reference](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html#commitlog_directory)

## Rubric and closing

Rubric: requirements/AP stance (20), capacity/quorum maths (20), hashing/vnodes/replication placement (20), conflicts/tombstones/repair (25), failure/partition behaviour (10), alternates judgement (5).

Closing: "Consistent hashing with virtual nodes spreads ten billion keys across the fleet; each key lives on three AZ-separated replicas, writes ack at W=2 and reads at R=2 so acknowledged writes are visible, and sloppy quorum with hinted handoff keeps the store writable through node and AZ failures. Vector clocks expose concurrent versions as siblings for the application to merge — carts union, counters commute — while tombstones, read repair and Merkle anti-entropy converge replicas. It trades strict consistency for always-on writes, and I would only pay that trade where merge semantics exist."
