---
title: Design Collaborative Document Editing (Google Docs-like)
group: Core System Design
order: 31
---
# Design Collaborative Document Editing (Google Docs-like)

> All scale figures are hypothetical teaching numbers.

## Requirements

Multiple users edit one document simultaneously: see each other's cursors/selections, changes appear in < 200 ms, no lost edits under concurrency or brief disconnection, comments/suggestions, version history with restore, sharing permissions (view/comment/edit), offline editing with sync on reconnect. Rich text (formatting, lists, tables, embedded images). Out of scope: spreadsheet formulas, presentation mode.

Targets: operation latency p95 < 200 ms same-region, document load < 1 s, convergence guaranteed: all replicas reach identical state after exchanging operations. Availability: editing continues offline/locally during server outage.

## Capacity estimation, step by step

Assume 100M DAU, 10M documents edited/day, average 3 concurrent editors per active doc, peak 5M concurrent editing sessions. Typing generates ~2 ops/s per active editor but only ~20% typing at once → 2M ops/s peak ingress. Each op small (insert/delete/format, ~100 B) → 200 MB/s ingress; fan-out to other editors (×2 average) → 400 MB/s egress. Bandwidth trivial; ordering, transformation and fan-out latency are the problem.

Storage: operation log per document grows unboundedly (a heavily edited doc: 1M ops). Snapshots + op log compaction: snapshot document state periodically (e.g. every 1,000 ops or hourly), retain ops since snapshot for sync/history; full history archived compressed. Documents: 10B stored × average 50 KB snapshot = 500 TB for snapshots alone, before op logs/history. Presence/cursor updates: 5M sessions × 2/s = 10M ephemeral updates/s — separate lightweight channel, never persisted, coalesced.

Hot document: 10k viewers/editors on one doc (viral sheet/doc) — fan-out per op to 10k clients; cap editors, viewers get batched updates via pub/sub tree.

## API and data model

```text
WS connect doc_id (auth) -> snapshot {state, version} + presence
Client op: {doc_id, base_version, op: insert(pos,text)|delete(pos,len)|format(range,attrs),
            client_op_id}
Server broadcast: {version, op (transformed), author}
REST: create/share/list docs, comments CRUD, version history, export
```

```sql
documents(id, owner_id, title, created_at, current_version, snapshot_ref)
operations(doc_id, version, author_id, op JSONB, client_op_id, ts)  -- append-only
snapshots(doc_id, version, state_blob_ref, ts)
permissions(doc_id, user_id/group, role: viewer|commenter|editor|owner)
comments(id, doc_id, anchor_range, author, body, resolved)
```

Document state modelled as sequence of characters/elements with attributes; operations reference positions (OT) or stable element ids (CRDT) depending on algorithm choice.

## Architecture

```text
Client editor (local state, optimistic apply) --WS--> collaboration gateway
  -> document session service (shard by doc_id): sequence ops, transform, persist
  -> broadcast transformed ops to other editors; presence via ephemeral pub/sub
Persistence: op log (append) + periodic snapshots to object storage
Async: search indexing, export rendering, notifications, abuse scanning
Offline client: local op queue -> on reconnect, sync via version exchange
```

One session service instance owns a document's sequencing at a time (consistent hashing by doc_id + lease), giving a total order of operations per document — the simplification that makes OT tractable.

## Deep dives

**OT vs CRDT — the core decision.** Operational Transformation: server transforms concurrent ops against each other so positions adjust (insert at 5 vs concurrent insert at 3 shifts to 7); proven at scale in Docs-class systems, needs central sequencer and careful transform functions for every op pair — notoriously bug-prone with rich text. CRDTs (Yjs/Automerge-style): elements/runs carry unique ids, operations commute by design, offline/peer sync natural, no central transform; cost: metadata per element/run (tombstones for deletes), document state larger, garbage collection of tombstones needs coordination. Modern default for new builds: CRDT library for the data layer + server as relay/persistence/sequencer for history; OT if replicating Docs exactly with central authority. Either way, state convergence property and test it (property-based tests with random concurrent ops).

**Optimistic local editing and reconciliation.** Client applies own op instantly, sends with base_version; server transforms against ops since base, assigns version, broadcasts; client rebases pending unacked ops over incoming remote ops. Cursor/selection positions transform with ops so carets do not jump. Undo is per-user: inverse op transformed against subsequent ops, not global rollback.

**Persistence and history.** Op log append is the write path (batched, e.g. flush every 100 ms or 50 ops — durability window stated; client retains unacked ops and resends). Snapshots compact load time; version history UI groups ops by time/author into named versions, restore = new snapshot applied as new version (history never rewritten). Comments anchored to element ids/ranges that move with edits; resolved threads retained.

