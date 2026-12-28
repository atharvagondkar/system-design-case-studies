---
title: Design Real-Time Fraud Detection (Payments)
group: Core System Design
order: 34
---
# Design Real-Time Fraud Detection (Payments)

> Hypothetical teaching numbers for case 34; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design synchronous fraud scoring for card/UPI-style payments: every transaction gets allow, challenge (step-up auth), or block before authorisation completes. Objective: catch fraud at a false-positive rate the business can afford, inside a 100 ms p99 scoring budget, with auditable reasons for every decline. Constraints: labels arrive weeks later as chargebacks; attackers adapt within days; a blocked good customer costs more than the transaction; rules must be deployable in minutes during an attack.

## Clarifying questions, with assumed answers

- Volume and value distribution? Assume 20M transactions/day, median value $25, 99th percentile $800.
- Current fraud and decline rates? Assume fraud 8 bps of value, good-customer decline rate 0.4% today.
- Who bears fraud loss, issuer or merchant? Assume issuer; liability shift for authenticated transactions.
- Latency budget inside authorisation? 100 ms p99 for scoring, hard timeout means fail-open or fail-closed by segment.

## Capacity maths

```text
Throughput: 20M/day = 231/s avg, peak factor 6x -> ~1,400/s, design for 5,000/s
Value at risk: 20M x $40 avg = $800M/day; fraud at 8 bps = $640k/day loss
False positives: blocking 0.1% of good txns = 20k/day; at $40 margin-weighted
                 cost ~$6 per insulted txn -> $120k/day, comparable to fraud caught
Feature lookups per txn: ~40 (velocity counters, device, account, merchant)
  5,000/s x 40 = 200k reads/s -> in-memory store, pipelined, no cross-region hop
Velocity windows: counts/sums for 1m/10m/1h/24h per card, device, IP, merchant
```

The economics set the threshold: block only when P(fraud) x amount exceeds insult cost plus review cost. For a $25 transaction with $6 insult cost, blocking needs P(fraud) above roughly 20%; for $800, above 1%. One global threshold is therefore wrong.

## API and schema

```text
POST /v1/score  {txn_id, account_id, amount, currency, merchant_id, device_id,
                 ip, channel, auth_method} 
             -> {decision: allow|challenge|block, score, reason_codes[], model_version, latency_ms}
POST /v1/outcomes {txn_id, label: fraud|good, label_source, ts}   -- delayed labels
POST /v1/rules    {rule_id, expression, action, expires_at}       -- emergency rules
```

```sql
transactions(txn_id, account_id, amount_minor, merchant_id, device_id, ts, decision, score)
features_snapshot(txn_id, feature_vector_hash, model_version)  -- replay/audit
labels(txn_id, label, source, labelled_at)
velocity(entity_type, entity_id, window, count, sum_minor, updated_at) -- in-memory store
```

Storing the feature snapshot hash plus model version makes every decline reproducible for disputes and regulator queries.

## Diagram

```text
Payment -> gateway -> scoring svc (same region as authorisation)
  -> rules (hard blocks) -> ML score -> policy (score x amount)
  -> allow / step-up challenge / block
Feature store (in-memory velocity counters) <- async txn stream
Decisions -> Kafka -> labels, case review, model retraining
```

## Architecture

Synchronous path: API gateway to scoring service in the same region as authorisation. Feature assembly reads precomputed velocity counters and entity profiles from an in-memory store (Redis-class), updated asynchronously from the transaction stream so reads never wait on writes. A rules engine runs first for hard blocks (sanctioned merchant, confirmed stolen card, impossible velocity) because rules are explainable and instantly deployable; the ML model (gradient-boosted trees or a small neural net over tabular plus embedding features) scores the remainder; a policy layer converts score plus amount plus segment into allow/challenge/block using the expected-value threshold above. Step-up challenge (OTP/biometric) is the pressure valve: it converts would-be false positives into authenticated good transactions and shifts liability.

