---
title: Design a Payments Ledger (Double-Entry)
group: Core System Design
order: 27
---
# Design a Payments Ledger (Double-Entry)

> All scale figures are hypothetical teaching numbers.

## Requirements

Core ledger for a payments platform: accounts (user wallets, merchant, fees, tax, settlement), transfers between accounts, holds/authorisations, captures, refunds, payouts — every movement as balanced double-entry journal entries, immutable history, balances derivable and auditable, multi-currency, idempotent APIs, reconciliation with banks/payment processors. This is the system of record for money; correctness outranks latency and availability.

Targets: no lost/duplicated postings, debits = credits always, balance queries p95 < 100 ms, posting throughput 5,000 journal entries/s peak, audit reconstruction for any account at any past time.

## Capacity estimation, step by step

Assume 50M transactions/day; each transaction = 1 journal entry with 2–6 lines (legs). Entries: 50M/day ≈ 580/s average, 5,000/s peak. Lines: ~200M/day. Storage per line ~200 B with indexes → 40 GB/day, ~15 TB/year. Partition by time and account shard; hot recent months on fast storage, archive older with query access for audits.

Balance reads: product surfaces check balance before payments — 100M reads/day. Derived balance by summing all lines per read is impossible for active accounts; maintain materialised balance per account updated in same transaction as posting, plus periodic verification by recomputation. Hot accounts: platform fee account receives a leg in most transactions → one row updated 5,000/s serialises. Solution: sharded sub-accounts for system accounts (fee_account_0..63, summed for reporting) or append-only balance deltas aggregated async for system accounts where real-time exact balance is not needed.

Locking: transfer touches 2+ accounts; lock accounts in id order inside DB transaction to avoid deadlocks; contention only when same account in concurrent transfers (user wallet usually low, merchant/system accounts high — hence sharding).

## API and data model

```http
POST /v1/transfers {idempotency_key, currency, legs:[{account, direction: debit|credit,
                     amount_minor}], metadata:{order_id}} -> {journal_id, status: posted}
POST /v1/holds {account, amount, expires_at} -> hold_id
POST /v1/holds/{id}/capture {amount} / release
GET /v1/accounts/{id}/balance -> {available, held, currency, as_of}
GET /v1/accounts/{id}/statement?from&to&cursor
```

```sql
accounts(id, type, currency, status, allow_negative, shard_group)
journal_entries(id, idempotency_key UNIQUE, ts, description, reversal_of, metadata)
journal_lines(entry_id, account_id, direction, amount_minor, currency)
balances(account_id, currency, balance_minor, version)  -- materialised, txn-updated
holds(id, account_id, amount_minor, status, expires_at)
```

Amounts integer minor units; currency per line; entry must balance per currency (FX conversion uses explicit FX gain/loss and rate snapshot legs). Entries immutable: corrections are reversal entries referencing original.

## Architecture

```text
Payment services -> ledger API (validate, idempotency) -> posting engine
  -> DB transaction: insert entry+lines, update balances (ordered locks),
     check available >= 0 where required, outbox event
  -> events (Kafka via outbox) -> notifications, risk, analytics, statements
Reconciliation service: bank/processor files vs ledger settlement accounts
Verification jobs: recompute balances from lines, trial balance debits=credits
```

Single strongly-consistent store (sharded by account with cross-shard transfer protocol if needed) — start with one primary cluster (Aurora/Spanner-class) because 5,000 entries/s is within a well-tuned relational primary; shard only when proven necessary, since cross-shard atomicity is where ledger bugs breed.

## Diagram

```text
[Payment services] --POST /transfers (idempotency key)--> [Ledger API]
                                                              |
                                          validate: legs>=2, debits=credits
                                                              v
                                                    [Posting engine]
                                                              |
                              one DB transaction: lock accounts in id order,
                              check available = balance - holds, insert
                              entry+lines, update balances, write outbox
                                                              |
              +----------------------+------------------------+
              v                      v                        v
     [Materialised balances]  [Outbox -> Kafka events]  [Immutable journal]
     [fee acct shards 0..63]   notifications/risk        corrections=reversals
[Bank/processor files] -> [Reconciliation] -> breaks/suspense queue
[Trial-balance job] ----> proves sum(debits)=sum(credits) per currency
```

## Deep dives

**Posting invariants.** Validate: legs ≥ 2, debits = credits per currency, accounts exist/active/currency match, amount > 0, idempotency key unseen (return original result if seen with same payload; error if same key different payload). Available balance = balance − active holds; debit that would overdraw non-negative accounts rejected inside transaction after locking balance row. Version column on balances for optimistic checks in read paths.

