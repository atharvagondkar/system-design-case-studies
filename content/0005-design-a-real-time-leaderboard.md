---
title: Design a Real-Time Leaderboard
group: Core System Design
order: 5
---
# Design a Real-Time Leaderboard

> Hypothetical teaching numbers throughout.

## Requirements

Show top 100 players globally and per region/friend group, plus "your rank" and neighbours (±5) for any player, updated within ~1 second of a score change. Scores only increase within a season (points/XP); seasons reset monthly with archived final standings. Ties need a deterministic rule — earlier achievement ranks higher.

Non-functional: rank lookup p99 < 50 ms, top-100 reads p99 < 20 ms (cacheable), score ingestion must not lose updates during a tournament final spike. Exact rank for every player is required — approximate rank ("top 3%") is a different, easier product; I will note where approximation becomes necessary.

## Capacity estimation, step by step

Assume 50M players per season, 5M daily active, each generating 20 score events/day: 100M updates/day ≈ 1,160/s average, ~10,000/s peak, and a tournament final might spike to 100,000/s for minutes. Reads: 20M leaderboard views/day ≈ 230/s average, 5,000/s peak — but top-100 is identical for everyone, so it is served from cache and origin read load is mostly "my rank" lookups.

Storage per board: 50M members × (member id 8 B + score 8 B + overhead). In a Redis sorted set, real overhead is ~100–150 B/member once dict and skiplist pointers count: 50M × 130 B ≈ 6.5 GB for one global board. Regional boards (say 10) and friend boards multiply this; friend boards cannot be materialised per user (50M boards), so they are computed at read time from friends' scores.

The maths says one Redis sorted set can hold the global board, but a single node at 100k writes/s plus rank queries is hot; shard by player id for writes, or accept one well-provisioned primary with replicas for reads since 10k writes/s is well within Redis capacity (~100k+ simple ops/s).

## API and data model

```http
POST /v1/scores        {player_id, delta, event_id, season_id} -> {score, rank}
GET  /v1/leaderboard?scope=global|region:IN&limit=100
GET  /v1/leaderboard/me?scope=global -> {rank, score, neighbours:[...]}
GET  /v1/leaderboard/friends -> ranked friends (computed on read)
```

```text
Redis ZSET  board:{season}:{scope}   member=player_id, score=points (tie-break encoded)
Redis HASH  player:{id}              display name, avatar, region
Postgres    score_events(event_id PK, player_id, delta, ts)  -- durable log, dedupe
            seasons(id, starts_at, ends_at, status)
```

Tie-breaking inside a sorted set: members with equal score sort lexicographically, which is arbitrary. Encode score as `points * 10^7 + (10^7 - seconds_into_season / 100)`-style composite so earlier achievement wins — check float64 precision: integers up to 2^53 are exact, so points up to ~10^8 with 7 tie-break digits is safe.

## Diagram

```text
Game servers -> Kafka (by player) -> score writer (dedupe event_id)
  -> Postgres event log -> Redis sorted sets (ZINCRBY)
Client -> API --+-- top-100 from cache (1s TTL)
                +-- my rank: ZREVRANK + neighbours
                +-- friends: pipelined ZSCORE, sort in API
Season end -> snapshot job -> object-storage archive -> new boards
```

## Architecture

```text
Game servers --score events--> Kafka (partitioned by player_id)
   --> score writer (dedupe by event_id) --> Postgres event log
                                          --> Redis ZINCRBY board keys
Client --> API --> top-100: CDN/Redis cache (1s TTL)
               --> my rank: ZREVRANK + ZRANGE neighbours
               --> friends: fetch friends' scores (pipeline ZSCORE), sort in API
Season end --> snapshot job --> archive to object storage --> new empty boards
```

Kafka partitioning by player keeps one player's events ordered; the writer is idempotent because `event_id` is the Postgres primary key and Redis increments only after a successful insert — replaying the topic rebuilds Redis exactly, which is also the disaster-recovery story.

## Deep dives

