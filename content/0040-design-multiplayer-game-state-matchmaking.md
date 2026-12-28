---
title: Design Multiplayer Game State & Matchmaking
group: Core System Design
order: 40
---
# Design Multiplayer Game State & Matchmaking

> Hypothetical teaching numbers for case 40; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design matchmaking and authoritative game state for a 5v5 competitive game: queue, form fair matches quickly, run matches at fixed tick rate, handle disconnects/reconnects, ranked ratings, anti-cheat signals. Objective: p95 queue time under 60 s for median skill, server tick 64 Hz with simulation budget inside 15.6 ms, reconnect within 30 s without losing match state. Constraints: skill distribution is bell-shaped so top/bottom players wait longest; regions matter (ping over 80 ms ruins play); cheaters and smurfs poison both matches and ratings.

## Clarifying questions, with assumed answers

- Scale? Assume 10M DAU, peak 1.5M concurrent in match, 150k concurrent matches.
- Match format? 5v5, average match 35 minutes, ranked and casual queues.
- Platforms? PC/console cross-play with input-based pools optional.
- Rating system? Skill estimate with uncertainty (TrueSkill/Glicko class), visible rank derived.

## Capacity maths

```text
Matches: 1.5M players / 10 = 150k concurrent matches; each on a game server
  process; 4 matches per 8-core host -> ~37.5k hosts peak (regional fleets)
Tick: 64 Hz, state snapshot delta ~2 KB/player/tick worst case
  egress per match: 10 players x 2 KB x 64 = 1.28 MB/s; fleet: 150k x 1.28
  = 192 GB/s = 1.5 Tbps egress (delta compression + relevance culling cuts ~5x)
Matchmaking: arrivals peak ~25k players/s into queues; pool scans must be
  indexed by (region, mode, skill band), not linear over waiting players
Queue maths: median band has 100x the population of top 0.1% band ->
  wait-time vs match-quality tradeoff must widen bands over time
```

Egress and host count say match servers are a regional fleet problem; matchmaking quality is a queueing problem. Separate the two systems.

## API and schema

```text
POST /v1/queue {player_id, mode, region_pref, party_id} -> {ticket_id, eta_s}
WS   /v1/queue/{ticket_id}  -> match_found {match_id, server_addr, join_token}
UDP game protocol: input commands (seq, buttons, view angles) client->server;
  snapshots (tick, entity deltas, acked input seq) server->client
POST /v1/matches/{id}/result {winner, player_stats[]}  (server-signed)
```

```sql
players(player_id, rating_mu, rating_sigma, region, trust_score, account_age)
queue_tickets(ticket_id, player_id, mode, skill_band, enqueued_at, party_id)
matches(match_id, mode, region, server_id, started_at, state, result)
match_players(match_id, player_id, team, stats JSONB, disconnects)
```

Ratings update only from server-signed results; clients never report their own outcomes.

## Diagram

```text
Players -> matchmaking queues (region, mode, skill-indexed)
Matcher (1s tick): anchors + widening skill bands + ping check
  -> allocator reserves game server (regional fleet) -> join tokens
Clients send inputs only; server simulates authoritatively (64Hz)
  -> delta snapshots (relevance-culled) -> clients
Telemetry/replays -> object storage; ratings updated post-match
```

## Architecture

Matchmaking service maintains per-(region, mode) queues indexed by skill. A matcher runs every second: it takes longest-waiting players as anchors, searches expanding skill bands (band width grows with wait time, for example ±100 rating at 0 s to ±400 at 90 s), balances teams by rating sum and role preferences, and checks ping constraints to candidate server regions. Parties are matched as units with party-size parity preferred (a 5-stack should not face five solos). New players have high rating sigma, so they are matched with other high-sigma players and their rating moves fast; smurf detection uses performance-versus-rating divergence to accelerate placement.

