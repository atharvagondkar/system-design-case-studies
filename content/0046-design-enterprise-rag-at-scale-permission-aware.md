---
title: Design Enterprise RAG at Scale (Permission-Aware)
group: AI System Design
order: 46
---
# Design Enterprise RAG at Scale (Permission-Aware)

> Hypothetical teaching numbers for case 46; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design RAG over a company's documents (wiki, tickets, code, CRM notes, file shares) where every answer respects the asker's permissions and cites sources. Objective: answer accuracy measured on a labelled set, zero permission leaks, p95 answer start under 2 s. Constraints: ACLs live in source systems and change (people leave teams); documents include stale and contradictory versions; some sources are sensitive (HR, legal) with narrow audiences; users trust citations, so a wrong citation is worse than no answer.

## Clarifying questions, with assumed answers

- Corpus/users? Assume 5M documents, 30M chunks, 50k employees, 200k queries/day.
- Sources and ACL model? Assume 12 connectors, group-based ACLs synced from IdP and source systems.
- Freshness? Assume changes searchable in 15 minutes; permission revocation effective in 15 minutes.
- Answer policy? Assume cite or refuse: no citation, no factual claim.

## Capacity maths

```text
Chunks: 30M; vectors int8 1,024 dims = 30 GB; BM25 index ~120 GB; replicas x2
Queries: 200k/day, peak ~15/s; retrieval top-100 hybrid, rerank to 8 passages
  context per answer: 8 x 500 tokens = 4k tokens in, 500 out
  LLM load peak: 15/s x 500 out over 10 s = 750 output tok/s (small)
Embedding updates: 100k docs/day changed x 6 chunks = 600k embeddings/day
ACL sync: 50k users x avg 40 groups = 2M memberships; group changes
  ~5k/day must propagate to index filters within 15 min
Eval set: 1,000 labelled Q/A with expected sources, refreshed quarterly
```

Throughput is modest; permission correctness and answer trust are the scale problems. ACL propagation lag is a security SLO, not a data-pipeline detail.

## API and schema

```text
POST /v1/ask {question, user_token, filters?} 
  -> {answer, citations:[{doc_id, chunk_id, title, url, snippet}], refused?, trace_id}
POST /v1/feedback {trace_id, rating, comment}
GET  /v1/admin/coverage -> docs indexed by source, ACL sync lag, stale sources
```

```sql
documents(doc_id, source, title, url, version, updated_at, acl_groups[], sensitivity)
chunks(chunk_id, doc_id, ordinal, text_ref, embedding_ref, acl_hash, valid_from, valid_to)
acl_memberships(user_id, group_id, source, synced_at)
query_traces(trace_id, user_id, question_hash, cited_chunk_ids, model, latency_ms, feedback)
```

Chunks carry acl_hash of their group set; query filter is membership intersection computed from the user's groups at query time, so revocation works without reindexing every chunk.

## Diagram

```text
Connectors -> docs + ACLs (incremental; revocations = priority lane)
  -> chunk/embed -> index segments with ACL metadata
User -> IdP auth -> group resolution -> hybrid retrieval
  (BM25+vector, ACL pre-filter in index) -> rerank -> context
  -> LLM answer with per-claim citations -> verifier -> user
```

## Architecture

Connectors per source pull documents and ACLs incrementally (change feeds/webhooks where available, polling with watermarks otherwise), normalise to a common document model, chunk structure-aware (headings, tables, ticket threads kept coherent), embed, and publish into index segments with ACL metadata. Deletions and ACL narrowing are tombstones with priority lane: a permission revocation jumps the ingestion queue ahead of new content.

Query path: authenticate via IdP, resolve user's groups (cached minutes, invalidated on directory change events), hybrid retrieval (BM25 + vector) with ACL pre-filter inside the index, rerank, then context assembly with source diversity and recency weighting. Generation prompt requires citations per claim using chunk ids; a post-generation verifier checks each cited snippet supports the claim (entailment check with a small model plus exact-quote matching), and unsupported claims are removed or the answer is refused with a "not found in your accessible sources" response that does not reveal restricted documents exist.

Contradictions and staleness: prefer newer authoritative sources by source-rank config; when top passages conflict, answer surfaces both with dates instead of silently picking one. Sensitive sources (HR/legal) are separate collections with stricter logging: queries against them are audit-logged, answers never cached across users. Answer cache key includes ACL hash, so cached answers cannot leak across permission sets.

Quality loop: feedback and refusal analysis feed eval set growth; per-source coverage and freshness dashboards; weekly sampled human review of answers with citations.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Central index, ACL pre-filter (recommended) | Latency, consistent ranking, audit | Connector/ACL sync engineering |
| Query-time federation to source search APIs | ACLs always live, no data copy | Ranking inconsistency, latency, source API limits |
| Per-department siloed assistants | Fast pilots, narrow scope | Cross-department questions, duplicated ops |

## Scaling and failure handling

Index sharded by source/collection with replicas; connector failure shows stale-source banner in admin and down-ranks that source rather than answering from silently old data. ACL sync outage: fail closed for sensitive collections, serve others with last-known groups and alarm — decide per sensitivity in advance. LLM outage: return retrieved passages with citations as a search-results fallback. Permission leak incident: kill switch per collection, trace audit of who received what, root-cause in connector or filter before re-enabling.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Connectors/ingestion | ECS + SQS, Bedrock Managed Knowledge Base connectors where fit | GKE + Pub/Sub | AKS + Service Bus, AI Search indexers |
| Index | OpenSearch | Agent Search (formerly Vertex AI Search) / custom | Azure AI Search |
| LLM | Bedrock / self-hosted | Agent Platform (formerly Vertex AI) / Gemini | Azure OpenAI |
| Identity | IAM Identity Center + IdP | Google Workspace/IdP federation | Entra ID |

