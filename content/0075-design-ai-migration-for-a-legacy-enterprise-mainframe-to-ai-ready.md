---
title: Design AI Migration for a Legacy Enterprise (Mainframe to AI-Ready)
group: AI System Design
order: 75
---

# Design AI Migration for a Legacy Enterprise (Mainframe to AI-Ready)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A legacy enterprise runs core processes on a mainframe (COBOL, batch windows, DB2/VSAM) and wants AI-ready data and services without a risky big-bang rewrite. Design the migration: strangler pattern, CDC, dual-run reconciliation and incremental AI use cases.

**Objective.** North-star: three AI use cases live on replicated, governed data within 9 months; zero unreconciled financial discrepancies during dual-run (hypothetical). Guardrails: batch window never breached, rollback to mainframe path always available until decommission gates pass.

## Clarifying questions (with the answers assumed)

- **What must stay on mainframe longest?** Core ledger/posting with regulatory certification; read-heavy and customer-facing layers move first.
- **Data gravity and latency?** Nightly batch is the current truth cycle; AI use cases split into batch-tolerant vs real-time.
- **Skills constraint?** COBOL knowledge concentrated in few staff — capture rules before they retire.

## Capacity exhibit

Size the system for “Design AI Migration for a Legacy Enterprise (Mainframe to AI-Ready)” before choosing components. The exhibit below uses labelled hypothetical volumes; replace them with measured traffic in a real interview and recompute the same way.

| Quantity | Value | Derivation |
|---|---|---|
| Mainframe estate | 4.2M lines COBOL, 380 batch jobs/night (hypothetical) | Batch window 23:00-05:00, 87% utilised |
| Data volumes | Core DB 18 TB, daily change 240 GB | CDC stream peak 38k changes/s at batch close |
| AI use cases | Document intake, call summarisation, fraud features | Two batch-tolerant, one streaming |
| Dual-run period | 2 quarters minimum for financial paths | Reconciliation tolerance zero for postings |

## Diagram

```text
Mainframe DB2 --CDC log stream--> Kafka -> lakehouse (contracts)
Batch extracts remain as reconciliation baseline
Strangler facade -> API layer -> new services (reads first,
  writes behind flags with mainframe fallback)
COBOL rules -> decision tables + golden-master replay tests
AI landing zone: feature/embedding stores, PII tokenised, lineage
Reconciliation engine: dual-run outputs compared record-by-record
```

## Architecture

The “Design AI Migration for a Legacy Enterprise (Mainframe to AI-Ready)” architecture separates the fast path from the judgement path, so expensive or human steps only touch the traffic that needs them.

- Change data capture from DB2 logs streams to Kafka, landing in lakehouse with schema contracts; batch extracts remain as reconciliation baseline.
- Strangler facade: API layer in front of mainframe transactions; new services implement read paths first, write paths behind feature flags with mainframe fallback.
- Rules extraction: static analysis plus SME workshops convert COBOL business rules into tested decision tables; golden-master tests replay historical inputs.
- AI landing zone: governed feature/embedding stores fed from replicated data, PII tokenisation at ingestion, lineage back to source tables.
- Reconciliation engine compares dual-run outputs record-by-record (counts, sums, hashes) nightly; discrepancies block cutover promotion automatically.

## Data and model design

Copybook layouts and EBCDIC encodings decoded with tested transforms; packed-decimal and date-century edge cases get explicit unit tests. Historical data quality is uneven — profile before training AI on it, and quarantine known-bad eras. Semantic layer defines business entities once (customer, account, claim) so AI use cases stop re-deriving them per project. Data retention and archival follow records policy, not storage convenience.

## Evals, safety and observability

Migration gates: reconciliation pass rate, batch window headroom, API latency/error budgets, AI use-case evals on replicated vs source data parity. Cutover criteria per domain with rollback rehearsal. Business-rule extraction validated by replaying 12 months of transactions and diffing decisions; unexplained diffs above 0.01% halt that domain.

## Cost exhibit

CDC + lakehouse + API platform ~$95k/month cloud; dual-run mainframe MIPS cost is the real line — budget 18 months of overlap. AI use cases return: document intake automation saves ~$140k/month handling; fraud features reduce losses measurably. Decommission savings (MIPS, licences) counted only after gates pass, never in year-one business case.

## Recommendation and phased rollout

**Recommendation.** Strangle and replicate; do not rewrite the core. Phase 1: CDC to lakehouse, semantic layer, reconciliation engine against batch truth. Phase 2: API facade with read paths migrated, rules extraction with golden-master replay for priority domains. Phase 3: AI use cases on governed replicated data, write-path migration domain by domain behind flags. Each domain cutover requires reconciliation pass and rollback rehearsal. Decommission savings enter the business case only after gates pass for that domain.

## Alternates — and when each wins

- Big-bang rewrite to cloud core: wins on clean end-state; loses on risk — multi-year programmes with regulatory re-certification fail expensively.
- Mainframe modernisation in place (APIs + AI on z/OS): wins where latency/residency demand it; loses cloud AI ecosystem and hiring pool, and MIPS pricing punishes AI workloads.

## Scaling and failure handling

Batch-close CDC burst is the scaling event: buffer in Kafka, process with backpressure, freshness SLAs defined relative to batch milestones. Domain-by-domain cutover keeps blast radius small. Peak business periods (year-end) freeze migrations; calendar is an architecture input.

## Cloud deployment (AWS / GCP / Azure)

AWS: DMS/CDC partners, MSK, S3+Iceberg, Bedrock in landing zone. GCP: Datastream, Pub/Sub, BigQuery, Agent Platform (formerly Vertex AI). Azure: Data Factory, Event Hubs, Fabric, Azure OpenAI. Mainframe connectivity (Direct Connect/ExpressRoute/interconnect) and latency to the sysplex decide region placement.