When a match forms, an allocator picks a game server from the regional fleet (Kubernetes/Agones-class orchestration), reserves it, and issues join tokens. Game server is authoritative: clients send inputs only, server simulates at 64 Hz, sends delta snapshots with relevance filtering (entities far or occluded update at lower rate). Client-side prediction plus server reconciliation hides latency for the local player; lag compensation rewinds hit registration by the shooter's ping, capped (for example 200 ms) to bound unfairness. Disconnect: server keeps player state, AI/backfill rules by mode, reconnect token valid for the match; repeated abandonment feeds trust score and queue penalties.

Anti-cheat: server-side sanity checks (impossible movement/aim statistics), input-pattern analysis, replay capture for review, hardware/account bans with appeal path. Ranked integrity: rating updates use match outcome and expected win probability; dodging and win-trading detection on party graphs.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Authoritative dedicated servers (recommended) | Competitive integrity, ranked play | Cost: 37.5k hosts at peak |
| Peer-to-peer / listen server | Casual co-op, tiny teams, cost-sensitive | Cheating, host advantage, NAT failures |
| Lockstep deterministic simulation | RTS with many units, low bandwidth | One slow client stalls all; desync debugging |

## Scaling and failure handling

Regional fleets autoscale on queue depth and match starts, with warm pools before peak hours; server crash migrates match state from periodic snapshots (every 5 s) to a standby or voids ranked result with no rating change. Matchmaker is sharded by region/mode; a shard failure pauses new matches in that pool, existing matches unaffected. Launch-day surge: queue admission with position/ETA rather than matchmaker collapse; casual modes degrade tick rate before ranked does.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Game servers | EC2 + GameLift / EKS Agones | GKE Agones, Compute Engine | AKS + PlayFab |
| Matchmaking | ECS + ElastiCache | GKE + Memorystore | AKS + Redis |
| Player/rating store | DynamoDB / Aurora | Spanner / Firestore | Cosmos DB |
| Telemetry/replays | S3 + Kinesis | GCS + Pub/Sub | Blob + Event Hubs |

Choose regions by player ping maps, not by cloud preference; server placement is a gameplay decision.

## Traps

- Matching on visible rank instead of skill estimate with uncertainty; new and returning players poison lobbies.
- Fixed skill bands: top players wait forever or get unwinnable matches; bands must widen with wait.
- Trusting client-reported positions/hits; authoritative simulation is the anti-cheat foundation.
- Party-size blindness: coordinated stacks versus solos is a fairness bug players feel instantly.
- Rating updates from abandoned/voided matches without rules; farming and dodging follow.

## Follow-ups, with answers

**Top-ranked players wait 8 minutes.** Widen bands faster at extremes, allow cross-region with ping cap disclosed, schedule high-rank windows, and accept slightly wider skill spread with team balancing to keep expected win probability near 50%.

**A region's fleet is at capacity during a tournament.** Shed casual queues, spin burst capacity in adjacent region with ping warning, protect ranked; allocator priorities are policy, decided before the incident.

**Cheating reports spike after a patch.** Check server-side detection stats and replay samples, verify a validation hole did not open (new ability bypassing movement checks), ban wave with hardware signals, communicate actions taken.

**Reconnect abuse: players disconnect to dodge losses.** Abandonment counts as loss after grace period, escalating queue penalties, rating protection only for verified server-side failures.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: hosts, egress and the thin tails

Tripling concurrency to $4.5$M players in match means $450{,}000$ concurrent $5$v$5$ matches and, at four matches per eight-core host, about $112{,}500$ hosts at peak. Raw snapshot egress scales from $1.5$ Tbps to $4.6$ Tbps, or roughly $0.9$ Tbps after the assumed $5\times$ delta-compression and relevance-culling gain; queue arrivals approach $75{,}000$ players/s. Regional fleets, not the matcher algorithm, become the procurement problem, because warm capacity must exist where ping is acceptable rather than wherever hosts are cheap. At $10\times$ — $15$M concurrent, $1.5$M matches, $375{,}000$ hosts, $15$ Tbps raw and about $3$ Tbps culled — tick CPU is the binding constraint: every match must simulate inside $15.6$ ms at $64$ Hz, so packing more matches per host trades directly against hit-registration quality. Matchmaking also changes character. Median bands fill instantly, but the top $0.1\%$ band grows in absolute numbers while remaining thin per region, mode and input pool; splitting queues by platform or input method can make a bigger game feel emptier at the extremes. Cost per concurrent player-hour, not DAU, is the number finance should watch.