Asynchronous path: every transaction and decision is published to a stream; stream processors update velocity counters, device-account graphs, and merchant risk stats within seconds. Labels join later; training uses matured labels only (for example transactions at least 45 days old) with sample weights correcting for the fact that blocked transactions never reveal whether they were fraud — the selective-labels problem. Champion/challenger models shadow-score live traffic before promotion. Attack response: analysts push emergency rules through the rules API with expiry; rule hit rates are monitored so a bad rule auto-disables if it blocks above a set rate.

Device intelligence (fingerprint, emulator detection, IP reputation) is bought or built as features, never as a sole blocker. Graph features — how many accounts share this device, how new is this payee — catch mule networks that per-transaction features miss.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Rules + ML + policy layer (recommended) | Attack response speed and auditability matter | Team too small to maintain both |
| ML only | Stable fraud patterns, huge labelled data | Novel attack: no instant lever, weak explanations |
| Vendor score only | Launch, low volume, no data team | Unit cost at 20M/day, no control of thresholds or data |

## Scaling and failure handling

Scoring is stateless; scale horizontally per region, keep feature store sharded by account_id with replicas. Timeout policy is segmented: low-value trusted accounts fail open (fraud loss bounded), high-value or new accounts fail to challenge. Feature store outage degrades to rules plus amount-based policy, and the degradation is alarmed, not silent. Peak events (sale days) are load-tested at 3x forecast; velocity counters use approximate counting with TTLs so memory stays bounded.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Scoring service | EKS / Lambda (careful cold starts) | GKE / Cloud Run | AKS / Container Apps |
| Feature store | ElastiCache + DynamoDB | Memorystore + Bigtable | Azure Managed Redis + Cosmos DB |
| Stream | MSK / Kinesis | Pub/Sub + Dataflow | Event Hubs |
| Model training | SageMaker | Agent Platform (formerly Vertex AI) | Azure ML |

Keep scoring in-region with authorisation; a cross-cloud hop spends the whole 100 ms budget on network.

## Traps

- One global score threshold regardless of amount; the maths above shows why that insults small-transaction customers.
- Training on immature labels, so recent fraud looks like good traffic.
- Ignoring selective labels: blocked transactions have no outcome, so naive training learns its own blocks were right.
- Failing closed on timeout for everyone during an outage, turning a fraud-system incident into a payments outage.
- Rules with no expiry or hit-rate alarm; yesterday's attack rule becomes today's false-positive source.

## Follow-ups, with answers

**Fraud rate doubles overnight. First moves?** Segment by merchant, device, BIN range, and geography to find the attack shape; push a narrow emergency rule; lower challenge threshold for the affected segment only; check whether a data pipeline broke before assuming attackers.

**How do you measure model quality with 45-day label delay?** Proxy labels (challenge failure, analyst-confirmed, issuer alerts) for daily monitoring, matured chargebacks for final judgement; track score distribution drift and approval rate as leading indicators.

**A merchant complains declines spiked.** Pull reason codes and feature snapshots for their transactions, compare score distribution before/after, check for a bad rule or a merchant-category change; offer challenge instead of block for their segment while investigating.

**Attackers test cards with $1 transactions.** Velocity rules on device/IP/card across merchants, amount-pattern features, and challenge on card-testing signatures; the $1 probes are cheap labels if you log them.

## Deep dive — sensitivity, failure drills and operating plan

### Economics first, then throughput

At $20\text{M}$ transactions/day and an average value of USD 40, daily value is about USD 800M. Fraud at 8 basis points costs roughly USD 640k/day. Blocking 0.1% of good transactions insults 20k customers a day; at an assumed USD 6 margin-weighted cost each, that is about USD 120k/day, already comparable to a large share of fraud caught. Triple volume to 60M/day and the same rates imply USD 2.4B value, USD 1.92M/day fraud, and 60k false blocks costing about USD 360k/day. At ten times, 200M transactions/day carry USD 8B value, USD 6.4M/day fraud at unchanged basis points, and 200k false blocks costing about USD 1.2M/day. Throughput rises from a 5,000/s design point to 15,000/s at 3x and 50,000/s at 10x; with about 40 feature lookups per transaction, feature reads grow from 200k/s to 600k/s and then 2M/s.

