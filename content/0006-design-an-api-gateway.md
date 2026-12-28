---
title: Design an API Gateway
group: Core System Design
order: 6
---
# Design an API Gateway

> All scale figures are hypothetical teaching numbers, stated so the arithmetic can be checked.

## Requirements

Single entry point for ~200 backend services: routing by path/host, TLS termination, authentication (API keys, OAuth JWT validation), per-client rate limiting and quotas, request/response transformation (header injection, version routing), retries/timeouts/circuit breaking per upstream, and unified access logging/metrics/tracing. Developers self-serve route config via Git; changes roll out in under a minute without dropping connections.

Non-functional: added latency p99 < 10 ms (target < 5 ms), 99.99% availability — the gateway is on every request's path, so its failure is total failure. It must not become a monolith where one team's plugin breaks everyone: config is declarative, plugins are sandboxed and budgeted.

## Capacity estimation, step by step

Assume 100,000 requests/s peak across all services, average request 2 KB, response 10 KB. Bandwidth through the gateway: 100k × 12 KB = 1.2 GB/s ≈ 10 Gbps — this sizes NICs and load-balancer capacity, and argues for multiple gateway nodes across AZs rather than one big box.

Connection maths matters as much as requests: 2M concurrent client connections (mobile apps with keep-alive) across 8 nodes = 250k sockets/node — file-descriptor limits, ephemeral ports to upstreams, and memory per connection (~10–50 KB buffers) must be tuned; 250k × 30 KB = 7.5 GB just for connection state. Logging: 100k req/s × 500 B access log = 50 MB/s = 4.3 TB/day — sample or aggregate; shipping every log line synchronously would cost more than the proxying.

Config size: 200 services × routes/policies ≈ a few MB — trivially held in memory on every node, pushed via xDS-style streaming from a control plane.

## API and data model

```yaml
route: {host: api.example.com, path: /v1/orders/*, upstream: orders-svc,
        auth: oauth2, scopes: [orders:read], rate_limit: {per_key: 1000/min},
        timeout_ms: 3000, retries: 2, circuit_breaker: {error_pct: 50, window: 30s}}
```

```text
Control plane DB: services, routes, consumers(api keys), policies, config versions
Data plane memory: compiled routing table (trie by host+path), JWKS cache,
                   rate-limit counters (local + Redis for strict quotas)
```

Admin API is GitOps-first: config in Git, CI validates (schema, conflicting routes, missing auth on non-public routes), control plane compiles and pushes versioned config; data plane acknowledges version, enabling canary config rollout to one node/AZ first.

## Diagram

```text
Clients -> anycast/LB -> gateway nodes (per AZ)
  pipeline: TLS -> route -> authN/Z -> rate limit -> transform
         -> upstream pool (health, retry, circuit-break) -> response
Control plane --xDS config push--> gateway nodes (not in req path)
Redis: shared counters/key cache;  logs/traces -> async pipeline
```

## Architecture

```text
Clients --> DNS/anycast --> L4/L7 load balancer --> gateway nodes (per AZ)
   gateway node pipeline: TLS -> route match -> authN/Z -> rate limit
                          -> transform -> upstream pool (LB, health checks)
                          -> retry/circuit-break -> response, access log (async)
Control plane --xDS push--> gateway nodes;  config from Git via CI
Redis cluster: shared rate-limit/quota counters, API-key cache
Observability: metrics + traces (W3C traceparent) + sampled logs --> pipeline
```

The data plane is stateless except caches and local counters; any node can serve any request, which is what makes AZ evacuation and rolling upgrades boring. The control plane is deliberately not in the request path: if it dies, gateways keep serving last-known config indefinitely.

## Deep dives

**Auth at the edge.** Validate JWTs locally: cache the issuer's JWKS, verify signature/expiry/scopes in-process (~50–100 µs), no per-request call to the auth service. API keys: hash lookup in local cache backed by Redis/DB, with negative caching and fast revocation via pub/sub invalidation (revocation SLA, e.g. < 60 s, stated explicitly). mTLS for partner/B2B traffic.

