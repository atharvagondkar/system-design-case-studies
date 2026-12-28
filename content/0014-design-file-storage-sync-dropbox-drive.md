---
title: Design File Storage & Sync (Dropbox / Drive)
group: Core System Design
order: 14
---
# Design File Storage & Sync (Dropbox / Drive)

> Hypothetical teaching numbers throughout.

## Requirements

Upload/download files from desktop/mobile/web, automatic sync across a user's devices, folder sharing with permissions (view/edit), version history (30 days+), trash/restore, offline edits reconciled on reconnect, large files (up to 100 GB) resumable, delta sync so editing 1 MB of a 1 GB file uploads ~1 MB. Out of scope: real-time co-editing (separate case), full-text search depth (metadata + basic content index only).

Targets: durability 11 nines for stored data (object-store class), sync propagation p95 < 10 s for small changes when online, no silent data loss on conflicts — conflict copies over overwrites. Bandwidth efficiency is a feature: dedupe and delta sync directly cut cost.

## Capacity estimation, step by step

Assume 100M users, 10M DAU syncing, average stored 20 GB/user → 2 EB logical. With dedupe (identical blocks across users/files) maybe 40% saving → 1.2 EB physical before erasure-coding overhead (~1.4x) → ~1.7 EB raw. That is hyperscale; the design must be block-based and content-addressed from day one.

Changes: 10M DAU × 50 file changes/day = 500M metadata operations/day ≈ 5,800/s average, 30k/s peak — metadata service is a serious distributed DB workload. Upload bytes: 500M changes × average delta 200 KB = 100 TB/day ≈ 9.3 Gbps average ingress; downloads similar or higher. Block size choice: 4 MB blocks (Dropbox-style) — a 1 GB file = 256 blocks; block index per file version stored as manifest. Smaller blocks improve delta efficiency, worsen metadata (a 100 GB file at 256 KB blocks = 400k block refs per version).

Metadata: files/folders/versions/shares — billions of rows; shard by user/namespace id. Block store: content-addressed by SHA-256 hash; block index maps hash → storage locations + refcount.

## API and data model

```http
POST /v1/files:upload-session {path, size, block_hashes:[...]}
 -> {missing_blocks:[indices], upload_urls}     # client uploads only missing blocks
POST /v1/files:commit {session, parent_version} -> {file_id, version, conflict?}
GET  /v1/changes?cursor=... -> ordered namespace changes since cursor (long-poll)
GET  /v1/files/{id}/download -> signed URLs per block / assembled stream
POST /v1/shares {file_id, grantee, role}
```

```sql
namespaces(id, owner_id, type: personal|shared)
nodes(id, namespace_id, parent_id, name, type, current_version, deleted_at)
versions(file_id, version_no, manifest_ref, size, author, ts)  -- manifest = block hash list
blocks(hash PK, size, locations, refcount)
shares(namespace_or_node_id, user_id, role)
change_log(namespace_id, seq, node_id, change_type, version)  -- sync cursor source
```

## Diagram

```text
Client sync: watch FS -> chunk+hash -> ask missing blocks
  -> upload blocks direct (presigned) -> commit manifest (atomic)
Metadata svc (shard by namespace): versions, shares, change log
Change notify (long-poll/WS) -> devices pull missing blocks
Block store: content-addressed, erasure-coded, replicated
```

## Architecture

```text
Client sync engine: watch FS -> chunk+hash -> ask server missing blocks
   -> upload blocks direct to block store (presigned) -> commit manifest
Metadata service (sharded by namespace): versions, shares, change log, conflict check
Notification: long-poll/websocket per device -> pull changes -> download missing blocks
Block store: content-addressed, erasure-coded, cross-region replication for durability
Web/API: same metadata + block services; preview/thumbnail workers async
```

Commit is the atomic moment: blocks uploaded first (orphans garbage-collected), then manifest commit with parent-version check creates the new version and appends to change log in one metadata transaction.

## Deep dives

**Chunking and dedupe.** Fixed 4 MB blocks are simple; content-defined chunking (rolling hash boundaries) survives insertions shifting all subsequent bytes — a 1-byte insert at the start of a 1 GB file invalidates every fixed block after it, but only ~1 content-defined chunk. Use content-defined chunking with target 1–4 MB, min/max bounds. Dedupe within user always; cross-user dedupe saves storage but leaks existence ("this file already exists") — a privacy/security concern for known-file confirmation attacks; mitigate by only deduping blocks the client proves possession of via hash challenge, and consider per-user encryption keys making cross-user dedupe impossible (product decision: E2EE vs dedupe/search).

