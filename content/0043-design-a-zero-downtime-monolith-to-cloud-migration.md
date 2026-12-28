---
title: Design a Zero-Downtime Monolith-to-Cloud Migration
group: Core System Design
order: 43
---
# Design a Zero-Downtime Monolith-to-Cloud Migration

> Hypothetical teaching numbers for case 43; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Migrate a revenue-critical monolith (orders, billing, customer accounts) from on-prem VMs to cloud with zero planned downtime and a rollback at every step. Objective: cutover invisible to customers, data loss zero (RPO 0 for orders/payments), performance equal or better, cost per transaction known before committing. Constraints: monolith shares one database across modules; batch jobs and cron are undocumented; some integrations use fixed IPs and file drops; team has never run the target cloud in production.

## Clarifying questions, with assumed answers

- Scale and data? Assume 3,000 req/s peak, database 4 TB growing 50 GB/month, 99.9% current availability.
- Downtime tolerance truly zero? Assume no maintenance window; brief read-only is also unacceptable for orders.
- What must move first? Assume stateless app tier first, database last and hardest.
- Compliance? PCI-adjacent billing data; cloud landing zone must pass audit before data moves.

## Capacity maths

```text
DB replication: write rate peak 8,000 rows/s, WAL/binlog ~60 MB/s peak,
  15 MB/s avg -> dedicated link 1 Gbps gives headroom; lag target <2 s
Initial copy: 4 TB over 1 Gbps effective 700 Mbps = ~13 hours;
  snapshot + incremental catch-up, not a weekend freeze
App tier: 3,000 req/s, p95 250 ms on-prem; cloud target p95 <=250 ms
  with cross-site DB latency during transition: +8 ms RTT if app moves first
Dual-run cost: 3 months overlapping infra ~1.8x steady-state monthly bill;
  budget it explicitly or finance kills the programme mid-flight
Cutover rehearsal: 2 full rehearsals on restored copies before production
```

The replication lag number decides cutover safety: at 60 MB/s peak write rate, a 30-second lag is 1.8 GB of unapplied transactions; cutover only proceeds under a lag threshold with write fencing ready.

## API and schema

```text
Migration control:
  GET  /migration/status -> replication lag, row-count checksums, job inventory state
  POST /migration/cutover {phase}   POST /migration/rollback {phase}
Data verification:
  per-table: count, checksum(sampled/full), max(updated_at) compared source vs target
Compatibility:
  API contracts frozen during migration; schema changes expand-only
  (add columns/tables, no renames/drops until post-cutover)
```

```sql
migration_ledger(phase, started_at, completed_at, operator, verification_result)
table_checksums(table_name, row_count, checksum, checked_at, side)
job_inventory(job_name, schedule, owner, target_state, last_run_source, last_run_target)
```

Expand-only schema discipline is what makes rollback possible: old code must run against new schema at every phase.

## Diagram

```text
Phase 0 landing zone + inventory (crons, integrations, certs)
On-prem DB --CDC/log shipping--> cloud replica (checksum-verified)
Phase 2: cloud app tier -> synthetic/internal -> % real traffic
         (DB still on-prem primary; +8ms RTT budget checked)
Phase 3: batch jobs dual-run, outputs compared, source disabled
Phase 4: DB cutover (lag threshold + write fencing) -> cloud primary
```

## Architecture

Strangler approach in phases. Phase 0: landing zone — accounts, network, IAM, logging, backup, audit — plus inventory: every cron, file drop, fixed-IP integration, and certificate, found by traffic capture and log mining, not by asking around. Phase 1: replicate database continuously to cloud (CDC/log shipping) with verification checksums; run read-only reporting against the replica to prove data fidelity and performance. Phase 2: deploy stateless app tier in cloud behind the same load-balancer/DNS controls, initially serving internal and synthetic traffic, then a small percentage of real traffic with session affinity; database still primary on-prem, latency budget checked against the +8 ms RTT.

