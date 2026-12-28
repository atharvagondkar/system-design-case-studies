---
title: Design a Distributed Cache (Redis-like)
group: Core System Design
order: 29
---
# Design a Distributed Cache (Redis-like)

> All scale figures are hypothetical teaching numbers.

## Requirements

In-memory key-value cache with data structures (string, hash, list, set, sorted set), TTL expiry, eviction under memory pressure, replication for availability, persistence optional (RDB snapshots/AOF), clustering/sharding for scale beyond one node. Clients expect sub-millisecond latency, atomic operations (INCR, Lua scripts), pub/sub as bonus. Consistency: cache semantics — stale reads acceptable within replication lag; it is not the source of truth (state this boundary; some users will treat it as DB anyway).

Targets: p99 < 1 ms intra-AZ, 100k+ ops/s per node, hit ratio is the product metric for cache use, failover < 30 s.

## Capacity estimation, step by step

Assume working set 1 TB, average value 1 KB → 1B keys. Per-key overhead (dict entry, object headers, TTL, allocator fragmentation) realistically 70–100 B beyond key+value; at 1 KB values overhead ~10%, at 50 B values overhead dominates (memory 2–3x payload). Node memory 64 GB usable ~50 GB after fragmentation/replication buffers → memory alone needs 1 TB / 50 GB = 20 primaries. Throughput: 5M ops/s; a single-threaded command loop (classic Redis model) handles a hypothetical ~100–200k simple ops/s per core, so CPU needs 5M / 150k ≈ 33 primaries. Choose 32 primaries (156k ops/s and ~31 GB each) + 32 replicas = 64 nodes; benchmark the real command mix before trusting 150k.

Network: 5M ops/s × 1 KB = 5 GB/s aggregate, ~156 MB/s (~1.25 Gbit/s) per primary at 32 shards, before replication traffic. Hot key: one key at 500k ops/s exceeds a shard; needs key splitting/replication reads.

Persistence cost: AOF fsync every second, fork for snapshot copy-on-write can approach double memory transiently if most pages are touched — provision headroom or replicas snapshot instead.

## API and data model

```text
GET/SET key value EX ttl NX|XX ; DEL ; INCR ; EXPIRE/TTL
HSET/HGETALL, LPUSH/LPOP, SADD/SMEMBERS, ZADD/ZRANGE (sorted sets)
MULTI/EXEC transactions; EVAL Lua script (atomic); pipeline batches
Cluster: hash slot = CRC16(key) mod 16384; slot -> node mapping; MOVED/ASK redirects
```

```text
Entry: key, value (typed encoding: int, embstr, raw; ziplist/listpack for small collections)
Metadata: expiry time, LRU/LFU clock, refcount/encoding
Replication: primary -> replicas async stream of commands; replica offset tracking
Persistence: RDB snapshot file; AOF append log with rewrite/compaction
```

Small-collection encodings (listpack) are a major memory saver: a hash of 10 small fields stored packed, converted to hash table past thresholds.

## Architecture

```text
Clients (cluster-aware) -> hash slot -> primary node (single-thread event loop)
Primary -> async replication -> replicas (reads optional, failover candidates)
Cluster bus: gossip membership, slot map, failure detection, failover election
Persistence: snapshot/AOF to local disk -> object storage backup
Proxy option for non-cluster clients (Twemproxy/Envoy) at latency cost
```

Single-threaded command execution per node removes locking and gives atomicity per command/script free; scale by sharding, not threads (IO threads help network, not command execution).

## Deep dives

**Eviction.** Exact LRU over 1B keys is expensive; sampled approximate LRU/LFU (e.g. sample 5 keys, evict worst) is near-optimal in practice. Policies: allkeys-lru/lfu for cache, volatile-ttl for mixed, noeviction for queue-like use (writes error when full — correct failure mode there). LFU with aging beats LRU under scan/one-hit-wonder workloads. Memory fragmentation (jemalloc arenas) monitored; active defragmentation or restart-replica rotation.

**Expiry.** Lazy expiry on access + active sampling cycle deleting expired keys; TTL jitter recommended to clients to avoid mass simultaneous expiry (cache stampede on popular keys). Expired-key replication: primary synthesises DEL to replicas so expiry is consistent.

**Replication and failover.** Async replication: acknowledged writes can be lost on primary death (bounded by lag, monitored). WAIT command for clients needing replica-ack. Failover: replicas elect new primary via cluster consensus/gossip, slot map updates, clients redirect. Split-brain: minority primary keeps accepting writes briefly — min-replicas-to-write setting trades availability for safety. For cache use, loss = cold cache, stampede protection matters more than the lost writes.