**Sync protocol and conflicts.** Each namespace has a monotonic change sequence; devices keep a cursor, long-poll for changes, apply in order. Offline edits: client commits with parent_version it based on; if server version moved, server accepts as new version but flags conflict — client creates "file (conflicted copy)" for the losing branch rather than merging binaries. Rename/move are metadata ops with node ids stable across paths, so moving a folder does not re-upload content. Deletes are tombstones propagated via change log, purged after trash retention.

**Sharing and permissions.** Shared folder = namespace with member roles; permission checks on every metadata op and block download URL issuance (signed, short-lived, scoped to file version). Revoking access stops future sync; already-downloaded local copies cannot be clawed back — state honestly. Link sharing: capability URLs with optional password/expiry, view-only by default, download-disable is advisory (screenshots exist).

**Version history and storage cost.** Every version's manifest retained; blocks refcounted across versions/users; GC deletes zero-ref blocks after grace period. Old versions of frequently edited large files dominate cost: tier cold blocks to cheaper storage, cap version retention by plan, and store manifests compactly (delta-encoded block lists).

**Client engine realities.** Filesystem watching misses events → periodic rescan reconciliation. Partial downloads resume by block. Bandwidth throttling, LAN sync between devices on same network (peer transfer with server coordination) for large files. Sync status UX (syncing/synced/conflict) driven by change-log cursor lag — users forgive slowness, not uncertainty about whether a file is safe.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Block-level content-addressed (chosen) | Delta sync, dedupe, large files | Client + metadata complexity |
| Whole-file upload (simple Drive clone) | Small files, MVP | Bandwidth, large-file pain |
| Object storage + git-like versioning | Developer tools | Consumer UX, sharing model |
| E2EE zero-knowledge | Privacy positioning | No web preview/search/dedupe; key loss = data loss |

## Scaling and failure handling

Metadata shard hot namespace (company-wide shared folder): split change log reads via replicas, cache permission checks briefly. Block store node loss: erasure coding reconstructs; durability via cross-AZ/region placement. Metadata DB failure: sync pauses, clients queue changes locally — offline-first design means outage is delay, not loss. Corrupt block detection: hash verified on download and by background scrubbing; repair from replicas. GC bug deleting live blocks is the catastrophic failure: grace periods, refcount audits, and soft-delete quarantine before physical removal.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Block storage | S3 (Intelligent-Tiering/Glacier) | Cloud Storage (Nearline/Archive) | Blob (Cool/Archive) |
| Metadata DB | DynamoDB/Aurora sharded | Bigtable/Spanner | Cosmos DB |
| Change notifications | AppSync/WebSocket via ALB, SQS | Pub/Sub + Cloud Run WS | SignalR/Service Bus |
| Preview workers | Lambda/ECS | Cloud Run | Container Apps/Functions |

## Traps

- Whole-file re-upload on every save.
- Path as identity: rename breaks sharing/history.
- Last-writer-wins silently destroying offline edits.
- Refcount GC without grace period/quarantine.
- Signed download URLs that never expire or ignore revocation.

## Follow-ups, with answers

**Real-time co-editing added?** Separate OT/CRDT service for documents; file sync remains for everything else; do not force one model on both.

**Search inside files?** Async indexing pipeline extracting text; index sharded by user with permission filtering at query time; E2EE variant makes this client-side only.

**Ransomware mass-encryption sync?** Version history is the recovery; anomaly detection (mass change rate) pauses sync and alerts; immutable version retention window.

**Migrating a user between regions (residency)?** Namespace metadata + blocks replicated to new home region, cutover by cursor, old copies deleted per policy with audit log.

## Deep dive — sensitivity, failure drills and operating plan

### Scaling the sync numbers

