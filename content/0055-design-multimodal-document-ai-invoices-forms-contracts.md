---
title: Design Multimodal Document AI (Invoices, Forms, Contracts)
group: AI System Design
order: 55
---
# Design Multimodal Document AI (Invoices, Forms, Contracts)

> Hypothetical teaching numbers for case 55; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design document AI extracting structured data from invoices, forms, and contracts: fields, line items, clauses, signatures, with confidence and human review for uncertain extractions. Objective: straight-through processing 85% of invoices, field accuracy above 99% on amounts/dates after review, audit trail from extracted value to page region. Constraints: layouts vary by vendor and country; scans are skewed, stamped, handwritten in places; a wrong amount or bank detail is a payment-fraud vector; contracts need clause-level provenance for legal.

## Clarifying questions, with assumed answers

- Volume/mix? Assume 1M documents/day: 70% invoices, 20% forms, 10% contracts (avg 12 pages).
- Sources? Email attachments, uploads, scanner feeds, EDI/API for structured subset.
- Accuracy targets by field? Amounts, tax IDs, bank details critical; descriptions tolerant.
- Review capacity? Assume human reviewers available, cost per reviewed doc budgeted.

## Capacity maths

```text
Pages: invoices/forms avg 2 pages, contracts 12 -> 0.9M x 2 + 0.1M x 12 = 3.0M pages/day
Vision processing: OCR+layout at 2 pages/s/GPU -> 3.0M/86,400/2 = ~17 GPUs
  avg, 50 peak with burst; VLM extraction for hard docs only (20%)
Storage: page images 300 KB avg = 900 GB/day; retain originals per policy,
  extracted JSON small
Review queue: 15% of 1M docs x 3 min = 450k reviewer-min/day
  = 7,500 hours/day -> review UX and auto-accept thresholds are economics
Accuracy maths: 99% field accuracy x 20 fields/doc = 82% docs fully correct;
  straight-through needs per-field confidence routing, not doc-level hope
```

Field-level confidence routing is the core: a document with 19 certain fields and one uncertain amount goes to review for that field, pre-filled, not re-keyed whole.

## API and schema

```text
POST /v1/documents {source, file_ref, doc_type_hint, tenant} -> {document_id, state}
GET  /v1/documents/{id} -> {fields:{name:{value, confidence, page, bbox, source_text}},
                            line_items[], validation_errors[], state}
POST /v1/documents/{id}/review {corrections:[{field, value}]} -> final, reviewer
POST /v1/schemas {doc_type, fields[], validations[]}  -- versioned extraction schemas
```

```sql
documents(document_id, tenant, doc_type, state, page_count, source, received_at, hash)
extractions(document_id, schema_version, model_versions JSONB, fields JSONB, created_at)
field_reviews(document_id, field, extracted_value, corrected_value, reviewer, ts)
validations(document_id, rule, result, detail)  -- totals, tax maths, duplicate check
```

Every extracted value carries page and bounding box; reviewers and auditors click from value to evidence.

## Diagram

```text
Docs -> normalise/dedupe/virus-scan -> render pages -> classify
  -> OCR+layout -> extraction model vs versioned schema
  -> validators (sums, tax, IBAN, vendor/bank match = fraud hold)
Per-field confidence: all critical OK -> straight-through to ERP
  uncertain fields -> human review (page crop beside field)
```

## Architecture

Ingestion normalises files (PDF/image/email), deduplicates by hash and business keys (vendor + invoice number), virus-scans, renders pages, and classifies document type. Extraction is tiered: OCR plus layout analysis produces text blocks with coordinates; a document-understanding model (layout-aware transformer or VLM) extracts fields against the versioned schema; deterministic validators check arithmetic (line items sum to subtotal, tax rate maths, IBAN checksum, date sanity), cross-field consistency, and master-data matches (vendor exists, bank details match vendor record — mismatch is a fraud hold, not a correction).

