---
title: Design Global Multi-Region Active-Active Deployment with Data Residency
group: Core System Design
order: 44
---
# Design Global Multi-Region Active-Active Deployment with Data Residency

> Hypothetical teaching numbers for case 44; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design active-active deployment across EU, US, and APAC for a SaaS product where EU customer data must stay in the EU, US data in the US, and users travel. Objective: p95 API latency under 150 ms in-region, region failure loses no committed data for in-region tenants and degrades gracefully for others, residency provable to auditors. Constraints: cross-region RTT 70-180 ms makes synchronous global consensus expensive; some data is global (product catalogue, feature flags), most is tenant-scoped; deletes and exports must honour residency too.

## Clarifying questions, with assumed answers

- Tenancy model? Assume tenant pinned to home region at signup; users of a tenant may travel, data does not.
- Scale? Assume 5,000 req/s global peak, 60% US, 30% EU, 10% APAC; 2 TB tenant data per region.
- Consistency needs? Strong within tenant/region; eventual for global catalogue and analytics.
- Failover expectation? Region loss: in-region tenants read-only or restored in second in-jurisdiction region; no silent cross-border failover for EU.

## Capacity maths

```text
Latency budget: in-region p95 150 ms; cross-region DB write +70-180 ms RTT
  -> synchronous cross-region writes break budget and availability (CAP)
Replication bandwidth: write rate 800 rows/s/region avg, 2 KB/row
  = 1.6 MB/s per stream; trivial bandwidth, latency is the constraint
Failover capacity: EU region loss shifts 30% traffic; second EU region must
  hold 100% EU load -> provisioned headroom cost ~+35% EU infra
Global data: catalogue 50k items, flags/config small -> replicate everywhere,
  versioned, eventual consistency fine
Backup: cross-region backups only within jurisdiction for pinned tenants
```

Residency converts failover from a technical choice into a legal one: EU tenants fail over inside the EU or not at all, and that headroom cost is quoted to the business explicitly.

## API and schema

```text
All APIs region-routed: api.eu.example.com / api.us... / api.apac...
  global router (DNS/anycast) sends tenant traffic to home region;
  travelling user token carries home_region claim, requests proxied or redirected
POST /v1/tenants {name, home_region}   -- immutable without migration workflow
GET  /v1/admin/residency-report?tenant= -> data locations, backups, subprocessors
```

```sql
tenants(tenant_id, home_region, residency_class, created_at)
-- every tenant table carries tenant_id; row-level security by tenant
global_catalogue(item_id, version, payload, updated_at)  -- replicated, LWW by version
outbox(region, event_id, tenant_id, type, payload, ts)   -- async integration events
audit_log(tenant_id, actor, action, region, ts)
```

Tenant home region is in the auth token and checked at the data layer, so a routing bug cannot silently write EU data to a US database.

## Diagram

```text
Tenant -> identity directory (tenant->home region, read-only)
  -> home-region cell: app + tenant DB + storage + queues + search
     (no cross-region sync calls in request path)
Within jurisdiction: 2nd region (async replication, failover)
Global: catalogue/config replicated; analytics residency-safe only
EU tenants fail over inside EU or not at all (legal, not technical)
```

## Architecture

Cell-based design: each region is a full cell (app tier, tenant database, object storage, queues, search) serving its pinned tenants. No cross-region synchronous calls in the request path. Global services are limited to identity directory (tenant-to-region mapping, replicated read-only), catalogue/config replication, and aggregated analytics with residency-safe anonymisation. Travelling users are routed to their tenant's home region; latency from another continent is accepted and explained, or read replicas of non-personal data are served locally.

Within a jurisdiction, two regions run active-passive or active-active per tenant shard for EU/US; APAC single region with backups in-jurisdiction where required. Replication within jurisdiction is asynchronous with RPO seconds, or synchronous across AZs within a region for RPO zero on commits. Conflict handling is mostly avoided by single-writer-per-tenant: a tenant writes only in its home cell; failover promotes the replica and fences the old primary to prevent split-brain writes when it returns.

Deployments roll region by region with canary tenants; schema migrations expand-only and backward compatible across versions because regions run different versions during rollout. Data residency evidence: infrastructure-as-code shows resource locations, backup policies are jurisdiction-scoped, support access is region-gated and audit-logged, and the residency report API answers auditor queries from the same metadata.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Cell per region, tenant pinned (recommended) | Residency hard requirement, latency local | Travelling-user latency, duplicated infra |
| Global active-active, one logical DB (Spanner/Cosmos class) | Data can live anywhere, strong consistency global | Residency pinning fights the abstraction; cost |
| Single region + CDN | Early product, no residency demand | Latency and region-loss risk at global scale |

## Scaling and failure handling

Region failure runbook: declare, fence primaries, promote in-jurisdiction replicas, shift DNS, verify tenant writes resume, reconcile outbox events. Partial failure (one AZ) is absorbed in-region. Replication lag alarms per tenant shard; lag beyond RPO target pages before it becomes data loss. Global router failure falls back to regional endpoints published to clients. Game days per jurisdiction twice a year, including the residency check that no EU data landed outside during failover.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Cells | EKS per region, Route 53 routing | GKE per region, Cloud DNS | AKS per region, Front Door |
| Tenant DB | Aurora/RDS per region | Cloud SQL/Spanner regional | Azure SQL/Postgres per region |
| Object storage | S3 regional, replication in-jurisdiction | GCS regional buckets | Blob with in-geo replication |
| Policy evidence | SCPs, Config rules | Org policy, VPC-SC | Azure Policy, data residency controls |