## Traps that fail this case

- Training AI on unreconciled replicated data and discovering skew in production.
- Extracting rules from code without SME validation of dead paths.
- Counting decommission savings before dual-run gates pass.
- Letting batch window utilisation hit 100% with no headroom for CDC overhead.

## Interview follow-ups

**Reconciliation finds systematic diffs in one domain — move?** Halt that domain's cutover, root-cause transform vs source rule, replay history; other domains continue — blast radius by design.

**Key COBOL SME retires mid-programme?** Rules capture and golden-master tests front-loaded for their domains; pair programming and recorded walkthroughs as insurance.

**Real-time AI needs data fresher than batch?** CDC streaming path for that domain with freshness SLA and staleness flags in features; batch remains reconciliation truth.

**Regulator asks for lineage of an AI decision?** End-to-end lineage from source table through transforms to feature/model version, exportable per decision.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: the batch window breaks before the lakehouse does

Scale here means transaction growth against a fixed estate. Daily change volume rises from 240 GB to 720 GB at $3\times$ and 2.4 TB at $10\times$; the CDC peak at batch close grows from 38k changes/s to roughly 114k/s and 380k/s. Kafka buffering and lakehouse ingestion absorb that with partitions and compute — the $95k/month platform line might reach $200–300k/month at $10\times$, still small beside dual-run MIPS. The core database growing from 18 TB toward 54 TB or 180 TB is a storage and snapshot problem, solvable with money.

$$H = 6\text{ h} \times (1-0.87) = 0.78\text{ h of headroom}$$

The binding constraint is that headroom: the 23:00–05:00 window is already 87% utilised by 380 batch jobs, so even 15% growth in batch work — not $3\times$ — breaches the window unless jobs are re-sequenced, parallelised or moved to CDC-fed incremental processing. CDC capture itself adds overhead on the source: change-data tables and log reads consume the same sysplex capacity the batch needs, so capture for additional tables must be budgeted against the 0.78 h. Second to break is reconciliation throughput: record-by-record comparison of counts, sums and hashes must finish before the next business day; at $10\times$ change volume the nightly compare becomes a distributed job with its own window, and sampling-based reconciliation for non-financial domains becomes necessary while postings keep zero-tolerance full comparison. Third is people: rules extraction from 4.2M lines of COBOL is SME-bound and does not scale with transaction volume at all — it scales with domains migrated, so a $10\times$ business with the same estate mainly needs the programme finished before the few COBOL experts retire. AI value scales better: document-intake savings of $140k/month at today's volumes become roughly $420k and $1.4M/month if document volume tracks transactions, which can fund accelerating the migration — but decommission savings still count only after gates pass.

### Failure drill: CDC lag plus a packed-decimal transform bug

Scenario: during month-end batch close, CDC lag grows past the freshness SLA and, simultaneously, reconciliation flags systematic diffs in a payments domain — a packed-decimal sign nibble is being decoded wrongly for negative amounts. Detection: CDC lag per table against batch milestones, reconciliation hash-mismatch rate above the 0.01% unexplained-diff halt threshold, and feature-freshness flags turning stale in the fraud model. Response: that domain's cutover halts automatically; the strangler facade routes reads and writes for the domain back to the mainframe path (the rehearsed rollback), AI features for the domain are quarantined so models fall back to batch-fresh values with staleness flags, and the transform is fixed and replayed from the retained log offset over the affected window. Other domains continue migrating — blast radius by design. Pass criteria: rollback executed within the rehearsal-proven time, replayed data reconciles to zero unexplained diffs for postings, 12 months of golden-master replay passes with the corrected transform, and a negative-amount test pack joins the copybook transform suite before the domain re-enters dual-run.

### Rollout and operating plan

Phase 1 (data-platform lead + mainframe DBA): CDC from DB2 logs to Kafka and lakehouse with schema contracts, semantic layer for customer/account/claim, reconciliation engine against batch truth; gate is reconciliation pass rate and batch-window headroom never below 10%. Phase 2 (integration lead + COBOL SMEs): API facade, read paths migrated, rules extraction with golden-master replay for priority domains, SME knowledge capture front-loaded for retirement-risk areas. Phase 3 (domain owners + AI product lead): document intake, call summarisation and fraud features on governed replicated data, then write-path migration domain by domain behind flags. Each domain cutover requires reconciliation pass, rollback rehearsal and a freeze check against peak business periods such as year-end. Success gates: three AI use cases live within nine months, zero unreconciled financial discrepancies, batch window never breached. Abort triggers: unexplained diffs above 0.01% halt that domain; window headroom under 5% freezes new capture tables. The programme board reviews MIPS overlap cost monthly, because 18 months of dual-run is the real budget line.

### Sources

- [Debezium documentation, connector for Db2 (log-based CDC and change-data tables)](https://debezium.io/documentation/reference/3.5/connectors/db2.html)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)

## Scoring rubric

| Dimension | What earns full marks |
|---|---|
| Problem framing | Constraints, objective and guardrails stated with numbers before components |
| Capacity maths | Peak load, storage and human capacity derived, not asserted |
| Architecture | Trust/latency boundaries clear; failure modes per component named |
| Evals and safety | Offline gates, online audits and slice metrics defined |
| Economics | Cost per successful outcome with the dominant cost identified |
| Trade-offs | Alternates with explicit win conditions; traps avoided |

## 60–90 second closing

Strangle, replicate, reconcile, then cut over domain by domain. AI value arrives early on governed replicated data while the ledger stays safe; decommission is earned through reconciliation gates, not announced by programme plan.