**Routing and versioning.** Host+path trie lookup is O(path segments). Version routing by path (`/v1/`, `/v2/`) or header with weighted splits for canaries (1% → new version, auto-rollback on error-rate breach). Header-based versioning is cleaner URLs but harder to cache/debug; path versioning is what I would default to for a public API.

**Resilience per upstream.** Timeouts budgeted end-to-end (client deadline propagated; gateway timeout < client timeout, upstream timeout < gateway). Retries only on idempotent methods or with idempotency keys, max 2, with jitter and a retry budget (retries ≤ 10% of requests) so a failing upstream is not retry-stormed. Circuit breaker per upstream+AZ: open at 50% errors over 30 s, half-open probes after cooldown.

**Rate limiting and quotas.** Two tiers: local token buckets per node for coarse protection (approximate, zero latency), Redis-backed exact counters for contractual quotas. Return standard `429 + Retry-After`. Also global concurrency caps per consumer to stop one client monopolising upstream pools.

**Transformations, kept on a leash.** Header add/remove, path rewrite, and protocol translation (REST→gRPC transcoding) are fine. Arbitrary scripting plugins are how gateways become unmaintainable monoliths; allow WASM/Lua plugins only with CPU/time budgets, sandboxing, and per-plugin error isolation (plugin crash = route error, not node crash).

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Managed (AWS API Gateway, Apigee, Azure APIM) | Standard REST, cloud-native, small team | Per-request cost at 100k/s, latency, plugin limits, lock-in |
| Self-hosted Envoy/Kong/APISIX | Scale, control, multi-cloud, gRPC/WS | You operate the critical path |
| Library/sidecar per service (mesh) | East-west traffic, per-service policy | No single north-south entry; config sprawl |

## Scaling and failure handling

Scale horizontally behind the LB; autoscale on connections and CPU with pre-warming for known peaks (cold nodes + TLS handshake storms are slow). AZ loss: remaining AZs absorb traffic if provisioned ≤ 60%. Bad config push: versioned canary + automatic rollback on 5xx spike; config validation in CI rejects unauthenticated public routes. Redis loss: rate limiting degrades to local buckets (fail open for limits, never for auth).

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Managed gateway | API Gateway / ALB | Apigee / Cloud Endpoints | API Management |
| Self-hosted data plane | EKS + NLB/ALB | GKE + Cloud Load Balancing | AKS + Front Door/App Gateway |
| Counters/cache | ElastiCache Redis | Memorystore Redis | Azure Managed Redis |
| Config/control | EKS + DynamoDB, AppConfig | GKE + Firestore/Spanner | AKS + Cosmos DB, App Configuration |
| Observability | CloudWatch, X-Ray | Cloud Monitoring/Trace | Azure Monitor, App Insights |

## Traps

- Business logic creeping into gateway plugins until deploys are terrifying.
- No per-upstream bulkheads: one slow service exhausts all connections.
- Retrying non-idempotent POSTs and double-charging customers.
- Trusting client-supplied identity headers.
- Synchronous full access logging at 100k req/s.
- Control plane in the request path, or config pushes with no canary/rollback.
- Timeouts longer at the gateway than the client's, wasting work on abandoned requests.

## Follow-ups, with answers

**WebSockets/gRPC through the gateway?** Envoy-class proxies handle both; long-lived connections need connection draining on deploy and per-connection (not per-request) limits and auth revalidation on token expiry.

**How do you roll out a breaking config change?** Versioned config, canary to one AZ, compare error/latency dashboards, auto-rollback on threshold breach; routes support dual-running old/new upstream during migration.

**Multi-region active-active?** Gateway fleet per region, anycast/GeoDNS steering, config replicated globally, quotas split by region with periodic reconciliation — exact global quotas across regions cost latency nobody should pay per request.

**What metrics page you?** Gateway-added latency p99, 5xx by upstream, circuit-breaker state changes, config version skew across nodes, connection saturation per node.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: bandwidth and sockets outrun request rate

