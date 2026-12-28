---
title: Design Permission-Aware Enterprise Search (Beyond RAG)
group: AI System Design
order: 86
---

# Design Permission-Aware Enterprise Search (Beyond RAG)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

Enterprise search beyond basic RAG: permission-aware retrieval across docs, tickets, code and chat, with freshness, ranking quality, citations and audit — answering 'what do we know and who can see it' for 30k employees.

**Objective.** North-star: search success (click/answer acceptance) up 25 points vs keyword baseline; zero permission leakage incidents (hypothetical). Guardrails: p95 latency under 2.5 s, citations on generated answers, stale-content rate measured and bounded.

## Clarifying questions (with the answers assumed)

- **Which sources and ACL models?** Docs, wiki, tickets, code, chat — each with group ACLs; identity from corporate IdP.
- **Search vs answer?** Ranked results always; generated answer on top with citations when confidence sufficient.
- **Freshness needs?** Tickets/chat minutes, docs hours; deletion propagation under 1 h for restricted content.

## Capacity exhibit

Capacity first for “Design Permission-Aware Enterprise Search (Beyond RAG)”: the numbers in this exhibit are hypothetical teaching values, but the arithmetic — peak factors, handling time, headroom — is the part to defend.

| Quantity | Value | Derivation |
|---|---|---|
| Corpus | 42M documents/messages, 180k updates/day (hypothetical) |  |
| Queries | 1.1M/day, peak 240 qps | Long-tail technical queries dominate |
| Index | Hybrid lexical + vector, ACL bitmaps per chunk | ~3.8 TB index footprint |
| Relevance eval | 4,500 judged queries, refreshed quarterly | Click data with position-bias correction |

## Diagram

```text
Connectors (incremental sync, deletions, ACL capture) -> index
Query -> hybrid retrieval: BM25 (exact IDs) + vector (semantic)
  -> reciprocal-rank fusion -> cross-encoder rerank top 50
Permission trimming: ACL bitmaps DURING retrieval (+ re-verify
  restricted collections) -> cited synthesis from permitted chunks
Clicks/reformulations/ratings -> ranking (position-bias corrected)
```

## Architecture

Read the “Design Permission-Aware Enterprise Search (Beyond RAG)” design as a flow: intake, decision, action, audit. Anything that cannot be audited does not ship.

- Connectors per source with incremental sync, deletion handling and ACL capture; content normalised with title/owner/updated-at/version metadata.
- Hybrid retrieval: BM25 for exact terms (error codes, IDs), vector for semantic, reciprocal-rank fusion, then cross-encoder reranking of top 50.
- Permission trimming via ACL bitmaps checked during retrieval, plus query-time verification for highly restricted collections.
- Answer layer generates cited synthesis only from retrieved, permitted chunks; insufficient evidence returns results without fabricated answer.
- Feedback: clicks, dwell, reformulations and explicit ratings feed ranking models with bias correction; zero-result queries triaged weekly.

## Data and model design

Chunking respects document structure (headings, code functions, ticket threads) because fixed windows destroy technical meaning. Duplicate/version detection demotes superseded docs; owner and freshness signals rank maintained content above abandoned wikis. Query understanding expands acronyms from internal glossary and detects entity/ID lookups routed to exact match. Personalisation limited to role/team context — not individual surveillance profiles.

## Evals, safety and observability

Offline: nDCG@10 and recall on judged set by query class; permission tests with canary restricted docs and adversarial phrasing must return zero leakage. Online: search success rate, zero-result rate, answer citation accuracy sampled weekly, freshness lag percentiles. Ranking changes ship via A/B with guardrail metrics, not offline scores alone.

## Cost exhibit

Indexing/embedding ~$58k/month, query serving $44k/month at 1.1M queries/day (hypothetical). Value: 30k employees x 3 searches/day x 4 min saved at 40% success improvement — claim a measured fraction via cohort survey and task-time studies. Connector maintenance (source API changes) is a permanent staffing line, budget 2 engineers.

## Recommendation and phased rollout

**Recommendation.** Build hybrid permission-aware search with judged relevance sets. Phase 1: connectors for docs/wiki/tickets with ACL capture, deletion propagation and canary permission tests. Phase 2: hybrid retrieval, reranking, cited answer layer with insufficient-evidence honesty. Phase 3: chat/code sources, per-segment ranking A/B tests, zero-result triage loop. Gate launches on nDCG, search success and zero leakage in adversarial permission tests. Connector health is monitored like production infrastructure, with sync-lag and ACL-propagation alerts per source, since silent connector failure presents to employees as the search product simply not knowing things.

## Alternates — and when each wins

- Vendor enterprise search suite: wins on connectors and support; loses ranking customisation and data control, pricing per seat at 30k users is steep.
- Vector-only RAG chatbot: wins demo appeal; loses exact-term queries, permission rigour and result-list usability employees expect from search.

## Scaling and failure handling

Index shards by source/tenant with ACL bitmaps; query fan-out with timeouts per shard and partial-result honesty. Update pipeline prioritises deletions/restrictions over new content. Regional indexes for residency; global queries federate where policy allows.

## Cloud deployment (AWS / GCP / Azure)

AWS: OpenSearch/Bedrock Managed Knowledge Base, Bedrock answers, IAM Identity Center groups. GCP: Agent Search (formerly Vertex AI Search) with ACLs, Workspace connectors. Azure: AI Search with security trimming, Microsoft 365 connectors, Azure OpenAI. IdP group quality is the hidden dependency in every cloud.

## Traps that fail this case

- Vector-only retrieval failing on error codes and exact IDs.
- ACL filtering after ranking, leaking restricted titles.
- Indexing everything including abandoned duplicates, burying maintained docs.
- Generated answers without citations or with citations that do not entail claims.

