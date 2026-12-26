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

## Rubric

Cell/residency architecture 30; consistency and latency maths 20; failover within jurisdiction 20; deployment/schema discipline 15; audit evidence 15.

## 60-90 second closing

"Cells, not one global system: each region serves its pinned tenants end to end, no synchronous cross-region calls in the request path, global data limited to catalogue and config replicated eventually. EU tenants fail over to a second EU region or degrade — never silently to the US — and that headroom cost is stated up front. Home region travels in the auth token and is enforced at the data layer, backups and logs obey the same residency as primary data, and the residency report is generated from infrastructure metadata an auditor can check."