Baseline metadata peaks at $30{,}000$ operations/s, upload traffic averages $100$ TB/day or $9.3$ Gbps, and $100$ million users storing $20$ GB each make $2$ EB logical, about $1.2$ EB after the assumed dedupe and $1.7$ EB raw after erasure coding. Tripling active syncers pushes metadata toward $90{,}000$ operations/s and ingress toward $300$ TB/day ($28$ Gbps average, with evening peaks well above that). Sharding by namespace handles the average; a company-wide shared folder does not care about averages. Its change log, permission checks and notification fan-out form a hot namespace whose reads need replicas and whose writes may need sequencing care. Block storage, by contrast, scales by adding capacity and repair bandwidth.

At $10\times$ activity, metadata reaches roughly $300{,}000$ operations/s at peak and uploads about $1$ PB/day:

$$
10\times100\ \mathrm{TB/day}=1\ \mathrm{PB/day}\approx93\ \mathrm{Gbps\ average}
$$

If stored data also grew tenfold, logical storage would be $20$ EB and raw capacity near $17$ EB under the same dedupe and coding assumptions — a procurement and power problem before it is an algorithm problem. More subtle is manifest metadata: a $100$ GB file in $256$ KB chunks carries about $400{,}000$ block references per version, so version history for frequently edited large files can rival block data in operational pain. What breaks first in practice is garbage-collection confidence. Refcount audits, quarantine queues and repair of erasure-coded fragments must keep pace, or the system either leaks storage expensively or, far worse, deletes live blocks. Delta-sync efficiency is therefore both a bandwidth feature and a safety margin for repair traffic.

### Drill: quarantine fills with blocks that are still referenced

Simulate a refcount bug after a metadata deploy: blocks entering GC quarantine rise to five times baseline, and sampled audits find $0.1\%$ still referenced by live manifests. Detection thresholds are quarantine inflow, audit mismatch rate, and download hash-verification failures — the last must remain zero. The storage on-call halts physical deletion immediately while keeping uploads and commits running; metadata engineering freezes the suspect deploy and replays change logs to rebuild refcounts for affected namespaces. Quarantined blocks are restored to live status where any manifest references them, and the grace period is extended until two clean audits pass. Client sync is not paused, because offline-first clients would merely accumulate a larger reconciliation storm. The drill fails if anyone proposes deleting first and restoring from erasure coding later: durability machinery is not a substitute for knowing what is referenced.

### Migrating clients to content-defined chunking

Client engineering owns chunking and resumable upload; metadata engineering owns manifests that may mix old fixed blocks and new variable chunks; storage engineering owns dedupe accounting; support owns conflict-copy explanations. Roll out to internal devices, then $1\%$ of desktop clients, measuring uploaded bytes per edited megabyte, commit conflict rate, CPU and battery impact, and missing-block accuracy. Success is at least a $30\%$ reduction in delta-upload bytes on insertion-heavy files with no rise in conflict copies or sync lag beyond the $10$-second p95 target. Abort if manifests grow enough to erase bandwidth savings, if low-end laptops throttle visibly, or if any file commits pointing at blocks the server never received. Old clients keep reading new manifests through server-side block lists; nobody is forced into a flag-day upgrade to open their own files.

### Bandwidth fairness between devices

A household or company uplink can be saturated by one machine restoring a large folder while another tries to sync a small contract. Client-side scheduling should prioritise small metadata commits and recently edited files over bulk backfill, with per-device and per-namespace fairness on the server for block downloads. Otherwise p95 sync propagation for small changes — the promise users actually feel — is destroyed by transfers nobody is watching. Show queue position honestly in the client: waiting behind a $40$ GB restore is understandable, unexplained spinning is not.

### Sources

- [Dropbox Engineering, scaling Magic Pocket to exabytes](https://dropbox.tech/infrastructure/magic-pocket-infrastructure)
- [Amazon S3 documentation, data durability](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html)

## Rubric and closing

Rubric: requirements/conflict stance (15), capacity incl. dedupe/metadata maths (20), chunking/delta/dedupe (25), sync protocol and conflicts (20), sharing/permissions (10), durability/GC safety (10).

Closing: "Files are content-defined chunks addressed by hash; clients upload only missing blocks directly to the block store, then commit a manifest atomically against a parent version. Namespaces carry a monotonic change log that devices follow by cursor, renames are metadata-only, and conflicting offline edits become conflict copies instead of silent loss. Sharing is namespace membership with short-lived signed block URLs, versions are retained manifests over refcounted blocks, and garbage collection quarantines before it deletes. Delta sync and dedupe are not optimisations here — at exabyte scale they are the cost model."
