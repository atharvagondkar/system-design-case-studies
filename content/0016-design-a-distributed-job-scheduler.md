---
title: Design a Distributed Job Scheduler
group: Core System Design
order: 16
---
# Design a Distributed Job Scheduler

> Hypothetical teaching numbers throughout.

## Requirements

Schedule one-time and recurring (cron) jobs: run at time T, or every interval, with payload, priority, timeout, retry policy; execute on a worker fleet; guarantee at-least-once execution with idempotency support, no job lost if a node dies, no duplicate concurrent execution of the same job instance (unless explicitly allowed), visibility: status, history, next run, dead-letter after max retries. Multi-tenant: quotas and fairness so one tenant's 10M jobs cannot starve others.

Targets: scheduling precision ±1 s for near-term jobs (not hard real-time), dispatch latency p95 < 5 s from due time under normal load, durability of job definitions absolute.

## Capacity estimation, step by step

Assume 100M jobs scheduled/day (executions), 1B job definitions stored (mostly recurring templates + future one-time). Average execution rate 100M/86,400 ≈ 1,160/s; peak (midnight cron thundering herd — everyone schedules `0 0 * * *`) 50,000/s due in the same minute. That spike is the design centre: due-job discovery and dispatch must handle 50k/s bursts, and jitter guidance/defaults spread load.

Storage: definitions 1B × 500 B = 500 GB plus indexes by next_run_time. Execution history: 100M/day × 500 B = 50 GB/day; retain 30 days hot (1.5 TB), archive aggregates. Workers: if average job runs 10 s CPU-light, concurrency needed at peak = 50,000 dispatches/s × 10 s = 500,000 concurrent executions — worker fleet autoscaling and per-tenant concurrency caps matter more than scheduler nodes.

Timer precision: scanning DB every second for due jobs (`WHERE next_run <= now`) over 1B rows needs a partitioned index by time bucket; better: timing wheel / bucketed queues by due minute, promoted to dispatch queue as time arrives.

## API and data model

```http
POST /v1/jobs {name, schedule: "cron:0 9 * * 1" | "at:2027-01-01T09:00:00Z" | "every:15m",
  timezone, payload, handler, priority, timeout_s, max_retries, idempotency_key}
GET /v1/jobs/{id} -> definition, next_run, last_runs
POST /v1/jobs/{id}/pause|resume|trigger-now
GET /v1/runs/{run_id} -> status, attempts, logs_ref
```

```sql
jobs(id, tenant_id, handler, schedule_expr, timezone, payload JSONB,
     next_run_at, status, priority, timeout_s, max_retries, version)
runs(id, job_id, scheduled_for, started_at, finished_at, status,
     attempt, worker_id, lease_expires_at, error)
-- claim: UPDATE runs SET status='running', lease=... WHERE id=? AND status='pending'
```

Recurring job = template; each occurrence materialises a run row (generated ahead for next N occurrences or on completion of previous). `scheduled_for` + job_id unique prevents duplicate occurrence creation.

## Diagram

```text
API -> job store (shard by tenant/job)
Scheduler tier: time-bucketed index -> promote due runs
  -> dispatch queues (priority/tenant, weighted fairness)
Workers pull -> claim run (lease+heartbeat) -> execute -> report
Reaper: expired leases -> retry / dead-letter;  quotas, kill switch
```

## Architecture

```text
API -> job store (sharded by tenant/job_id)
Scheduler tier: time-bucketed index -> promote due runs -> dispatch queues by priority/tenant
Workers: pull from queue, claim run (lease + heartbeat), execute handler, report result
Reaper: expired leases -> retry or dead-letter; missed-run policy on recovery
Control: quotas, fairness (weighted dispatch), pause/kill switches per tenant/handler
```

Scheduler tier is partitioned by time bucket + hash so multiple scheduler nodes own disjoint slices; leadership/lease per partition prevents double dispatch, and run claiming is atomic in DB/queue so even double dispatch cannot double-execute concurrently.

## Deep dives

**Due-job discovery.** Naive polling with index on next_run_at works until scale/precision demands grow. Bucketed approach: runs partitioned into minute buckets; scheduler loads bucket T-1min into in-memory timing wheel (second granularity), dispatches as seconds tick. Far-future jobs stay in DB only. Cron next-run computation handles timezones/DST explicitly (a 2:30 a.m. job on spring-forward day: skip, shift, or run at 3:30 — policy per job, default shift forward; store timezone, never convert cron to UTC once and forget).

