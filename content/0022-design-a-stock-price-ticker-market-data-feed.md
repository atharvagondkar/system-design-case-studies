---
title: Design a Stock Price Ticker / Market Data Feed
group: Core System Design
order: 22
---
# Design a Stock Price Ticker / Market Data Feed

> All scale figures are hypothetical teaching numbers.

## Requirements

Ingest exchange feeds (trades, quotes/order book updates) for ~50k symbols, normalise, and distribute to clients: watchlists (10–100 symbols/user), charts (OHLC candles 1m–1d), last-traded price, bid/ask, day change. Latency tiers: retail delayed/real-time (sub-second), not HFT colocation. Correctness: sequence gaps detected and recovered, corporate actions/splits adjusted in historical data, market hours/halts handled. Out of scope: order placement, matching engine.

Targets: exchange-tick-to-client p95 < 500 ms, no silent gaps (client knows if stale), 10M concurrent subscribers, historical candle query p95 < 200 ms.

## Capacity estimation, step by step

Assume consolidated feed 5M messages/s at peak (all symbols, options would multiply this), average 100 B normalised → 500 MB/s ingest. Most symbols are quiet; top 100 symbols generate majority of ticks. Clients: 10M concurrent, each watching 20 symbols; if every tick for watched symbols were pushed, a hot symbol ticking 1,000/s × 5M watchers = 5B deliveries/s — impossible and pointless for human eyes. Conflation is the core design: per client, per symbol, send latest value at most every 250 ms–1 s. Then deliveries = 10M clients × 20 symbols × 1/s worst case = 200M/s still high; realistic active watchlist symbols changing each second maybe 20% → 40M updates/s × 100 B = 4 GB/s egress. Feasible across a gateway fleet + CDN-like distribution tree, with binary delta encoding shrinking payloads.

Storage: raw ticks 5M/s × 100 B = 500 MB/s = 43 TB/day — retain raw days/weeks in object storage, candles forever: 50k symbols × 390 minutes/day × ~50 B = ~1 GB/day for 1m candles. Order book depth for top symbols: maintain in memory, snapshot periodically, do not persist every update long-term.

## API and data model

```text
WS subscribe {symbols:[...], fields:[ltp,bid,ask,change]} -> snapshot then deltas
WS push {symbol, seq, ltp, bid, ask, ts_exchange, ts_server}
REST GET /v1/candles?symbol&interval=1m&from&to
REST GET /v1/quote?symbol (snapshot, cacheable 1s)
```

```text
Tick: {symbol, exchange_ts, seq (per symbol/feed), price, qty, type: trade|quote}
Quote state (in-memory): symbol -> ltp, bid/ask + sizes, open/high/low, prev_close, volume
Candle: {symbol, interval, bucket_start, o,h,l,c, volume, vwap}
Reference data: symbols, listing exchange, tick size, lot, corporate actions, trading calendar
```

Sequence numbers per feed channel detect gaps; exchange timestamp vs receive timestamp both carried so clients can judge staleness.

## Architecture

```text
Exchange feeds (FIX/ITCH-like, multicast/TCP) -> feed handlers (per exchange, A/B lines)
  -> normalisation + gap detection/recovery -> conflation/distribution tier
  -> gateway fleet (WS) -> clients (snapshot on subscribe, then deltas)
  -> stream processor -> candles/aggregates -> time-series store
  -> raw tick archive (object storage)
Reference data service: symbols, calendars, corporate actions -> all tiers
```

Feed handlers are exchange-specific and colocated/near exchange where licensing/latency requires; everything downstream speaks one normalised model. A/B feed arbitration: consume both lines, take first copy, dedupe by sequence.

## Diagram

```text
[Exchange A/B lines] -> [Feed handlers: FIX/ITCH-like, seq check]
                              | gap -> retransmit/snapshot recovery
                              v
                    [Normaliser + bad-tick filter]
                       |                    |
                       v                    v
            [Latest-quote state]    [Stream processor -> 1s/1m candles]
            [Order-book builders]   [Raw ticks -> object archive]
                       |
            [Distribution: aggregated interest]
                       | conflate <=4 Hz/watchlist symbol
                       v
            [WS/SSE gateways] --snapshot, then deltas--> [10M clients]
[Reference data: halts, splits, entitlements] -----> [all tiers]
```

## Deep dives

**Conflation and fan-out.** Distribution tier maintains latest quote per symbol; gateways pull/subscribe to symbols their clients watch (aggregated interest, as in pub/sub case) and conflate per client at 4 Hz max for watchlist, faster (10–20 Hz) for an open chart/depth view of one symbol. Snapshot-then-delta with per-symbol seq; client detecting gap requests resnapshot. Delta encoding: send changed fields, price as integer ticks.