$$Hosts_{peak} \approx \frac{Players_{concurrent}}{10 \times MatchesPerHost} = \frac{1{,}500{,}000}{40} \approx 37{,}500$$

Any sensitivity that changes tick rate, players per match or matches per host moves this denominator, and with it the entire regional fleet bill.

### Failure drill: an AZ loss during ranked peak

Simulate losing one availability zone holding $20\%$ of a region's ranked matches at evening peak. Detection is immediate and specific: game-server health failures above $2\%$ of the regional fleet in two minutes, allocator success rate below $98\%$, and queue p95 for median skill crossing $60$ s. Existing matches on surviving hosts continue untouched; matches on lost hosts restore from five-second snapshots onto standby capacity where state is intact, otherwise they void with no rating change and no abandonment penalty. New ranked allocation pre-empts casual warm pools, casual tick rate may drop before ranked does, and cross-region overflow is offered only with the ping consequence shown to the player. Rollback here means draining the impaired zone from allocation until host health, snapshot restore time and tick overruns return to baseline for thirty minutes. The drill passes if no player is charged a loss for a server failure, reconnect succeeds within $30$ s for restored matches, and matchmaker shards for other regions show no queue contagion. Rating integrity is audited afterwards from server-signed results alone.

### Rollout and ownership

Roll netcode, matchmaking and rating changes separately, because each has a different blast radius. A new matcher policy shadows live queues first, scoring the matches it would have formed against actual wait time, skill spread and predicted win probability; then it serves one casual mode in one region, then ranked off-peak, then ranked peak. Gameplay engineering owns simulation and tick budget, matchmaking owns queue quality, live operations owns fleet capacity and incident policy, and anti-cheat owns detection thresholds and ban waves. Promotion gates: median-skill queue p95 under $60$ s, expected win probability concentrated near $50\%$, tick overruns below $0.1\%$ of ticks, disconnect and reconnect success at baseline, and no rise in one-sided match rate. Abort if top-band waits double, party-versus-solo fairness complaints spike with telemetry to match, or server CPU headroom falls under $20\%$ at peak. Seasonal resets and placement changes are announced as rating events, never smuggled in as matcher tweaks.

Seasonal content releases distort every average in this plan, because a new mode splits queues while a ranked reset floods placement matches with high-uncertainty players. Capacity and matcher tuning therefore need event calendars: warm pools sized for launch weekends, placement pools monitored separately, and rating-change communications prepared before queues lengthen. Treating launch day as ordinary peak traffic guarantees that the players most eager to return meet the worst matchmaking of the season.

### Sources

- [Agones game server fleet documentation](https://agones.dev/site/docs/getting-started/create-fleet/)
- [Microsoft Research, TrueSkill 2 rating system](https://www.microsoft.com/en-us/research/wp-content/uploads/2018/03/trueskill2.pdf)

## Rubric

Matchmaking quality/wait tradeoff 25; authoritative simulation and netcode 25; fleet capacity maths 20; rating and integrity 15; failure/reconnect handling 15.

## 60-90 second closing

"Separate the queueing problem from the fleet problem. Matchmaking anchors on longest-waiting players, widens skill bands with wait time, balances teams and party sizes, and respects ping caps; allocation then places the match on an authoritative 64 Hz server that takes inputs only, predicts on the client, and reconciles against server truth. At a hypothetical 150k concurrent matches, delta snapshots and relevance culling keep egress survivable. Ratings move only on server-signed results, with uncertainty-aware placement so new and smurf accounts converge fast."