**Cache usage patterns.** Cache-aside (app reads cache, miss → DB → populate) default; write-through/write-behind for specific cases. Stampede protection: request coalescing/locking per key, stale-while-revalidate (serve stale, one refresher), probabilistic early expiry. Negative caching for missing keys with short TTL. Hot key mitigation: local in-process cache tier (seconds TTL) in app, key replication/splitting for counters (sharded INCR summed on read).

**Data structures as features.** Sorted sets → leaderboards/rate limits; streams → lightweight queue; HyperLogLog → uniques; bitmaps → presence; Lua → atomic compound ops (rate limiter). Each structure's complexity documented; `KEYS *` and giant `SMEMBERS` banned in production (SCAN cursor instead) because single-threaded node blocks for everyone.

## Diagram

```text
 App clients (cluster-aware, cache-aside)
        |  slot = CRC16(key) mod 16384
        v
 +--------------+   MOVED/ASK    +--------------+
 | Primary A    |<-------------->| Primary B    |  ... 32 shards
 | slots 0-...  |  cluster bus   | slots ...    |
 | 1-thread loop|  gossip/elect  | 1-thread loop|
 +------+-------+                +------+-------+
        | async repl.                   | async repl.
        v                               v
 [Replica AZ-2]                   [Replica AZ-3]
 RDB/AOF from primary/replica --> object-storage backup
 Miss: app --> DB (coalesced) --> SET key EX ttl+jitter
 Hot key: local app cache / split key; evict: sampled LFU
```

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Redis-like in-memory (chosen) | Latency, structures, ecosystem | Memory cost; durability limits |
| Memcached | Simple cache, multithreaded, slab efficiency | No structures/replication/persistence |
| CDN/edge cache | HTTP content, global | App data, invalidation control |
| DB buffer pool only | Simplicity, small scale | DB becomes bottleneck |

Managed (ElastiCache/Memorystore) vs self-hosted: managed until cost/customisation at fleet scale justifies ops team.

## Scaling and failure handling

Resharding: migrate hash slots node-to-node with ASK redirects, throttled. Node death: failover to replica, clients retry with backoff; cold-cache stampede damped by coalescing + DB protection (rate-limit DB reads during warm-up). AZ loss: replicas across AZs, primaries re-elected. Memory pressure: eviction metrics alert before hit ratio collapses; big-key detection (keys > 1 MB) via sampling scans.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Managed cache | ElastiCache for Valkey/Redis OSS, MemoryDB | Memorystore for Valkey/Redis Cluster | Azure Managed Redis |
| Self-hosted | EC2/EKS memory-optimised | Compute Engine/GKE | VMs/AKS |
| Backup | S3 snapshots | Cloud Storage | Blob Storage |
| Monitoring | CloudWatch + exporter | Cloud Monitoring | Azure Monitor |

Sources (service names, verify current docs): AWS ElastiCache docs https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/related-services-choose-between-memorydb-and-redis.html ; Google Cloud Memorystore docs https://docs.cloud.google.com/memorystore/docs ; Microsoft Azure Managed Redis https://azure.microsoft.com/en-ca/products/managed-redis (Azure Cache for Redis tiers are retiring; check dates there).

## Traps

- Treating cache as durable source of truth without persistence/replication settings to match.
- No TTLs: stale data forever, memory full of junk.
- Hot key / big key blocking single-threaded node.
- `KEYS *` in production code.
- Mass expiry at same second → DB stampede.
- Eviction policy noeviction on a cache (writes fail) or allkeys-lru on a queue (jobs evicted).

## Follow-ups, with answers

**Stronger durability?** AOF fsync always (latency cost), WAIT for replica acks, or use MemoryDB/DB-backed variant; state trade-off numbers.

**Multi-region active-active cache?** Async cross-region replication with conflict policy (last-writer-wins by timestamp); invalidation messages; accept stale reads.

**Cache invalidation strategy?** TTL default; explicit delete on write (cache-aside), versioned keys for config-like data, pub/sub invalidation for local tiers.

**Memory cost optimisation?** Smaller values (compression for >1 KB), listpack thresholds, LFU eviction, tiered RAM+SSD for colder data (verify current product names/limits in vendor docs).

**Pub/sub reliability?** Fire-and-forget; use streams with consumer groups when delivery matters.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: memory, command CPU and the hot shard