Identity integration quality (group sync, conditional access) often decides the cloud more than model choice.

## Traps

- Post-filtering results by ACL: leaks counts, starves recall, and one bug exposes titles.
- Caching answers without ACL in the key.
- Citations generated by the LLM without verification; fabricated references destroy trust.
- "No results" responses that confirm a restricted document exists.
- Ingesting content fast but ACL changes slowly; revocation lag is the breach window.

## Follow-ups, with answers

**Employee leaves a sensitive project; when do answers stop citing its docs?** Group removal propagates via directory event to query-time membership within minutes; chunks unchanged because filtering uses current groups. Verify with an access test in the eval suite.

**Two wiki pages contradict on policy.** Source-rank and recency decide presentation; answer cites both, flags conflict, and routes feedback to content owners. Silently choosing is how wrong policy gets followed.

**Accuracy is 70% on eval set; leadership wants 90%.** Error-analyse first: retrieval misses, chunking, stale docs, or generation. Usually retrieval recall and source coverage dominate; fix connectors/chunking before swapping LLMs.

**Legal asks what an answer was based on last March.** Query traces store cited chunk ids and document versions; chunks are versioned with valid_from/to so historical answers are reproducible.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: ACL churn outgrows query load

Tripling the estate gives $15$M documents and $90$M chunks, about $90$ GB of int8 vectors and $360$ GB of BM25 index before the second replica, while queries rise to $600{,}000$/day with peaks near $45$/s and LLM output around $2{,}250$ tokens/s. Embedding updates reach $1.8$M chunks/day and ACL memberships $6$M, with perhaps $15{,}000$ group changes/day that must land inside the fifteen-minute revocation window. Retrieval hardware is still modest; connector fidelity is not, because twelve sources become more sources, each with its own group semantics, deletion behaviour and change-feed reliability. At $10\times$ — $50$M documents, $300$M chunks, $300$ GB of vectors and roughly $1.2$ TB of lexical index per replica set, $2$M queries/day peaking at $150$/s and $7{,}500$ output tokens/s, $20$M memberships and $50{,}000$ group changes/day — the first break is permission propagation and eval coverage, not generation. A $1{,}000$-question labelled set cannot represent fifty million documents across departments, and citation verification on every claim becomes a material inference cost that must be budgeted beside answer generation.

$$Context_{tokens} = Passages \times TokensPerPassage = 8 \times 500 = 4{,}000$$

Input context, reranking depth and verifier calls multiply per query; at $150$ queries/s peak, small per-answer choices become fleet decisions.

### Failure drill: revocation lag exposes a restricted collection

Drill the incident everyone fears: an employee leaves a sensitive project, group removal succeeds in the IdP, but one connector's ACL sync stalls and answers keep citing project documents. Detection relies on access canaries — synthetic users removed from test groups whose queries must return nothing from the collection — plus ACL sync lag alarms at five minutes for sensitive sources and fifteen for the rest, and trace sampling that flags citations whose chunk ACL hash no longer intersects the asker's groups. Response is fail-closed for the affected collection: kill switch on, cached answers for that ACL hash purged, traces audited to establish who received what, and the connector kept down until revocation replay is proven. Other collections keep serving, with a stale-source notice where freshness is affected. Rollback means re-enabling only after canaries pass, the root cause is classified as directory, connector or filter logic, and legal or security owners accept the exposure report. The drill passes if detection comes from canaries rather than a user complaint and if refusal responses during the outage reveal nothing about restricted documents.

### Rollout and ownership

Launch source by source, starting where ACLs are cleanest and owners are responsive, not where document volume is largest. Each connector passes permission tests, deletion tests and freshness checks before its content answers questions; sensitive HR and legal collections join last, with stricter logging and no cross-user answer caching. Knowledge-platform engineering owns ingestion, index and verifier; identity engineering owns group sync and revocation SLOs; source-system owners own ACL quality and stale-content cleanup; department champions own eval questions. Promotion gates are labelled-set accuracy with citation correctness reported separately, zero canary leaks, revocation inside fifteen minutes, coverage dashboards showing indexed share by source, and p95 answer start under two seconds. Abort a source launch if its ACL model cannot be represented without post-filtering, if contradictory authoritative documents have no owner to resolve them, or if feedback shows users trusting citations that verification cannot support. Weekly human review of sampled answers continues after launch, because accuracy drift follows organisational change.

Answer-cache sensitivity cuts both ways. Caching by question plus ACL hash saves generation cost on repeated policy questions, but a stale cached answer can outlive the document correction that should have replaced it, so cache entries carry cited document versions and invalidate when those versions change. Hit rate is reported beside citation freshness, preventing an efficiency metric from quietly defeating the trust the system was built to earn.

### Sources

- [Microsoft Azure AI Search document-level access control](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)
- [OpenSearch k-NN vector documentation](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-vector/)

## Rubric

Permission architecture 30; retrieval and citation verification 25; freshness/ACL propagation 20; eval and quality loop 15; capacity realism 10.

## 60-90 second closing

"Connectors ingest content and ACLs together, chunks carry permission metadata, and retrieval pre-filters by the asker's current groups inside the index — so revocation takes effect in minutes without reindexing. Answers cite chunk ids that a verifier checks against the claim, unsupported claims are cut, and refusals never reveal restricted documents. At a hypothetical 30M chunks and 200k queries a day, throughput is easy; permission correctness, citation trust, and a labelled eval set with weekly human review are the product."
