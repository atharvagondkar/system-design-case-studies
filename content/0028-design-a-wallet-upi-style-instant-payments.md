---
title: Design a Wallet / UPI-Style Instant Payments
group: Core System Design
order: 28
---
# Design a Wallet / UPI-Style Instant Payments

> All scale figures are hypothetical teaching numbers.

## Requirements

Users pay merchants/people instantly from bank account or wallet balance via alias (phone/VPA-style id), QR codes, collect requests; PIN/biometric authorisation; real-time confirmation to both parties; transaction history, dispute/refund flow; limits per user/bank; works on low-end phones and flaky networks. Interoperability: switch routes between payer bank, payee bank, and apps — design our PSP/app + switch-facing layer, not the national switch itself.

Targets: payment completion p95 < 5 s end-to-end, success rate > 99% excluding user/bank declines, no double debit on retries, status enquiry resolves ambiguity (never leave user unsure if money moved).

## Capacity estimation, step by step

Assume our app processes 50M payments/day: average 580/s, peak 5,000/s (festival/salary-day spikes 3x). Each payment = multiple hops (app → PSP → switch → payer bank → switch → payee bank → notifications). Our state per payment ~2 KB across records/logs; 50M × 2 KB = 100 GB/day. Status checks/retries multiply API calls 3–5x during incidents — design for 25k API req/s peak with idempotency everywhere.

Latency budget: app→PSP 300 ms, switch routing 500 ms, payer bank debit+PIN verify 1.5 s, payee credit 1 s, notifications async. Bank latency variance dominates; timeouts per hop with status-enquiry fallback rather than blind retry (retrying a debit is how double debits happen).

Wallet float: if wallet balances held, total float is regulated (escrow/trust account, reconciliation daily); wallet-to-wallet transfers are ledger entries (previous case), wallet-to-bank goes through payout rails.

## API and data model

```http
POST /v1/payments {payee_alias|qr_payload, amount_minor, idempotency_key, note}
 -> {txn_id, status: processing|success|failed, auth_required}
POST /v1/payments/{id}/authorize {pin_block (encrypted)}  # or SDK-collected
GET /v1/payments/{id}  (status enquiry)
POST /v1/collect-requests {payer_alias, amount, expiry}
GET /v1/history?cursor
```

```sql
users(id, phone, kyc_tier, status); bank_accounts(id, user_id, bank_code, masked_acct, is_primary)
aliases(alias PK, user_id, account_id)  -- VPA-style, resolvable via switch directory
transactions(id, idempotency_key UNIQUE, payer_user, payee_alias, amount_minor,
  status, switch_ref, payer_bank_ref, payee_bank_ref, failure_code, created_at)
wallet_ledger: double-entry accounts per user + escrow/settlement accounts
limits(user/bank tier, per_txn_cap, daily_cap, velocity counters in Redis)
```

PIN never touches our servers in plaintext: collected by certified SDK/keypad, encrypted to bank/switch keys (PIN block), we forward opaque blob.

## Architecture

```text
App --(TLS, device binding)--> PSP API: auth, limits, fraud checks, create txn (idempotent)
  -> switch client: resolve alias, route debit to payer bank (PIN block forwarded)
  -> payer bank debits -> switch -> payee bank credits -> final status
  -> notifications (push/SMS) to payer & payee; history/ledger updates
Status enquiry + reconciliation jobs resolve pending/unknown transactions
Wallet path: ledger debit/credit internal; load/withdraw via bank rails + escrow recon
```

Transaction state machine: initiated → auth_pending → debit_pending → credit_pending → success/failed/reversed; every transition persisted before external call (write-ahead intent) so crashes recover by enquiry, not guesswork.

## Diagram

```text
[Payer app] --alias/QR + idempotency key--> [PSP API: auth, limits, fraud]
     | encrypted PIN block (never plaintext)        | write-ahead txn state
     v                                              v
[Certified PIN SDK] -----------------------> [Switch client]
                                                    | resolve VPA alias
                                                    v
                              [Payer bank: debit] -> [Switch] -> [Payee bank]
                                                    |                    |
     [Push/SMS both parties] <---- final status ----+---- credit --------+
[Timeout?] -> [Status enquiry by original ref] -> success / auto-reversal
              (never blind re-debit)
[Wallet path] -> [Double-entry ledger] <-> [Escrow float, daily recon]
```

## Deep dives

