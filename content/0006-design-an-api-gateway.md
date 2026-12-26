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

## Rubric and closing

Rubric: requirements and isolation properties (15), capacity/connection maths (20), auth and routing design (20), resilience — timeouts, retries, breakers, bulkheads (25), config control plane and rollout (10), failure degradation (10).

Closing: "Stateless Envoy-class nodes in every AZ, config compiled from Git and pushed by a control plane that is never in the request path. Auth is validated locally against cached JWKS, rate limits are local buckets with Redis only for contractual quotas, and every upstream gets its own connection pool, timeout budget, retry budget and circuit breaker so one failing service cannot take the edge with it. At 100k requests a second that is 10 Gbps and 2M connections, which is why I provision for an AZ loss at 60% utilisation.
