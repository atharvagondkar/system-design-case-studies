---
title: Design Legal Contract AI (Review, Redlines, Clause Library)
group: AI System Design
order: 65
---

# Design Legal Contract AI (Review, Redlines, Clause Library)

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

A law firm and in-house teams want AI review of commercial contracts: extract clauses, compare against a negotiation playbook, propose redlines, and answer questions with citations to exact clause text. Privilege, confidentiality walls and lawyer accountability dominate.

**Objective.** North-star: first-pass review time for a standard NDA/MSA down from 3.5 h to 45 min (hypothetical). Guardrails: clause-extraction F1 >=0.95 on playbook clauses, zero cross-client data leakage, every assertion cited to a page/paragraph anchor.

## Clarifying questions (with the answers assumed)

- **Which contract types and whose playbook?** NDAs, MSAs, DPAs first; each client matter has its own playbook positions (preferred/fallback/walk-away).
- **Can the AI send redlines externally?** No — drafts for lawyer approval inside Word; nothing leaves without a named approver.
- **What formats arrive?** DOCX with tracked changes, scanned PDFs, and counterparty paper with broken numbering.

## Capacity exhibit

Capacity first for “Design Legal Contract AI (Review, Redlines, Clause Library)”: the numbers in this exhibit are hypothetical teaching values, but the arithmetic — peak factors, handling time, headroom — is the part to defend.

| Quantity | Value | Derivation |
|---|---|---|
| Volume | 1,800 contracts/month, median 24 pages (hypothetical) | Peak 160/day at quarter-end |
| Tokens per contract | ~38k tokens after OCR/structure | Chunked by clause, not fixed windows |
| Review queue | Lawyer check 45 min vs 3.5 h manual | Saves ~4,950 lawyer-hours/month at full adoption |
| Matter isolation | ~600 active matters | Per-matter encryption keys and ACLs |

## Diagram

```text
Contract -> parse to clause tree (anchors, definitions, x-refs)
  -> clause classifier + key-value extraction (caps, notice, carve-outs)
  -> playbook engine (preferred/fallback/walk-away) -> deviations
  -> redline generator (tracked changes + rationale) -> lawyer check
Matter vault: per-matter index, keys, ethical walls; audit everything
```

## Architecture

Read the “Design Legal Contract AI (Review, Redlines, Clause Library)” design as a flow: intake, decision, action, audit. Anything that cannot be audited does not ship.

- Ingestion parses DOCX/PDF into a clause tree (headings, numbering, definitions, cross-references) preserving anchors; OCR only where text layer is absent, with confidence flags.
- Clause classifier tags 60+ clause types (liability cap, indemnity, termination, governing law...) and extracts key values: cap multiples, notice periods, carve-outs.
- Playbook engine compares extracted positions to preferred/fallback/walk-away rules deterministically where numeric, LLM-judged where qualitative, emitting deviation severity.
- Redline generator proposes tracked-change edits with rationale citing playbook section; defined-term consistency checker runs across the whole document.
- Matter vault: per-matter vector index and keys, ethical-wall ACLs enforced in retrieval, full audit of who viewed which clause.

## Data and model design

Retrieval is clause-level with defined-term expansion: a query about 'Services' pulls the definition plus every operative clause using it. Fine-tuning data comes from the firm's own negotiated outcomes (accepted fallbacks), never pooled across clients. Citation verification re-reads the anchor text and checks the claim is entailed; uncited or mis-cited assertions are suppressed, not shown with a warning.

## Evals, safety and observability

Gold set: 400 lawyer-annotated contracts; gates are extraction F1 >=0.95, deviation-detection recall >=0.97 for walk-away items, citation accuracy >=0.99 on sampled assertions. Adversarial set includes scanned, reordered and defined-term-trap contracts. Online: lawyer accept/edit/reject rates per clause type; a clause type with >30% redline rejection gets playbook or prompt review before more rollout.

## Cost exhibit

Inference ~$1.85/contract (extraction + comparison + redlines) x 1,800 = $3.3k/month; platform and security review amortised far exceed inference. Value: 4,950 h x $180 blended rate = $891k/month capacity released. The honest ROI question is utilisation of freed hours, so report realised matters completed, not theoretical savings.

## Recommendation and phased rollout

**Recommendation.** Start with NDAs and MSAs for two practice groups, clause-graph extraction plus playbook comparison, redlines as drafts only. Phase 1: gold-set validation on 400 annotated contracts; gate extraction F1 and walk-away recall before any lawyer sees output. Phase 2: supervised use on live matters with accept/edit/reject telemetry per clause type. Phase 3: DPAs and additional clients, each with its own playbook intake and shadow run. Matter isolation and citation verification are launch blockers, not fast-follows. Expand contract types only where deviation-detection recall holds; a type that fails stays extraction-only.

## Alternates — and when each wins

- Clause-library search only (no generative redlines): wins for highly regulated matters or partner preference; loses the drafting time saving.
- General LLM chat over uploaded PDFs: wins for one-off questions; loses on audit, matter isolation, defined-term reasoning and repeatable playbook checks at volume.

## Scaling and failure handling

Quarter-end spike is 2.7x mean; ingestion and extraction are embarrassingly parallel per contract, lawyer attention is the bottleneck, so triage by deviation severity and deadline. Long contracts (300+ pages) chunk hierarchically with a document map so cross-references resolve. Model outages degrade to extraction-only mode with clear labelling.

## Cloud deployment (AWS / GCP / Azure)

AWS: Bedrock in VPC, Textract for OCR, KMS per-matter keys. GCP: Document AI, Agent Platform (formerly Vertex AI), VPC-SC perimeters per client. Azure: Document Intelligence, Azure OpenAI, Purview for ethical walls — often the pick where firms already run M365/Word. Deployment inside firm tenant; no training on client data contractually and technically.

## Traps that fail this case

- Chunking by fixed tokens, severing a liability cap from its carve-outs.
- Letting the model paraphrase a clause instead of quoting the anchor.
- Pooling matter data into shared indexes and leaking across ethical walls.
- Treating playbook fallback as approval — severity and approver still apply.

## Interview follow-ups

**Counterparty paper uses undefined terms — what then?** Defined-term graph flags undefined and unused terms as deviations with anchors; the redline proposes definitions from the playbook.

**How do you handle privilege?** Matter-level ACLs, no cross-matter retrieval, retention and legal-hold controls, and privilege legends preserved in exports.

**A redline changes legal meaning subtly — controls?** Diff-level review UI, numeric-value checker (caps, periods, percentages) that blocks silent changes, and second-lawyer approval for walk-away deviations.

**How do you onboard a new client's playbook?** Structured intake workshop converts positions to rules plus 30 example contracts; shadow-run against historical reviews before go-live.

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

The system is a clause-graph plus playbook engine with an LLM at the edges, not a chatbot over PDFs. Citations, matter isolation and deterministic numeric checks make it defensible; time saved per contract, measured in the document system, is the metric that decides expansion.