## Interview follow-ups

**Restricted doc appears in results — immediate actions?** Purge, audit access logs, root-cause ACL sync vs trimming bug, canary test added; incident communicated to security and doc owners.

**Zero-result queries cluster in one domain?** Connector/coverage gap or vocabulary mismatch; add source or glossary synonyms, measure fix on judged set.

**Ranking change improves clicks but hurts expert users?** Slice by query class/role; ship per-segment or revert — aggregate wins can hide expert harm.

**How fresh is fresh enough?** Per-source SLA with lag dashboards; answers display source dates so users judge currency.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: reranking and ACL checks set the ceiling

Baseline load is 1.1M queries/day peaking at 240 qps over a 42M-document corpus with 180k updates/day and a 3.8 TB hybrid index, costing about \$58k/month to index and embed plus \$44k/month to serve. Scale employees and corpus together:

$$Q_{\mathrm{peak}} = 240\ \mathrm{qps} \times k, \qquad \mathrm{rerank\ load} = Q_{\mathrm{peak}} \times 50\ \mathrm{candidates}$$

At $3\times$ (90k employees) that is 126M documents, 540k updates/day, 3.3M queries/day, 720 qps peak and an 11.4 TB index; at $10\times$ (300k employees) it is 420M documents, 1.8M updates/day, 11M queries/day, 2,400 qps peak and roughly 38 TB of index, with run cost extrapolating from about \$102k/month to \$306k and just over \$1M/month. Sharding by source and tenant absorbs storage and BM25/vector fan-out almost linearly. The cross-encoder does not: reranking the top 50 means scoring 12k candidate documents/second at baseline peak, 36k/second at $3\times$ and 120k/second at $10\times$, each score a transformer forward pass inside a 2.5-second p95 budget that also has to fit ACL trimming and answer synthesis. That is the first hard ceiling, and the escape — rerank fewer candidates, distil the reranker, or cache by query class — trades directly against the nDCG gains the reranker was bought for.

The second break is permission freshness under update load. Deletions and restriction changes must propagate in under an hour for restricted content while 1.8M updates/day flow through connectors; prioritising deletions over new content is easy at 180k/day and becomes a queueing-design problem at $10\times$, especially when a single source-system permission change (a reorganised SharePoint site) invalidates ACL bitmaps on millions of chunks at once. Relevance evaluation also strains: 4,500 judged queries refreshed quarterly can certify the baseline, but at $10\times$ the query mix spans more roles, languages and domains, and the judged set must grow per segment or aggregate nDCG will hide expert-user regressions — the exact failure the follow-ups warn about.

### Failure drill: a group rename silently orphans ACL bitmaps

Scenario: the IdP team renames a set of project groups during a directory cleanup; connector ACL capture keeps emitting the old group IDs, bitmaps no longer match any live group, and restricted documents either vanish for legitimate users or — in the dangerous variant, where a renamed group is later recreated for a different project — become visible to the wrong team. Detection: canary restricted documents queried every minute by synthetic users inside and outside each sensitive group, with any unexpected hit or miss paging the search on-call; zero-result rate and per-source ACL-coverage metrics alert when the fraction of chunks with resolvable group IDs drops; deletion/restriction propagation lag breaches its one-hour bound. Response: fail closed — disable the generated-answer layer and restrict the affected source to exact-match results for users whose access can be re-verified against the source system at query time; purge and re-index chunks whose ACLs reference unresolvable groups; audit query logs for any restricted document served since the rename. Pass criteria: canary detects within five minutes in the drill, no restricted chunk is served to a synthetic outsider at any point, audit enumerates every affected query, and re-enablement requires a clean canary run plus connector contract tests that reject unknown group IDs at ingestion rather than indexing them hopefully.

### Rollout and operating plan

Phase 1 (docs, wiki, tickets with ACL capture): search-platform owner accountable for connectors, deletion propagation and canary tests; identity owner for IdP group quality, named explicitly as a dependency rather than assumed. Gate: zero leakage in adversarial permission tests and freshness lag within per-source SLAs. Phase 2 (hybrid retrieval, reranking, cited answers): relevance owner runs the 4,500-query judged set and per-segment A/B tests; gate is nDCG and search-success improvement without expert-segment regression, and citation accuracy sampled weekly. Abort: any confirmed permission leak, or p95 latency above 2.5 seconds sustained at peak, halts expansion and disables the answer layer first. Phase 3 (chat and code sources, zero-result triage loop): source owners in each domain co-own connector health, with sync-lag and ACL-propagation alerts treated as production incidents; two connector engineers are a permanent staffing line, not project overhead. Standing operation: quarterly judged-set refresh, weekly zero-result clustering review, and ranking changes shipped only via A/B with guardrails — offline scores alone never promote a ranker.

### Sources

- [OpenSearch, Hybrid search](https://docs.opensearch.org/latest/search-plugins/hybrid-search/)
- [Microsoft, Document-level access control in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)

## Scoring rubric

| Dimension | What earns full marks |
|---|---|
| Scope | Clarifying answers converted into hard constraints |
| Numbers | Volumes, latency budgets and staffing computed step by step |
| System | Components separated by trust and latency; audit everywhere |
| Assurance | Offline/online evals with thresholds and slice checks |
| Value | Dominant cost named; savings measured, not claimed |
| Defence | Follow-ups answered with mechanisms, not slogans |

## 60–90 second closing

Enterprise search is permissions, freshness and ranking quality with an answer layer on top. Hybrid retrieval, ACL-trimmed indexing and judged relevance sets separate it from a chatbot over documents.