**Exactly-once illusion.** Workers crash mid-job; leases expire; job retries — side effects may repeat. Contract: at-least-once execution, handlers must be idempotent, platform provides idempotency key = run_id and dedupe store helpers. For jobs that must not overlap with themselves (previous run still going): policy skip / queue / allow-parallel per job. Long jobs heartbeat to extend lease; lease expiry without heartbeat = presumed dead.

**Retries and dead-letter.** Exponential backoff with jitter, max attempts, then DLQ with alerting to tenant; retry budget per tenant/handler to stop a poison job consuming fleet. Distinguish failure classes: handler error (retry per policy), worker loss (retry, does not count against max attempts the same way), timeout (kill, mark, retry cautiously — a job that always times out at 10 min burns fleet).

**Fairness and quotas.** Dispatch queues per priority class with weighted fair sharing across tenants; per-tenant concurrency caps enforced at claim time; handler-level circuit breakers when a downstream dependency is down (pause dispatch for that handler instead of failing 1M runs). Midnight herd mitigation: default jitter window for recurring jobs (e.g. ±60 s unless precision requested), tenant guidance, and capacity pre-scaling before known peaks.

**Missed runs and downtime.** Scheduler down 30 min: on recovery, recurring jobs follow missed-run policy — run once immediately (catch-up single), run all missed, or skip to next — default run-once; one-time past-due jobs run immediately unless expired by TTL. Clock skew: scheduler nodes sync via NTP, dispatch decisions use DB/queue time where possible; small skew absorbed by precision target.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| DB polling + workers (chosen core) | Durability, simplicity, moderate scale | Polling cost at extreme precision/scale |
| Delay queue (SQS delay/visibility) | Managed, simple one-time delays | Cron, visibility, fairness controls limited |
| Temporal/Step Functions workflow | Complex multi-step jobs | Cost, learning curve for simple cron |
| In-process cron per service | Tiny scale | No durability/fairness; duplicate across replicas |

## Scaling and failure handling

Partition scheduler by time bucket/hash; dispatch queues shard by tenant. Worker fleet autoscales on queue depth + oldest-run age. DB shard failure: jobs on that shard pause, others continue; runs claimed with leases recover via reaper. Poison payload crashing workers: quarantine after N worker deaths attributed to same run. Full-region loss: job definitions replicated; execution resumes in other region with missed-run policy; duplicate execution risk bounded by run claiming in replicated store.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Scheduler/workers | EKS/ECS, EventBridge Scheduler | GKE/Cloud Run, Cloud Scheduler | AKS/Container Apps, Logic Apps |
| Job store | Aurora/DynamoDB | AlloyDB/Spanner/Firestore | Azure SQL/Cosmos DB |
| Dispatch queues | SQS | Pub/Sub | Service Bus |
| Workflow option | Step Functions | Workflows | Durable Functions |
| Logs/metrics | CloudWatch | Cloud Logging/Monitoring | Azure Monitor |

## Traps

- Cron stored in UTC, breaking across DST.
- Polling `next_run <= now` unindexed over billions of rows.
- Assuming exactly-once; non-idempotent handlers double-charge.
- No lease/heartbeat: crashed worker's job never retries, or slow job double-runs.
- Midnight thundering herd with no jitter or admission control.

## Follow-ups, with answers

**Job dependencies (run B after A)?** DAG layer above scheduler (workflow engine) or completion events triggering dependent jobs with join conditions; do not bolt half a DAG onto cron.

**Priority inversion during backlog?** Strict priority with aging so low-priority jobs eventually run; per-tenant fairness within class.

**Exactly-at-time execution for auctions?** Precision ±1 s is not a guarantee; offer best-effort with pre-warming and advise idempotent, time-checked handlers (handler verifies current time/state).

**Tenant deletes job mid-run?** Definition deleted/paused stops future runs; in-flight run completes or is cancelled cooperatively via heartbeat flag.

**Audit/compliance history?** Immutable run records archived to object storage; who created/modified job from API audit log.

## Deep dive — sensitivity, failure drills and operating plan

### The midnight herd, multiplied