**Order book.** For depth views, maintain book per symbol from incremental updates (price levels), snapshot on subscribe, diffs after; book building is CPU-heavy for hot symbols — dedicated book-builder processes per symbol shard, output conflated depth (top 5/20 levels) rather than every level change. Crossed/locked book and halt states flagged explicitly.

**Candles and aggregation.** Stream processor buckets trades by exchange timestamp into 1s/1m candles; late/out-of-order ticks within grace update current candle, beyond grace go to correction path for historical store. VWAP, day OHLC from trade stream; adjusted historical series apply split/dividend factors at query time from corporate-actions table (store raw + factors, never rewrite history destructively).

**Market states and reference data.** Pre-open, open, halt, close, after-hours per exchange calendar incl. holidays/half-days; symbol lifecycle (IPO, delisting, ticker change) versioned. Clients display state from server, not local clock. Price bands/circuit breakers shown; stale-data banner when feed heartbeat lost — never present frozen prices as live.

**Licensing and entitlements.** Exchange data is licensed: real-time vs delayed (15 min) per user entitlement, per-exchange agreements, display vs non-display use, audit reporting of subscriber counts. Entitlement check at subscribe; delayed users get conflated delayed stream from same pipeline with timestamp honesty.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Direct exchange feeds (chosen at scale) | Latency, control, cost at volume | Feed-handler burden per exchange, licensing ops |
| Vendor aggregator (LSEG/Bloomberg-class) | Coverage, normalised, fast start | Cost, latency, dependence |
| Polling REST quotes | Tiny scale, delayed OK | Bandwidth, staleness, no depth |

## Scaling and failure handling

Feed handler failure: A/B line failover, gap-fill from exchange retransmission or snapshot recovery; downstream marks symbols stale until recovered. Gateway fleet scales by connections; hot symbol interest aggregated so distribution tier sends one copy per gateway. Market open spike: pre-scale before bell, connection admission with jitter, snapshot cache for popular symbols. Stream processor lag: candles delayed, live quotes unaffected (separate paths). Bad tick filtering: price sanity bands vs reference/last, quarantine outliers pending confirmation — one erroneous print must not trigger client alerts portfolio-wide.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Feed handlers/gateways | EC2/EKS near region, NLB | Compute Engine/GKE | VMs/AKS |
| Stream processing | MSK + Flink | Pub/Sub + Dataflow | Event Hubs + Stream Analytics |
| Candle store | Timestream for InfluxDB/DynamoDB + S3 | Bigtable + Cloud Storage | Cosmos DB + Blob |
| Quote state/cache | ElastiCache Redis | Memorystore | Azure Managed Redis |
| Historical query | Athena/Redshift | BigQuery | Synapse/Data Explorer |

Service check: AWS closed Amazon Timestream for LiveAnalytics to new customers on 20 June 2025 and points new workloads to Timestream for InfluxDB (AWS docs, https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html); Nasdaq's TotalView-ITCH 5.0 specification is at http://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHSpecification_5.0.pdf.

## Traps

- Pushing every tick to every watcher (fan-out explosion).
- No sequence/gap detection: silently wrong prices.
- Client clock deciding market open/closed.
- Storing adjusted prices destructively; corporate action errors unfixable.
- Ignoring data licensing/entitlements in design.
- Frozen feed displayed as live.

## Follow-ups, with answers

**Price alerts?** Server-side alert engine on tick stream (crossing thresholds with hysteresis), push notification; not client polling.

**Options chain (100k contracts)?** Subscribe by underlying, conflate harder, Greeks computed in stream; snapshot pagination for chain view.

**Historical replay for backtesting?** Raw tick archive + candle store with point-in-time reference data; survivorship-bias warning in API docs.

**Multi-exchange same symbol?** Consolidated quote: best bid/ask across venues (NBBO-style), per-venue breakdown on demand, venue seq spaces separate.

**WebSocket vs SSE?** WS for bidirectional subscribe changes; SSE simpler for one-way watchlists and plays well with HTTP infra — support both at gateway.

## Deep dive — sensitivity, failure drills and operating plan

### Two different growth axes