Start from a 1 TB working set, about 1B keys at 1 KB, 5M ops/s, and 32 primaries with 32 replicas ($32+32=64$ nodes). Each primary then holds roughly 31 GB and serves about 156k ops/s, already close to the assumed 150k simple-ops ceiling for one command thread. If both data and traffic triple, the fleet needs about 96 primaries and 96 replicas to preserve the same per-node load; aggregate value traffic rises from 5 GB/s to 15 GB/s before replication. At ten times, the equivalent design is roughly 320 primaries plus 320 replicas, 10 TB of working set, 50M ops/s, and 50 GB/s of client value traffic. That is operable only with automated slot balancing, because manual resharding and gossip-driven failure detection become the product.

The sizing rule is a maximum, not a sum:

$$
N_{\text{primary}}=\max\left(\left\lceil\frac{\text{working set}}{50\ \text{GB}}\right\rceil,\left\lceil\frac{\text{ops/s}}{150{,}000}\right\rceil\right).
$$

Value size changes the answer sharply. If average values fall from 1 KB to 50 B while key count stays at 1B, payload drops to 50 GB but 70-100 B of per-key overhead still implies roughly 120-150 GB resident, so a naive payload calculation under-provisions by about 3x. Conversely, 10 KB values make network and replication bandwidth bind before command CPU. What breaks first at 3x is therefore the hottest primary, especially a 500k ops/s hot key that no amount of average fleet capacity fixes. At 10x, snapshot fork memory, AOF rewrite, replica full-sync bandwidth, and slot-migration time break next; a replica catching up on 31 GB is routine, while hundreds doing so after an AZ event can saturate the network that clients need.

### Drill: kill a primary during a popular-key expiry

In staging, expire a synthetic hot key, kill its primary, and replay cache-aside traffic at twice normal miss rate. Watch failover time against the 30-second target, hit ratio, `evicted_keys`, replica offset lag, p99 latency, MOVED/ASK rate, and database queries generated by misses. A healthy response promotes a replica, clients back off with jitter, request coalescing allows one loader per key, and stale-while-revalidate serves the previous value for a bounded window. Degradation levers are explicit: enable the local in-process tier for the hot key, split a counter key, pause slot migration and snapshot jobs, and rate-limit miss traffic to the database even if some requests receive stale data. Rollback means returning traffic to the prior slot map only if the promoted replica is unhealthy; otherwise, do not flap ownership back during the incident. Abort the drill if database load exceeds its agreed ceiling or p99 stays above 2 ms for five minutes after failover.

### Rollout and migration discipline

Introduce a new eviction policy, encoding threshold, or cluster topology on one shard group, then migrate hash slots in small batches during low traffic with replication lag checked before each batch. The cache-platform team owns slot movement and failover, application owners own TTL jitter and stampede protection, database owners set the miss-load ceiling, and SRE owns AZ placement. Success requires hit ratio within 2 percentage points of baseline, p99 under 1 ms intra-AZ, no sustained eviction spike, and replica lag returning to near zero after migration. Stop migration if p99 exceeds 2 ms, hit ratio falls more than 2 points, memory fragmentation pushes resident memory above the safe watermark, or clients show a rising redirect loop. Because this is a cache, the acceptable rollback is usually to discard and rewarm; that option disappears for queues or rate-limit state, which must be labelled and migrated as data, not cache.

Replication choice also changes the bill. Moving from one replica to two for the hottest shard groups raises node count by about 16 nodes at baseline, 48 at 3x, and 160 at 10x if applied everywhere. Apply that insurance selectively to shards whose loss would stampede a fragile database, not uniformly to keys that can be rebuilt cheaply from a primary store.

### Sources

- [Redis, Durability and high availability](https://redis.io/docs/latest/operate/rs/7.8/databases/durability-ha/)
- [Valkey project](https://valkey.io/)

## Rubric and closing

Rubric: requirements/consistency boundary (15), memory/overhead/throughput maths (25), sharding/replication/failover (20), eviction/expiry (20), usage patterns/stampede (15), failure handling (5).

Closing: "Shard by hash slot across single-threaded nodes — atomicity without locks — replicate asynchronously across AZs, and let sampled LFU eviction plus TTLs manage memory. Per-key overhead decides real capacity, so small-collection encodings and value-size discipline matter as much as node count. Clients use cache-aside with coalescing and TTL jitter to prevent stampedes, hot keys get local tiers or splitting, and failover trades a few lost writes for thirty-second recovery, which is the right bargain for a cache."