Phase 3: extract or relocate batch jobs one by one with dual-run comparison (run both, compare outputs, then disable source). Phase 4: database cutover in a low-traffic window without downtime: fence writes briefly at the app layer by queueing (seconds, with client retry), confirm replication lag zero, promote cloud replica, flip app config, unfence. Reverse replication is established immediately so rollback to on-prem remains possible for a defined window (for example 2 weeks) — with the explicit rule that rollback after new writes requires replaying them back, which reverse replication provides.

Throughout: feature freeze on schema-breaking changes, contract tests on integrations, load tests at 1.5x peak in cloud before traffic shifts, cost dashboard comparing per-transaction cost on-prem versus cloud from phase 2. Decommission on-prem only after rollback window expires and backups in cloud are restore-tested.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Strangler + CDC replication (recommended) | Zero downtime, rollback each phase | Long dual-run cost, transition latency |
| Lift-and-shift VMs, then modernise | Fast exit from data centre deadline | Monolith problems move with you; cloud bill surprises |
| Big-bang cutover weekend | Small system, downtime acceptable | Here: violates the core constraint, no rollback |

## Scaling and failure handling

Replication breaks (schema drift, long transaction) alarm on lag with runbook; traffic shift percentages are feature-flagged with automatic revert on error-rate or latency regression. Cloud AZ failure during transition: app tier multi-AZ, database replica promotion rehearsed. The dangerous failure is silent data divergence, so checksum verification runs continuously, not once. Rollback decision points and owners are named per phase before starting.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| App tier | ECS/EKS, ALB | GKE, Cloud Load Balancing | AKS, App Gateway |
| DB replication | DMS / native log shipping to RDS/Aurora | Database Migration Service to Cloud SQL | Azure DMS to Azure SQL/Postgres |
| Network | Direct Connect | Cloud Interconnect | ExpressRoute |
| Landing zone | Control Tower, SCPs | Org policies, VPC-SC | Landing Zone, Azure Policy |

Pick one cloud and go deep; multi-cloud during migration multiplies the unknowns.

## Traps

- Inventory by interview: the undocumented cron that settles billing surfaces at cutover.
- Schema renames/drops mid-migration, destroying rollback.
- Cutting over with replication lag "probably fine"; lag threshold is a hard gate.
- No reverse replication, so rollback after cutover means data loss.
- Dual-run cost unbudgeted; programme paused halfway with the worst of both worlds.

## Follow-ups, with answers

**Replication lag spikes to 10 minutes before cutover.** Abort cutover, find the long transaction or bulk job causing it, reschedule; the plan's credibility depends on aborting when gates fail.

**Cloud p95 is 400 ms versus 250 ms on-prem.** Profile: usually cross-site DB calls (N+1 queries now paying RTT) or undersized instances. Fix query patterns or co-locate before shifting more traffic; do not accept regression hoping it improves.

**A fixed-IP partner integration cannot move.** Keep a proxy/relay on-prem temporarily with its own decommission date, or negotiate DNS-based endpoint; log it in the inventory as accepted debt.

**Finance asks when savings start.** Honest answer: after dual-run ends and right-sizing; migration buys agility and exit from hardware refresh first, savings second, with per-transaction cost tracked from phase 2.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: the replication link breaks before the app tier

Triple peak load and data together and the migration changes kind. Traffic reaches $9{,}000$ req/s, the database is $12$ TB, initial copy at an effective $700$ Mbps takes roughly $39$ hours, and peak WAL generation rises from $60$ MB/s to $180$ MB/s — about $1.44$ Gbps, beyond the assumed $1$ Gbps dedicated link before protocol overhead. Lag then grows during exactly the peaks when cutover safety matters, so link capacity, parallel apply and write-rate smoothing become prerequisites rather than tuning. At $10\times$ — $30{,}000$ req/s, $40$ TB growing $500$ GB/month, a $130$-hour initial copy and $600$ MB/s peak WAL near $4.8$ Gbps — a single-threaded CDC apply path and a seconds-long write fence both fail: queued writes during fencing become a visible order backlog, and checksum verification over $40$ TB needs sampling plus incremental checksums designed in advance. Dual-run cost also stops being a rounding error, because $1.8\times$ steady-state spend for three months on a fleet this size is a finance decision with its own approval. The sensitivity that matters most is therefore write rate at peak, not request rate; read-heavy growth is comparatively forgiving.