Tick volume and audience size stress different tiers, so separate them. The feed baseline is $5$M messages/s at $100\,\mathrm{B}$, or $500\,\mathrm{MB/s}$ and about $43\,\mathrm{TB/day}$ raw. Tripling market activity gives $15$M messages/s, $1.5\,\mathrm{GB/s}$ and $129\,\mathrm{TB/day}$; a tenfold options-style expansion gives $50$M/s, $5\,\mathrm{GB/s}$ and $432\,\mathrm{TB/day}$ before replication. Candle storage barely notices if the symbol count stays at $50$k: roughly $1\,\mathrm{GB/day}$ for one-minute bars either way, because buckets are time-shaped rather than tick-shaped. Subscriber growth is harsher. The realistic conflated load is $40$M updates/s and $4\,\mathrm{GB/s}$ egress for $10$M clients; at $30$M clients that becomes $120$M updates/s and $12\,\mathrm{GB/s}$, and at $100$M clients $400$M updates/s and $40\,\mathrm{GB/s}$:

$$E \approx N_{\text{clients}}\times 20\ \text{symbols}\times 0.2\ \text{active}\times 100\,\mathrm{B/s}$$

The gateway fleet and its network interfaces break before candle storage, followed by order-book builders for the hottest symbols. The escape valves are longer conflation intervals for watchlists ($250\,\mathrm{ms}$ toward $1\,\mathrm{s}$), binary delta encoding, aggregated interest so each gateway receives one copy per symbol, and reserving $10$–$20\,\mathrm{Hz}$ updates for a single open chart. If tick rate and audience both grow tenfold, do not multiply naively: conflation caps per-client rate, so egress follows audience, while feed-handler CPU follows ticks.

### Drill: A-line gap at market open

Rehearse losing one exchange line at the opening bell, when snapshot demand and tick bursts coincide. Detection is sequence-based, not vibes: any per-channel gap, heartbeat age above $2$ seconds, symbols marked stale exceeding $0.1\%$ of the universe, tick-to-client p95 beyond $500\,\mathrm{ms}$, or crossed books appearing on liquid names. Market-data on-call arbitrates to the B line, requests retransmission or snapshot recovery for missing ranges, and downstream marks affected symbols stale rather than freezing last prices as if live. Gateways degrade by widening watchlist conflation to $1\,\mathrm{s}$, pausing depth diffs while keeping last-traded price and best bid/ask, and shedding delayed-tier clients first. Rollback to normal conflation happens only after sequence continuity is proven for five minutes and candle corrections for the gap window are published; abort recovery and keep the stale banner if the exchange snapshot disagrees with rebuilt books on top symbols.

### Rollout and ownership

Bring a new exchange or asset class up in shadow: feed handlers consume live data, normalise and build books, but no client sees it until gap recovery and corporate-action handling pass a full trading week including a halt or expiry day. Market-data engineering owns handlers and conflation, compliance owns licensing and entitlement reporting, client platform owns stale-state display, and SRE owns pre-open capacity. Success means p95 tick-to-client under $500\,\mathrm{ms}$, zero silent gaps in audit logs, candle query p95 under $200\,\mathrm{ms}$ and entitlement errors at zero. Abort client exposure if delayed users can receive real-time fields, if stale banners fail to appear in drill, or if snapshot recovery exceeds the exchange's retransmission window.

Options and corporate actions are the two expansions that break tidy assumptions. An options chain can hold $100$k contracts for one underlying, each ticking rarely but subscribing in bulk when a user opens the chain view; snapshot pagination and underlying-level conflation matter more there than raw tick rate, and Greeks computed in-stream add CPU per quote update. A stock split is a correctness event disguised as reference data: intraday prices, previous close, candle history and alert thresholds must all adjust consistently at the effective moment, or clients see a $90\%$ crash that never happened. Alerting adds a different load shape again — millions of resting price thresholds evaluated against every tick of hot symbols — which belongs in a dedicated engine indexed by symbol and threshold, not in gateway code. Licensing audits close the loop: subscriber counts per exchange, real-time versus delayed entitlements and display versus non-display use must be reconstructable from logs months later, so entitlement decisions should be recorded with the same care as the ticks themselves.

### Sources

- [Nasdaq TotalView-ITCH 5.0 specification](http://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHSpecification_5.0.pdf)
- [Amazon Timestream for LiveAnalytics availability change](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html)

## Rubric and closing

Rubric: requirements/latency tiers (15), tick/fan-out/conflation maths (30), feed handling/gap recovery (20), candles/reference data (15), entitlements/staleness honesty (10), failure handling (10).

Closing: "Exchange feeds are normalised once, gap-checked by sequence, and held as latest-quote state; gateways subscribe by aggregated client interest and conflate to human speed — four updates a second per symbol — because pushing every tick to ten million watchers is bandwidth suicide. Candles aggregate in a separate stream path, raw ticks archive for audit and replay, corporate actions adjust history at query time, and entitlements decide real-time versus delayed. If a feed stalls, clients see a stale banner, never frozen prices dressed as live."