Confidence per field combines model score, OCR quality, and validator outcomes. Routing: all critical fields confident and validators pass -> straight-through to downstream (ERP/payment queue with approval policy); uncertain fields -> human review UI showing page crop beside field, keyboard-first, corrections captured as training/eval data; illegible or wrong-type -> exception queue with reason. Contracts path adds clause segmentation, defined-term extraction, obligation dates, and signature detection, output as structured clause library entries with provenance.

Learning loop: reviewer corrections feed fine-tuning/eval sets per document type and vendor layout; new vendor layout detected by clustering low-confidence docs, onboarding measured in days. Model/schema versions recorded per extraction; reprocessing is explicit, never silent overwrite of finalised documents.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Tiered OCR/layout + VLM for hard docs + validators (recommended) | Cost at 3.0M pages/day, provenance | Simpler docs only: VLM alone may suffice |
| VLM end-to-end for everything | Fastest to build, layout-flexible | Cost, bbox provenance, arithmetic reliability |
| Template/rules per vendor | Few stable layouts | Long tail of vendors/countries |

## Scaling and failure handling

Stateless page workers scale on queue depth; burst absorption with priority lanes (payment-due invoices first). OCR/model outage queues documents with SLA visibility, never drops. Duplicate submission returns existing document state. Review queue surge (new vendor layout) triggers layout onboarding and temporary threshold tightening, not silent auto-accept. Downstream ERP outage holds approved documents in outbox with retry.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Ingestion/queue | S3 + SQS + ECS | GCS + Pub/Sub + GKE | Blob + Service Bus + AKS |
| OCR/document AI | Textract + Bedrock VLM | Document AI + Gemini | Document Intelligence + Azure OpenAI |
| GPU extraction | EKS GPU | GKE GPU | AKS GPU |
| Review UI/store | ECS + RDS | Cloud Run + Cloud SQL | Container Apps + Azure Postgres |

Originals in WORM/retention storage where financial regulation requires; extraction data residency per tenant.

## Traps

- Doc-level confidence hiding one bad critical field.
- No arithmetic/master-data validation; model reads a fraudulent bank detail perfectly.
- Corrections discarded instead of becoming eval/training data.
- Review UI showing whole document hunt instead of field-plus-crop.
- Silent reprocessing overwriting finalised, paid documents.

## Follow-ups, with answers

**Straight-through rate stuck at 60%.** Analyse routing reasons by field/vendor: usually a few layouts or one validator too strict. Fix layout onboarding and thresholds with accuracy evidence, not blanket loosening.

**Vendor changes invoice layout.** Confidence drops cluster by vendor, docs route to review, layout cluster detected, extraction adapted and eval-verified before thresholds restore.

**Bank detail mismatch on a real invoice.** Fraud hold workflow: verify with vendor via known contact, never via details on the document; audit trail preserved.

**Contract clause extraction disputed by legal.** Provenance bbox and clause text shown; schema definitions versioned with legal sign-off; ambiguous clauses route to legal review queue.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: reviewers break long before GPUs do

Tripling intake gives 3M documents/day and about 9M pages/day at the same mix; OCR-plus-layout capacity rises from ~17 GPUs average (50 peak) to roughly 51 average and 150 peak, and page-image storage from 900 GB/day to 2.7 TB/day. At $10\times$ it is 10M documents, 30M pages, about 170 GPUs average and 500 at peak, and 9 TB/day of images before retention policy. Those are purchasable. Human review is not: at a 15% review rate and 3 minutes per document, review already consumes 7,500 reviewer-hours/day in the base case, 22,500 hours at $3\times$ and 75,000 hours/day at $10\times$ — thousands of reviewers per shift. Holding reviewer headcount flat at $10\times$ requires the review rate to fall from 15% to 1.5%, i.e. straight-through processing of 98.5% rather than 85%, which field-accuracy maths makes brutal:

