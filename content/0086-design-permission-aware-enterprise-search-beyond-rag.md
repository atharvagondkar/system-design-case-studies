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