$$Lag_{bytes} \approx WriteRate_{MB/s} \times Lag_{s} = 60 \times 30 = 1{,}800\ \mathrm{MB}$$

A thirty-second lag at base scale already means $1.8$ GB of unapplied transactions; at $3\times$ write rate the same clock lag hides $5.4$ GB, which is why gates are set in seconds and bytes together.

### Failure drill: replication lag spikes ten minutes before cutover

Rehearse the abort, not just the cutover. During the second full rehearsal, introduce a long-running transaction and a bulk update so lag climbs past the two-second target toward ten minutes. Detection is unambiguous: lag alarm at $10$ s, checksum divergence report, and a cutover checklist that turns red without operator interpretation. The migration lead aborts, traffic percentages stay where they are, writes remain fenced nowhere because fencing never started, and the team identifies whether the cause is a batch job that escaped inventory, schema drift, or apply parallelism. Rollback at this stage is trivial by design, which is precisely why the gate exists before promotion. A second drill covers post-cutover rollback inside the two-week reverse-replication window: promote back only after reverse lag reaches zero, replay verified, and order/payment row counts reconcile exactly. Success means aborting feels routine and blameless; a programme whose schedule punishes aborts will eventually cut over on hope. Any rehearsal that cannot restore cloud backups to a clean account also blocks production cutover, regardless of replication health.

### Rollout and ownership

Phases advance on evidence, not dates: landing-zone audit passed, inventory reconciled against traffic capture, replica checksums clean for seven days, cloud app tier holding p95 at or below $250$ ms at $1.5\times$ peak load test, batch dual-run outputs matching, then percentage traffic shifts with automatic revert. The migration lead owns phase gates and abort calls, database engineering owns replication and cutover mechanics, application owners own expand-only schema discipline, and finance owns the dual-run budget with per-transaction cost reported from phase two. Success metrics are zero data loss for orders and payments, error rate no worse than on-prem at each traffic step, replication lag under two seconds at peak, and rollback demonstrated in rehearsal. Abort triggers include checksum mismatch on any financial table, an uninventoried job writing to production, p95 regression beyond $400$ ms unexplained, or reverse replication not established within an hour of cutover. On-prem decommission waits until the rollback window expires, restore tests pass, and fixed-IP partner relays have named removal dates.

Organisational sensitivity matters as much as link bandwidth. A feature freeze that product teams experience as indefinite will be routed around, so expand-only schema rules come with a published end date, an exception path for regulatory changes, and weekly evidence that phases are advancing. Migration credibility is a finite resource; spending it on avoidable delays leaves none for the abort decision that protects orders and payments.

### Sources

- [PostgreSQL logical replication documentation](https://www.postgresql.org/docs/current/logical-replication.html)
- [Debezium change data capture documentation](https://debezium.io/documentation/)

## Rubric

Phasing and rollback design 25; replication/cutover maths and gates 25; inventory and verification 20; performance/cost validation 15; failure handling 15.

## 60-90 second closing

"Strangle, do not big-bang: landing zone and ruthless inventory first, continuous database replication with checksum verification, app tier shifted by percentage behind flags, batch jobs dual-run one by one, then a seconds-long write fence to promote the cloud database with reverse replication keeping rollback alive for two weeks. Expand-only schema changes throughout, hard lag gates at cutover, and two full rehearsals. At a hypothetical 4 TB database and 60 MB/s peak write rate, the link, lag budget, and dual-run cost are planned numbers, not surprises."