At $100{,}000$ requests/s with $2$ KB requests and $10$ KB responses, the gateway moves about $1.2$ GB/s, or $10$ Gbps. Triple traffic and throughput becomes roughly $3.6$ GB/s ($30$ Gbps); tenfold traffic needs about $12$ GB/s ($100$ Gbps) before retransmissions, TLS overhead, and AZ imbalance. Connections scale just as starkly. Two million concurrent clients across eight nodes mean $250{,}000$ sockets and about $7.5$ GB of connection state per node at $30$ KB each. Holding per-node load constant requires roughly $24$ nodes at $3\times$ and $80$ nodes at $10\times$. Keeping eight nodes instead would demand $750{,}000$ sockets per node at $3\times$ and $2.5$ million at $10\times$, colliding with file descriptors, ephemeral ports, and memory long before routing logic matters.

Authentication CPU is easy to underestimate. If JWT verification costs $75$ microseconds, then

$$
C = R \times t_{\text{verify}}, \qquad 1{,}000{,}000 \times 75 \times 10^{-6} = 75\ \text{CPU-seconds/s}
$$

So signature checking alone consumes about $7.5$ cores at today's peak, $22.5$ cores at $3\times$, and $75$ cores at $10\times$, spread across the fleet. Access logs grow from $4.3$ TB/day to about $12.9$ TB/day and $43$ TB/day unless sampling improves. What breaks first at $3\times$ is likely connection churn during deploys or a hot upstream pool; at $10\times$, NIC bandwidth, conntrack tables, and log pipelines become first-class capacity items. Adding nodes helps only if the load balancer spreads long-lived connections evenly and upstream services receive matching bulkhead increases.

### Drill: a config push removes auth from one route

Publish a canary configuration in which a path rewrite accidentally matches a private orders route before its OAuth policy. Detection must not wait for customer reports: synthetic unauthenticated probes run every $30$ seconds, config-version skew across nodes alarms after two minutes, and any $200$ response on a route labelled private without an authenticated principal pages Security and the SRE lead. The first action is automatic rollback to the previous signed config version on the canary AZ, followed by freezing further pushes. Engineers then query access logs for the exposure window, identify whether real unauthenticated requests reached the upstream, and rotate affected API keys or tokens if evidence warrants it. If rollback itself fails, traffic shifts away from the canary nodes and the route is temporarily denied at the load balancer, preferring a visible outage over silent unauthorised access. Recovery requires CI to reject the faulty route shape in a regression test, plus a human security review before config promotion resumes. The drill is scored on time to detect and time to deny, not merely time to restore traffic.

### Migrating two hundred services without a flag day

The platform PM owns adoption sequencing, the SRE lead owns data-plane capacity, Security owns auth policy, developer-experience engineering owns migration tooling, and each service owner signs off on timeouts and retries for their upstream. Migration proceeds by traffic class: read-only internal routes first, then public reads, then writes with idempotency keys, and finally WebSocket or gRPC services that need connection draining. Each wave shadows configuration, canaries one AZ, and compares added latency, $5xx$ rate, retry volume, and circuit-breaker openings against the old path. Promotion requires gateway-added p99 below $10$ ms, no increase in upstream error rate beyond $0.1$ percentage points, and config rollback demonstrated in production. Abort returns DNS or load-balancer weight to the legacy entry point for that wave; because routes are versioned, rollback does not require services to redeploy. A service is not counted migrated until its dashboards, alerts, and runbook point at gateway signals rather than the old proxy.

Gateway cost should be allocated back to services by requests, bytes, and connection-minutes, otherwise teams externalise chatty clients and oversized responses onto the platform. Chargeback need not be punitive; its purpose is to reveal which route shapes drive node count before the next capacity purchase is approved.

### Sources

- [Envoy documentation](https://www.envoyproxy.io/)
- [RFC 7519: JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519)

## Rubric and closing

Rubric: requirements and isolation properties (15), capacity/connection maths (20), auth and routing design (20), resilience — timeouts, retries, breakers, bulkheads (25), config control plane and rollout (10), failure degradation (10).

Closing: "Stateless Envoy-class nodes in every AZ, config compiled from Git and pushed by a control plane that is never in the request path. Auth is validated locally against cached JWKS, rate limits are local buckets with Redis only for contractual quotas, and every upstream gets its own connection pool, timeout budget, retry budget and circuit breaker so one failing service cannot take the edge with it. At 100k requests a second that is 10 Gbps and 2M connections, which is why I provision for an AZ loss at 60% utilisation.