**Ambiguity and exactly-once money movement.** Network timeout after debit request: outcome unknown. Rule: never re-debit; run status enquiry with switch/bank using original reference until definitive success/failure; auto-reversal if debit succeeded but credit failed beyond window. Idempotency key from app (per payment intent) dedupes double-tap/retry. User UX shows "processing — do not pay again" with proactive final notification; support tooling sees full hop timeline.

**Fraud and risk.** Account takeover (SIM swap, device change → cooling period/lower limits), social-engineering scams (collect-request fraud: user tricked into approving debit — clear UI distinguishing pay vs collect, warnings for first-time payee/large amount), mule accounts (velocity, fan-in/fan-out patterns), QR tampering (signed QR payloads, payee name confirmation from directory before PIN). Risk engine scores pre-debit; step-up or hold for review within regulatory timelines.

**Limits and compliance.** KYC tiers drive wallet/payment limits; per-bank/per-user velocity caps in Redis counters checked atomically; sanctions/AML screening, transaction monitoring, suspicious-transaction reporting pipelines. Data localisation and audit retention per regulator. Escrow reconciliation for wallet float daily; breaks halt wallet loads until resolved.

**Availability engineering.** Bank/switch degradation is routine: per-bank circuit breakers and success-rate dashboards, queue-and-inform vs fail-fast by failure type, status-enquiry capacity reserved during incidents (enquiry storms exceed payment volume). Multi-region active-passive for transaction core (strong consistency over availability for debit path), active-active for read/history.

**Merchant payments.** Static QR (alias only) vs dynamic QR (amount+order id signed); merchant confirmation via webhook + soundbox/push; settlement reports, refunds to source, dispute chargeback-like flow per scheme rules. Offline/low-connectivity: deferred payment intents with clear risk caps, or USSD channel where market requires.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Bank-rail instant (UPI-style, chosen) | Interoperability, no float, instant settlement | Bank/switch dependence, scheme rules |
| Closed wallet only | Full control, offline ledger speed | Acceptance limited, float regulation |
| Card rails | Global acceptance, credit | Cost, settlement delay, chargebacks |
| Account-to-account via aggregator | Faster launch | Margin, control, incident visibility |

## Scaling and failure handling

Stateless API scales; transaction DB sharded by user with strong consistency per transaction. Switch outage: payments fail fast with clear messaging, collect requests queue, no debit attempts blind. Payer bank slow: timeouts + enquiry, success-rate routing advice to user (try another account). Fraud attack wave: tighten velocity limits, step-up auth, temporary payee-category blocks. Reconciliation breaks (debit without credit): auto-reversal SLA, ops alerts, customer proactive refund.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| API compute | EKS/ECS in-region | GKE/Cloud Run in-region | AKS/Container Apps in-region |
| Transaction DB | Aurora PostgreSQL | AlloyDB/Spanner | Azure SQL |
| Limits/cache | ElastiCache Redis | Memorystore | Azure Managed Redis |
| Events/notifications | MSK + SNS | Pub/Sub + FCM | Event Hubs + Notification Hubs |
| Keys/HSM | CloudHSM/KMS | Cloud HSM/KMS | Managed HSM/Key Vault |

Note: data-residency rules may dictate in-country regions and certified HSMs for PIN/key material.