The decision rule explains why threshold policy matters more than raw model size:

$$
\text{block if } P(\text{fraud}) \times \text{amount} > \text{insult cost} + \text{review cost}.
$$

With a USD 6 insult cost, a USD 25 transaction needs fraud probability above roughly 24% before blocking beats allowing, while an USD 800 transaction crosses near 0.75%. What breaks first at 3x is not the scoring service, which is stateless, but hot velocity entities during card-testing attacks and the human review queue behind challenges. At 10x, label joining, feature backfills, and analyst capacity become the constraint; a model retrained on immature or selectively labelled data can look better while approving more fraud. Attackers also adapt to volume: more traffic gives them more cover, so fraud basis points should be treated as an outcome to defend, not a constant.

### Drill: velocity counters go stale during a card-testing wave

Freeze velocity-counter updates for ten minutes while replaying USD 1 probes across many merchants, devices, and IP addresses. Detection combines feature-store freshness age, scoring p99 against the 100 ms budget, timeout rate, challenge rate, approval-rate movement by merchant and BIN range, score-distribution drift, and emergency-rule hit rate. The response is segmented: low-value trusted accounts may fail open within strict caps, new or high-value accounts fail to challenge, and analysts push a narrow rule on the probe signature with an expiry time. If the rule blocks above its pre-set rate, it auto-disables and pages its owner. Rollback means restoring the previous model and policy bundle and removing emergency rules whose attack window has passed. Degradation must be alarmed, never silent: dashboards should show that decisions are being made without fresh velocity features. The drill passes if probe detection recovers, good-customer decline rate stays within its guardrail, and no segment is failed closed merely because scoring is unhealthy.

### Rollout of a new model or policy

Shadow-score live traffic first, compare score distributions and would-be decisions, then enable challenge-only mode for a small merchant or BIN segment before any new blocking. Fraud data science owns model quality and label maturity, payments engineering owns latency and timeout policy, risk operations owns rules and review capacity, and compliance owns reason codes and audit replay. Promote when approval rate, challenge pass rate, proxy fraud signals, and p99 latency stay inside pre-agreed bands for a full peak cycle. Abort if good-customer declines rise more than the approved tolerance, a rule's hit rate spikes without matching attack evidence, feature freshness breaches its SLO, or reason codes cannot reproduce sampled decisions. Final judgement waits for matured chargebacks; daily promotion decisions use proxies, but they should be labelled as proxies in the launch review.

Challenge capacity deserves the same arithmetic as blocking. If step-up challenges rise from 2% to 6% of transactions during an attack, that is 1.2M challenges a day at baseline volume and 12M at 10x, with OTP cost, abandonment, and support contacts attached. Monitor challenge pass rate by segment so the pressure valve does not quietly become a decline path for legitimate customers.

### Sources

- [Stripe Radar documentation](https://docs.stripe.com/radar)
- [Stripe, Fraud prevention rules](https://docs.stripe.com/radar/rules)

## Rubric

Expected-value thresholding 25; latency and feature architecture 25; label delay and selective labels 20; rules/ML/policy separation 15; failure policy by segment 15.

## 60-90 second closing

"Score synchronously inside authorisation: hard rules first for instant attack response, an ML model over in-memory velocity and graph features, then a policy layer that blocks only when probability times amount beats the cost of insulting a good customer — so thresholds vary by amount, and step-up challenge absorbs the uncertain middle. At a hypothetical 5,000 transactions per second peak, features must be precomputed and in-region to hold 100 ms p99. Training respects 45-day label maturity and selective labels, or the model quietly learns to agree with itself."