**Holds/captures/refunds.** Hold reduces available, not balance; capture posts journal entry moving funds and closes hold (partial capture releases remainder); expiry releases automatically. Refund = new entry reversing original legs (possibly partial, to original source account even if closed → suspense account workflow). Chargeback = forced reversal entry + fee legs, account may go negative per policy with collections workflow.

**Reconciliation.** Settlement accounts mirror external reality: processor payouts, bank statements imported daily/intraday; match by reference/amount/date; breaks queued for ops with ageing alerts. Ledger is truth for internal balances; external accounts must reconcile to bank or something is wrong — unreconciled difference is a severity metric, not a rounding bucket. Suspense/clearing accounts hold unmatched items with mandatory clearance SLA.

**Audit and reporting.** Statement = lines for account ordered by entry ts/id with running balance (computed from opening balance + lines). Point-in-time balance: materialised snapshots daily + replay lines since snapshot. Trial balance job proves sum debits = sum credits globally and per currency. Access controls: posting API restricted to payment services, human access read-only with break-glass, all queries audit-logged.

**Multi-currency/FX.** Accounts single-currency; conversion transfer has 4 legs (debit INR user, credit INR FX account, debit USD FX account, credit USD recipient) with rate snapshot; FX accounts revalued periodically, gains/losses to P&L account. Rounding: minor-unit rounding difference leg to rounding account — never silently drop paise/cents.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Relational double-entry (chosen) | Correctness, audit, moderate throughput | Hot accounts; sharding complexity later |
| Balance column + transaction log (single-entry) | Simplicity | No self-checking invariant; audit pain |
| Event-sourced only, balances derived | Full history purity | Balance read cost; snapshot machinery |
| Vendor ledger (Modern Treasury/Formance) | Speed, compliance features | Cost, control, integration fit |

## Scaling and failure handling

Scale reads via replicas (statements, balance reads with staleness label where acceptable); writes scale by sharding accounts with two-phase posting for cross-shard transfers only when single primary saturates — measure first. DB failure: synchronous replica failover, posting pauses rather than risking divergence; idempotency keys make client retries safe after failover. Poison entry blocking verification: quarantine and alert; ledger never auto-edits history. Clock: entry ordering by DB sequence, timestamps for display; backdated entries only via explicit value-date field with policy.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Ledger DB | Aurora PostgreSQL (Multi-AZ) | AlloyDB/Spanner | Azure SQL/Cosmos DB (strong) |
| API compute | ECS/EKS | Cloud Run/GKE | Container Apps/AKS |
| Events/outbox | MSK + SQS | Pub/Sub | Event Hubs/Service Bus |
| Archive/audit | S3 Object Lock + Athena | Cloud Storage lock + BigQuery | Blob immutability + Synapse |
| Keys/access | KMS + IAM | Cloud KMS + IAM | Key Vault + Entra ID |

Service check: the archive row relies on Amazon S3 Object Lock's WORM retention modes for audit copies (AWS docs, https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-managing.html); compliance mode cannot be shortened even by the account root user.

## Traps

- Floating-point money.
- Updating/deleting journal entries to "fix" mistakes.
- Balance check outside transaction (race overdraws).
- Hot system account row serialising all postings.
- Idempotency key without payload comparison.
- Suspense account as permanent dumping ground.

## Follow-ups, with answers

**Negative balance policy by account type?** User wallets no; merchant/settlement maybe within limits; system accounts yes; enforced per account flag in posting.

**Interest/fees accrual?** Scheduled accrual entries daily, capitalisation monthly; accrual accounts separate from principal.

**Ledger for crypto assets?** Same double-entry with asset units and precision per asset; custody reconciliation against on-chain balances.

**High-throughput micropayments (100k/s)?** Batch netting: aggregate micro-transfers off-ledger with periodic net settlement entries, accepting intraday exposure limits.

**Regulatory reporting?** Derived read models from journal; report definitions versioned; auditors get read replica + reconstruction tooling.

## Rubric and closing

Rubric: requirements/invariants (25), throughput/hot-account maths (15), posting transaction design (25), holds/refunds/reconciliation (20), audit/multi-currency (10), failure stance (5).

Closing: "Every movement is a balanced, immutable journal entry in integer minor units, posted in one transaction that locks accounts in order, checks available balance including holds, updates materialised balances and writes an outbox event. Corrections are reversals, system accounts are sharded to avoid hot rows, and reconciliation against banks with a trial-balance proof keeps the ledger honest. Throughput is modest; the design spends its complexity on never losing or duplicating money and being able to reconstruct any balance at any time."