Scheme check: NPCI describes UPI participants as payer/payee PSPs and remitter/beneficiary banks around a virtual address, matching the alias flow above (NPCI, https://www.npci.org.in/product/upi); scheme limits and dispute timelines change by circular, so verify current NPCI rules before launch.

## Traps

- Blind retry of debit after timeout → double debit.
- PIN handled by app servers instead of certified encrypted block.
- Collect request UX indistinguishable from receiving money.
- No status-enquiry path; users told to "wait and check bank".
- Wallet float not reconciled daily against escrow.
- Limits checked non-atomically under concurrency.

## Follow-ups, with answers

**Refund to source?** New credit transaction referencing original, scheme timelines, status visible; partial refunds for merchants.

**International remittance extension?** FX quote lock, correspondent/partner payout, compliance screening both ends; latency expectations reset honestly.

**Recurring payments/mandates?** Mandate registration with payer auth, pre-debit notification, revocation; execution as scheduled debit with retries per scheme.

**Feature-phone channel?** USSD/IVR front-end to same transaction core, session security and limits adjusted.

**Success-rate optimisation?** Per-bank routing/health, retry only on safe failure codes, user guidance to alternate account, bank-wise decline analytics shared with partners.

## Deep dive — sensitivity, failure drills and operating plan

### What changes at three and ten times the payment volume

The baseline is 50M payments a day, 580/s on average, 5,000/s at peak, and roughly 25k API requests/s once status checks and retries are included. Tripling volume gives 150M payments, about 1,740/s average and 15,000/s peak; the API tier must then absorb near 75k requests/s, while retained state rises from 100 GB/day to 300 GB/day. At ten times, the figures become 500M payments, 5,800/s average, 50,000/s peak, roughly 250k API requests/s, and about 1 TB/day before indexes and backups. Our stateless PSP tier is the easy part. The first hard wall is not CPU but the slowest payer banks: if their debit latency doubles under load, more transactions sit in `debit_pending`, users poll, support contacts rise, and enquiry traffic grows faster than payment traffic.

Let $m$ be the enquiry-and-retry multiplier. Peak API demand is approximately

$$
Q_{\text{api}} \approx m \times Q_{\text{payments}}, \qquad 3 \le m \le 5 \text{ normally, higher in incidents.}
$$

At 10x with $m=5$, that is the 250k/s above; if a major bank timeout pushes $m$ to 8, demand reaches 400k/s even though genuine payments remain 50k/s. Cost sensitivity follows the same split: compute and storage scale near-linearly, but SMS fallback, manual dispute handling, and auto-reversal operations scale with the ambiguous-transaction rate. A rise from 0.2% to 1% ambiguous at 500M/day means 5M cases a day needing automated resolution, so enquiry automation is a cost control, not merely a user-experience feature. Wallet float is another non-linear constraint: balances, escrow funding, and daily reconciliation breaks grow with stored value, while a break that is tolerable to investigate at small float can force wallet loads to stop at large float.

### Drill: a large payer bank starts timing out after debit

Simulate one bank representing 25% of peak volume returning timeouts on 30% of debit calls for 20 minutes, with some debits actually succeeding. Detection should page when that bank's technical success rate falls below 97% for five minutes, `debit_pending` older than 60 seconds exceeds 2% of its transactions, status-enquiry p95 exceeds 2 seconds, or duplicate-debit reports are non-zero. The incident lead opens that bank's circuit breaker for new attempts only where scheme rules permit fail-fast messaging, reserves enquiry capacity by shedding history and collect-request traffic, and instructs the app to show processing rather than retry. Every ambiguous transaction is enquired by original reference; confirmed debit without credit enters auto-reversal with a visible deadline. Rollback here means disabling any newly deployed routing or timeout change, restoring the previous per-bank timeout profile, and pausing a release train touching the state machine. The drill passes only if no synthetic payment is debited twice, 99% of ambiguous cases reach a terminal state inside the promised window, and enquiry traffic does not starve new payments from healthy banks.

### Rollout, ownership and stop rules

Ship state-machine or routing changes behind a flag to internal accounts, then 1% of aliases, then one low-volume bank, and only then by bank cohorts; never change timeout, retry, and reversal logic in the same release. The PSP engineering owner controls flags and dashboards, risk owns velocity and collect-request warnings, compliance owns escrow and reporting checks, bank-partnerships owns escalation paths, and support owns user messaging for pending payments. Promote a cohort after a full peak window with technical success at least 99%, p95 completion under 5 seconds excluding bank declines, ambiguous transactions below 0.2%, and reconciliation breaks at zero. Abort and roll back on any confirmed double debit, a success-rate fall greater than 0.5 percentage points against the control cohort, reversal backlog ageing beyond its SLA, or an escrow break; those are money-safety signals, not metrics to average away.

One more sensitivity deserves a number: collect requests are cheap to create but expensive when abused, so cap outstanding collects per payee and expire them aggressively. If collect volume triples while payment volume is flat, fraud-review and user-warning traffic can still overwhelm support; treat collect creation as its own rate-limited product surface with separate success and complaint metrics.

### Sources

- [NPCI, About UPI](https://www.npci.org.in/product/upi/about-upi)
- [Reserve Bank of India, Master Directions on Prepaid Payment Instruments](https://rbi.org.in/scripts/FS_Notification.aspx?Id=12156)

## Rubric and closing

Rubric: requirements/latency budget (15), capacity/ambiguity maths (15), state machine + enquiry/reversal (30), fraud/limits/compliance (20), wallet float/reconciliation (10), failure handling (10).

Closing: "Every payment is a persisted state machine with an idempotency key; intent is written before any external hop, PIN blocks stay encrypted end to end, and timeouts resolve by status enquiry and auto-reversal — never by re-debiting. Alias resolution, per-bank circuit breakers and success-rate monitoring handle the reality that banks and switches degrade, while velocity limits, collect-request warnings and signed QRs fight fraud. Wallet money, where offered, sits in reconciled escrow behind a double-entry ledger."