Cloud choice matters less than cell discipline; prevent cross-region resources by policy, not by convention.

## Traps

- "Active-active" with synchronous cross-region writes: latency and availability both fail at 180 ms RTT.
- Backups, logs, or analytics quietly replicating EU personal data to a US bucket.
- Support/engineer access from another jurisdiction without gating and audit.
- Tenant region mutable by a settings toggle; migration is a workflow with data movement proof.
- Split-brain after failover because the old primary was never fenced.

## Follow-ups, with answers

**EU region down, business asks to fail EU tenants to US "temporarily".** Refuse by design: policy blocks it, second EU region takes load; the residency promise is the product for those customers. Offer read-only degraded mode if second region is impaired.

**A global enterprise wants one tenant across regions.** Offer tenant per region with federated identity and aggregated reporting, or a residency-waiver contract with data classes split; do not quietly make one tenant multi-home.

**Latency complaints from travelling executives.** Serve non-personal reads locally, keep writes home-region, show region indicator; measure how many users actually travel before re-architecting.

**Auditor asks where deleted data went.** Deletion propagates to replicas and backups on documented timelines per jurisdiction, with tombstone audit records; restore procedures re-apply deletions.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: bandwidth stays trivial, headroom does not

At $3\times$ global traffic the split becomes $9{,}000$ req/s US, $4{,}500$ EU and $1{,}500$ APAC, tenant data reaches roughly $6$ TB per region, and write replication per stream rises to $2{,}400$ rows/s or about $4.8$ MB/s at $2$ KB per row. Cross-region latency is unchanged by scale, so synchronous global writes remain disqualified by the $70$–$180$ ms RTT against a $150$ ms p95 budget; what grows is the cost of the promise that the second EU region can absorb all EU load. That headroom, already near $+35\%$ of EU infrastructure, must be provisioned for $4{,}500$ req/s of failover traffic that normally serves far less. At $10\times$ — $50{,}000$ req/s global, $20$ TB per region, $8{,}000$ rows/s and $16$ MB/s per replication stream — bandwidth is still not the constraint. Identity-directory reads, tenant-shard rebalancing inside a jurisdiction, search indexing per cell and support-access auditing become the operational load, while travelling-user latency complaints scale with headcount rather than architecture. Adding a fourth jurisdiction multiplies cells, evidence and game days; it does not create a global database problem unless someone reintroduces synchronous cross-border writes for convenience.

$$B_{replication} = RowsPerSecond \times RowBytes = 800 \times 2\ \mathrm{KB} \approx 1.6\ \mathrm{MB/s}$$

The equation's small answer is the trap: teams optimise bandwidth while the real limits are RTT, residency law and idle failover capacity.

### Failure drill: EU primary region loss with a residency trap

Game-day the loss of the primary EU region during business hours, with an inject in which a well-meaning operator proposes failing EU tenants to a US region with spare capacity. Detection and control are procedural as much as technical: region health declares failure, primaries are fenced, in-jurisdiction replicas promote, DNS shifts, and policy tooling must refuse any route or restore target outside the EU for pinned tenants. Metrics watched are replication lag per tenant shard against the seconds-level RPO, write-resume time, outbox backlog, and a post-drill residency scan proving no EU tenant data, logs or backups landed outside the jurisdiction. Degradation is honest: EU tenants may run read-only or slower in the second EU region, travelling users see home-region latency, and global catalogue updates pause rather than diverge. Rollback to the recovered region happens only after fencing is verified and divergent writes are reconciled, never by simply flipping DNS back. The drill fails if any step requires an engineer to remember the residency rule instead of the platform enforcing it.

### Rollout and ownership

Expand cell by cell: prove one region end to end, add its in-jurisdiction partner, run failover game days, then repeat per jurisdiction with schema migrations kept expand-only because regions run different versions during rollout. Regional platform owners run cells and capacity, a global architecture owner guards cell discipline and the short list of global services, compliance owns residency evidence and auditor reporting, and product owns the tenant-region contract presented at signup. Success gates are in-region p95 under $150$ ms, failover with RPO inside target, residency report generated from infrastructure metadata matching reality, and deletion propagation demonstrated across replicas and backups. Abort a regional launch if backups or analytics pipelines cannot be scoped in-jurisdiction, if support access cannot be region-gated and audit-logged, or if headroom funding for full failover load is deferred. Tenant home-region changes remain a migration workflow with data-movement proof, priced and scheduled, not a settings toggle support can flip under pressure.

Data-class sensitivity should be reviewed whenever product adds a feature, because a harmless-looking global table can become personal data once it carries user identifiers, free text or precise timestamps. New global datasets therefore pass a residency classification before replication is enabled, with default-deny for tenant-scoped fields. Retrofitting classification after analytics copies exist is how residency programmes acquire exceptions that auditors quite reasonably refuse to accept.

### Sources

- [EU General Data Protection Regulation, EUR-Lex text](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Google Cloud Spanner documentation](https://cloud.google.com/spanner/docs)

## Rubric

Cell/residency architecture 30; consistency and latency maths 20; failover within jurisdiction 20; deployment/schema discipline 15; audit evidence 15.

## 60-90 second closing

"Cells, not one global system: each region serves its pinned tenants end to end, no synchronous cross-region calls in the request path, global data limited to catalogue and config replicated eventually. EU tenants fail over to a second EU region or degrade — never silently to the US — and that headroom cost is stated up front. Home region travels in the auth token and is enforced at the data layer, backups and logs obey the same residency as primary data, and the residency report is generated from infrastructure metadata an auditor can check."
