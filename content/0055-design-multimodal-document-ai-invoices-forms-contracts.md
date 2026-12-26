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

## Rubric

Field-confidence routing and review economics 25; validation/fraud controls 20; tiered extraction architecture 20; provenance/audit 20; capacity maths 15.

## 60-90 second closing

"Tiered extraction: OCR and layout for every page, document model against versioned schemas, VLM reserved for hard documents, deterministic validators for arithmetic and vendor bank-detail matching. Confidence is per field, so review shows the uncertain field beside its page crop and corrections become training data. At a hypothetical 1M documents a day, 85% straight-through is an economics target set by reviewer hours, and every value carries page-and-box provenance an auditor can click."