Baseline executions are $100$ million/day, averaging about $1{,}160$/s, with $50{,}000$/s due in the midnight minute and, at ten seconds per job, roughly $500{,}000$ concurrent executions at peak. Definitions occupy about $500$ GB and hot history about $1.5$ TB for thirty days. Triple executions and the average becomes $3{,}480$/s, the herd $150{,}000$/s, concurrency about $1.5$ million, and history generation $150$ GB/day. Scheduler nodes promoting due runs from time buckets can be partitioned; worker capacity and downstream dependencies cannot be wished into existence. A tenant whose jobs all call the same payment API will discover that fair dispatch into a saturated dependency is just organised failure, hence handler circuit breakers and per-tenant concurrency caps.

At $10\times$, executions reach $1$ billion/day and the synchronised burst $500{,}000$/s:

$$
500{,}000\ \mathrm{dispatches/s}\times10\ \mathrm{s}
=5{,}000{,}000\ \mathrm{concurrent\ executions}
$$

History alone would be $500$ GB/day, or $15$ TB for thirty hot days before indexes and replication. What breaks first is claim throughput and queue fairness: every run needs an atomic claim, lease and completion record, so the run store sees several writes per execution even when handlers are trivial. Jitter is the cheapest capacity ever invented — spreading `0 0 * * *` jobs over even $\pm5$ minutes cuts the burst by roughly an order of magnitude — but precision-sensitive tenants will resist unless the product distinguishes due time from start-time guarantee. Autoscaling workers after the herd arrives is too late; known peaks need pre-scaling based on the schedule itself, which is one advantage a scheduler has over ordinary request traffic.

### Drill: a scheduler partition leader flaps during daylight-saving change

On spring-forward night, make one partition leader repeatedly lose and regain its lease while $2{:}30$ a.m. jobs are being resolved. Detection: duplicate dispatch attempts per run rising, claim conflicts above baseline, dispatch latency p95 beyond five seconds, and jobs scheduled inside the skipped hour lacking an explicit policy outcome. The scheduler on-call fences the flapping partition to a single leader, pauses promotion for that slice for under a minute, and lets atomic run claiming prevent concurrent duplicate execution. Affected recurring jobs follow their stored policy — shift forward by default — rather than being converted through UTC guesses. Tenants see delayed, not duplicated, runs; idempotency keys equal to run ids protect handlers whose first attempt actually started. Recovery requires claim-conflict rate normal for fifteen minutes and an audit listing every skipped-hour job with its chosen outcome.

### Migrating from database polling to a timing wheel

Platform engineering owns the scheduler tier; tenant-facing API owners own schedule semantics; SRE owns peak pre-scaling; support owns missed-run communication. Shadow mode first: the timing wheel predicts due runs while polling still dispatches, and differences are logged by tenant and schedule type. Then one time-bucket partition cuts over during a quiet hour, followed by a rehearsed midnight with jitter defaults enabled for new recurring jobs. Success metrics are dispatch p95 under five seconds, zero lost definitions, duplicate concurrent executions at zero, and oldest pending run age inside its priority-class bound. Abort if shadow divergence exceeds $0.01\%$ of runs, if daylight-saving cases disagree with stored policy, or if worker claim latency rises enough to eat the precision budget. Polling remains deployable for one release cycle; deleting the old path is a separate decision after a month-end peak.

### Tenants need a cost view of retries

Retry policy is often set once and forgotten, yet a handler failing against a down dependency can multiply executions precisely when the fleet is busiest. Give tenants a per-handler view of attempts, dead-letter rate, worker-seconds consumed and the share caused by infrastructure loss rather than handler errors. Charge or quota against worker-seconds, not merely scheduled jobs, so a ten-minute timeout loop is visibly expensive. Automatic retry-budget exhaustion should page the tenant's owner with sample errors, not silently convert their schedule into a dead-letter archive.

### Sources

- [AWS documentation, EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
- [Temporal documentation](https://docs.temporal.io/)

## Rubric and closing

Rubric: requirements/execution contract (20), capacity incl. midnight herd (15), due discovery + DST (20), leasing/retries/idempotency (25), fairness/quotas (10), failure/missed runs (10).

Closing: "Job definitions are durable and sharded; due runs are promoted from time buckets into a timing wheel and dispatched through priority queues with per-tenant fairness. Workers claim runs atomically under lease with heartbeat, so crashes retry and duplicates cannot run concurrently — while handlers stay idempotent because at-least-once is the honest contract. Cron keeps its timezone so DST behaves, missed runs follow an explicit policy, and jitter plus admission control defuse the midnight herd. Precision is ±1 second, stated plainly, not promised as real-time."