$$P(\text{all 20 fields correct}) = p^{20};\quad p = 0.99 \Rightarrow 0.82,\quad p = 0.9974 \Rightarrow 0.95.$$

Per-field confidence routing softens this — review touches only uncertain fields — but critical fields (amounts, tax IDs, bank details) cannot be auto-accepted on hope, so the lever is raising per-field accuracy and validator coverage on exactly those fields, plus shrinking review time per field with better crops and keyboard flow. The second wall is the vendor long tail: at $10\times$ document volume, new layouts arrive daily, and layout-onboarding throughput, not extraction throughput, sets the straight-through rate. Third, fraud holds scale with volume: even a 0.1% bank-detail mismatch rate is 10,000 holds/day at $10\times$, needing a staffed verification workflow that never uses contact details printed on the document itself.

### Failure drill: a major vendor's new layout floods review

Twice a year, replay a week of one high-volume vendor's invoices re-rendered in a new layout — moved totals block, renamed tax field, stamp overlapping the amount — into a staging tenant at production rate. Detection: per-vendor straight-through rate, field-confidence distribution shift, validator failure mix (totals mismatch versus IBAN versus master-data), and review-queue age by priority lane. Thresholds: vendor straight-through rate down 10 percentage points day over day, review queue oldest payment-due invoice above its SLA, or critical-field auto-accept rate rising while confidence falls — the dangerous direction — each page the document-platform on-call. Response: thresholds for that vendor tighten automatically so uncertain documents route to review rather than auto-accepting wrong amounts, the layout cluster is flagged for onboarding, and payment-due lanes get reviewer priority while low-urgency forms wait. Rollback is restoring the vendor's previous threshold and schema version once the adapted extraction passes evals on labelled samples of the new layout; degradation is slower straight-through processing, never silent auto-accept. Pass criteria: zero critical-field errors reaching the ERP in the drill, queue SLA held for payment-due invoices, layout adaptation verified within two working days, and corrections from drill reviews captured as eval cases.

### Rollout and operating plan

Phase 0 (document platform team): invoices from the top 20 vendors by volume, extraction plus validators, all documents human-reviewed to build labelled data. Phase 1 (finance operations owner): straight-through enabled per vendor only where measured critical-field accuracy clears the agreed bar, fraud-hold workflow staffed. Phase 2 (platform team plus review-operations lead): forms and the vendor long tail, layout-clustering onboarding, review UX optimised for field-plus-crop throughput. Phase 3 (legal owner): contracts path with clause segmentation, defined terms and provenance, legal review queue for ambiguous clauses. Named owners: platform on-call, extraction/model owner, review-operations lead, finance-controls owner for fraud holds and ERP posting, legal owner for contract schemas. Success gates: straight-through rate at or above 85% on onboarded vendors, critical-field accuracy above 99% after review, review cost per document within budget, and audit sampling able to trace every posted amount to its page region. Abort criteria: any fraudulent bank detail reaching payment, critical-field accuracy below target on a vendor (that vendor returns to full review), or review-queue SLA breaches two weeks running — each pauses expansion to new vendors or document types.

### Sources

- [Xu et al., LayoutLM: Pre-training of Text and Layout for Document Image Understanding](https://arxiv.org/abs/1912.13318)
- [Kim et al., OCR-free Document Understanding Transformer (Donut)](https://arxiv.org/abs/2111.15664)

## Rubric

Field-confidence routing and review economics 25; validation/fraud controls 20; tiered extraction architecture 20; provenance/audit 20; capacity maths 15.

## 60-90 second closing

"Tiered extraction: OCR and layout for every page, document model against versioned schemas, VLM reserved for hard documents, deterministic validators for arithmetic and vendor bank-detail matching. Confidence is per field, so review shows the uncertain field beside its page crop and corrections become training data. At a hypothetical 1M documents a day, 85% straight-through is an economics target set by reviewer hours, and every value carries page-and-box provenance an auditor can click."