**Why sorted sets.** `ZINCRBY` update O(log N), `ZREVRANK` exact rank O(log N), `ZREVRANGE 0 99` top-100 — all three core operations are native. The alternative, SQL `ORDER BY score DESC LIMIT 100` with an index, serves top-100 well but "my rank" needs `COUNT(*) WHERE score > mine`, an index scan over potentially millions of rows per request.

**Sharding beyond one node.** If players reached 500M, one ZSET is ~65 GB and write-hot. Shard by player hash into S sorted sets: updates stay O(log N/S), but global top-100 requires merging S top-100s (fine, cached), and exact global rank requires summing `ZCOUNT score > mine` across all shards — S queries per rank lookup, parallelisable, ~ms each.

**Read scaling and freshness.** Top-100 changes constantly but nobody can tell if it is 1 second stale: cache with 1 s TTL plus request coalescing, cutting origin reads to ~1/s per scope. "My rank" is personal, uncacheable at CDN, but a 1–2 s Redis-side cache per player absorbs refresh spam.

**Season rollover.** Freeze writes at season end (events carry `season_id`; late events for a closed season are rejected or credited to the new season per product rule — decide explicitly), snapshot boards, award prizes from the snapshot (never from live mutable state), then start empty boards. Keep last season's board read-only for a week so players can view final rank.