**Presence and awareness.** Cursor positions, selections, typing indicators over ephemeral channel with coalescing (2/s modelled above; cap bursts), TTL expiry; colours/names from identity service; viewer count aggregated for hot docs. Presence must never block op path — separate queues, shed first under load.

**Permissions and sharing.** Role checks at connect and per op (revoked editor's socket closed, pending ops rejected); link sharing with role + expiry; suggestion mode: edits as proposals requiring accept (ops stored in suggestion layer). Audit log for enterprise: who viewed/edited/exported. Encryption: TLS + at-rest; E2EE conflicts with server-side search/history features — product decision stated explicitly.

## Diagram

```text
 Editor A/B --WS op(base_v)--> [Gateway]
 Viewer <--batched ops--          |
                    [Doc session: doc_id shard + lease]
                     sequence -> OT / CRDT merge
                     |            |             |
                     v            v             v
                [Op log]     [Snapshots]  [Presence]
                     +--> history, search, export (async)
 Offline: local queue -> reconnect -> version exchange
 Permissions: connect + per op; comments anchored
```

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| OT + central sequencer | Proven rich-text at scale, compact state | Transform complexity, offline harder |
| CRDT (Yjs-class) | Offline-first, simpler convergence proof | Metadata/tombstone growth |
| Locking (one editor at a time) | Simplicity, structured docs | Not real collaboration |
| Managed (Liveblocks/Fluid Framework-based) | Speed to market | Cost, data control, custom model |

## Scaling and failure handling

Shard by doc_id; hot doc gets dedicated session capacity, viewers separated from editors (viewer fan-out via pub/sub, batched 1 s). Session node death: clients reconnect, resync from snapshot+op log, unacked ops resent and deduped by client_op_id. Op log store failure: editing pauses to offline mode locally rather than losing ops. Region failure: docs homed per region fail over with op-log replication; brief read-only window acceptable. Corrupt op/snapshot: versioned snapshots allow rollback to last good state.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Collaboration compute | EKS + NLB (WS) | GKE + Cloud LB | AKS + Front Door/SignalR |
| Op log/store | DynamoDB + S3 snapshots | Bigtable/Firestore + Cloud Storage | Cosmos DB + Blob |
| Presence/pub-sub | ElastiCache for Valkey/Redis OSS | Memorystore for Valkey/Redis | Azure Managed Redis |
| Search/export | OpenSearch + ECS workers | Vertex AI Search + Cloud Run | AI Search + Container Apps |

Verify current service names in vendor docs: Microsoft Azure Managed Redis https://azure.microsoft.com/en-ca/products/managed-redis ; Google Cloud Memorystore https://docs.cloud.google.com/memorystore/docs . Check hot-doc op-log partitions against per-partition write limits.

## Traps

- Last-writer-wins whole-document saves destroying concurrent edits.
- Transform functions untested for op-pair combinations.
- Presence traffic on same path as operations.
- Op log without snapshots: document load replays millions of ops.
- Permission check only at page load, not per operation/socket.
- Undo implemented as global rollback erasing others' work.

## Follow-ups, with answers

**Offline for a week, then sync?** CRDT merges cleanly; OT client rebases queued ops against server history — large divergence may need snapshot diff; conflicts surfaced as suggestions if unmergeable.

**Tables/images/embeds?** Elements as atomic nodes in sequence with own ids; cell content as nested sequences; images referenced by media id, uploaded separately.

**Version history storage cost?** Snapshot deltas + op compression, retention tiers by plan, cold archive; named versions pinned.

**Anonymous link editors abuse?** Rate limits, captcha, owner controls, vandalism rollback via history, edit suggestions for untrusted.

**Real-time comments/notifications?** Comment events on same WS channel; offline mentions via notification system.

## Rubric and closing

Rubric: requirements/convergence (20), session/op capacity maths (15), OT vs CRDT decision (30), persistence/snapshots/history (15), presence/permissions (10), hot-doc/failure handling (10).

Closing: "Documents are sharded to a session service that sequences operations; clients edit optimistically and rebase pending ops over remote ones. I would build on a CRDT data layer for offline-first convergence — or OT with a central sequencer if matching Docs semantics exactly — with property tests proving replicas converge. Operations append to a log compacted by snapshots for load time and history, presence rides a separate ephemeral channel, and permissions are enforced per operation. Viewers of a hot document get batched fan-out so editors keep sub-200-millisecond latency."