**Cheating and corrections.** Score events are signed by game servers; the writer validates delta bounds (a single event cannot add more than the game's maximum). Admin adjustments are compensating events in the log, not silent Redis edits, so replay stays truthful. Banned players are removed from boards (`ZREM`) and their events flagged; ranks below shift up automatically.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Redis sorted sets | Exact rank, real-time, ≤ ~100M members/board | Memory cost; persistence is replay-based |
| Postgres + index | Small boards, top-k only | Arbitrary rank queries at scale |
| Approximate (histogram/quantiles) | Billions of players, "top x%" suffices | No exact rank or neighbours |

## Scaling and failure handling

10x writes (100k/s sustained): shard boards by player hash; writers scale with Kafka partitions. Redis primary failure: promote replica (seconds of possibly lost increments, recovered by replaying Kafka from last offset — dedupe makes replay safe). Kafka lag during a final: scores appear late but never wrong; surface lag metric and shed friend-board computation first.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Event stream | MSK/Kinesis | Pub/Sub | Event Hubs |
| Sorted sets | ElastiCache Redis | Memorystore Redis | Azure Managed Redis |
| Event log | Aurora PostgreSQL | Cloud SQL/AlloyDB | Azure SQL |
| API + cache | ECS + CloudFront | Cloud Run + Cloud CDN | Container Apps + Front Door |
| Archive | S3 | Cloud Storage | Blob Storage |

## Traps

- SQL `COUNT WHERE score > mine` per rank lookup.
- No tie-break rule, so equal scores order by player id and users notice.
- Incrementing Redis without a durable, deduped event log — a crash loses scores permanently.
- Materialising per-user friend boards.
- Awarding prizes from live state while late events still arrive.

## Follow-ups, with answers

**Rank among friends only?** Fetch friend ids (≤ ~500), pipeline `ZSCORE` for each, sort in the API — sub-ms in Redis, no extra storage.

**Percentile ("top 2%")?** `ZREVRANK / ZCARD`; cheap and often what the UI actually needs for mid-ranked players.

**Multiple score types (weekly, all-time, per-mode)?** One sorted set per board; writes fan out to each (3–5 ZINCRBYs per event, still fine at 10k/s). Beyond ~20 boards, derive secondary boards from the event log in batch.

**Memory cost concern at 50M members?** ~6.5 GB per board in Redis; prune inactive players (no event in 30 days) to a cold store and re-add on return — their rank is recomputed from stored score.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: memory grows with players, pain grows with finals

A $50$-million-player board occupies about $6.5$ GB in a Redis sorted set at roughly $130$ bytes per member. Triple the player base to $150$ million and one global board needs about $19.5$ GB; at $500$ million players it needs roughly $65$ GB, before replicas, regional boards, fragmentation, or fork overhead during persistence. Score writes tell a different story. Normal peak is $10{,}000$/s and a tournament final may reach $100{,}000$/s. If events per player stay constant, $3\times$ growth means $30{,}000$/s normally and $300{,}000$/s in a final; $10\times$ means $100{,}000$/s normally and about $1$ million/s during the spike. Rank reads rise from $5{,}000$/s peak to $15{,}000$/s and $50{,}000$/s, although cached top-100 responses should not reach Redis at that rate.

Each event may update several boards — global, regional, weekly, and mode-specific. With four boards, write operations are

$$
W = E \times B, \qquad W_{10\times,\text{final}} = 1{,}000{,}000 \times 4 = 4{,}000{,}000\ \text{ZINCRBY/s}
$$

That is the number that forces sharding, not the headline player count alone. Exact rank across $S$ shards requires summing counts above the player's score on every shard, so read cost grows with shard count even though each partial query is logarithmic. At $3\times$, a larger primary plus replicas may survive if finals are brief and friend boards are shed. At $10\times$, the first break is single-threaded sorted-set write throughput and memory bandwidth on the global board, followed by Postgres event-log insert rate if dedupe checks are not partitioned. Approximate percentile boards would relieve pressure, but they change the product promise and must not be smuggled in as an optimisation.

### Drill: the primary dies ninety seconds before prizes

During a simulated final, kill the Redis primary while score events arrive at $100{,}000$/s and Kafka lag is rising. Detection thresholds are explicit: writer lag above ten seconds, `ZINCRBY` p99 above $20$ ms, replica offset gap above $100{,}000$ events, or rank-read errors above $0.5\%$. The live-ops lead freezes prize awarding immediately, while the SRE lead promotes the healthiest replica and stops friend-board computation to preserve capacity for score writes and personal rank. Writers replay Kafka from the last durably acknowledged offset; event-id dedupe in Postgres makes replay safe, and any score whose event is absent from the log is not invented to fill the gap. Clients see a brief updating state rather than a false final table. Rollback here means returning to the old primary only if it rejoins as a replica and its data is discarded in favour of the replayed log. The season snapshot is taken after lag reaches zero and a checksum over sampled player scores matches the event log.

### Migrating to sharded boards between seasons

The game PM owns player communication, the backend lead owns dual-write correctness, the SRE lead owns cutover, anti-cheat owns score validation, and live ops owns the season calendar. Migration starts in shadow: every event writes to the existing board and to player-hash shards, while a comparator samples ranks and top-100 lists without serving shard results. Next, $1\%$ of rank reads use shards, then $10\%$ and $50\%$, with automatic fallback if mismatch exceeds $0.01\%$ or p99 rank latency passes $50$ ms. Writes switch only during a season boundary or a scheduled maintenance window, because changing rank semantics mid-prize-period invites disputes. Success requires exact agreement on sampled ranks, replay rebuilding a shard from the event log, and final-spike load tests at twice forecast. Abort returns reads to the unsharded board; dual writes continue until engineers understand the discrepancy, so no score history is lost.

Memory is the visible bill, but replica count and snapshot retention decide whether the board is affordable across many regions and modes. I would report cost per active player per season for each board, and retire secondary boards whose prize or engagement value cannot justify another replicated sorted set.

### Sources

- [Redis sorted sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
- [Redis ZINCRBY](https://redis.io/docs/latest/commands/zincrby/)

## Rubric and closing

Rubric: requirements incl. tie-breaks/seasons (15), capacity and memory maths (20), sorted-set operations mapping (25), sharding and exact-rank cost (15), durability/replay and anti-cheat (15), caching/freshness (10).

Closing: "The hard operation is not top-100, it is exact rank for any of 50M players, so the core is a Redis sorted set per board — ZINCRBY for updates, ZREVRANK for rank, both O(log N) — fed by a deduped, durable event log in Postgres via Kafka so Redis can always be rebuilt by replay. Tie-breaks are encoded into the score, top-100 is cached for one second, friend boards are computed on read, and seasons snapshot before prizes are awarded.
