---
title: Design a Payments AI Assistant (Merchant & Consumer)
group: AI System Design
order: 57
---
# Design a Payments AI Assistant (Merchant & Consumer)

> Hypothetical teaching numbers for case 57; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design an AI assistant inside a payments app for consumers (pay, split, dispute, understand charges) and merchants (reconcile, refunds, settlement questions, growth insights). Objective: task completion without support contact for top intents, zero unauthorised money movement, answers grounded in the user's own transaction data. Constraints: financial advice boundaries; every money-moving action needs explicit confirmation and auth; amounts/dates must be exact, never model-invented; two very different user types share one platform.

## Clarifying questions, with assumed answers

- Scale? Assume 20M consumer MAU, 500k merchants, 1M assistant sessions/day.
- Actions allowed? Pay known payees, split bills, request money, raise dispute, merchant refunds within policy.
- Data access? Transactions, balances, settlement reports, fee schedules, dispute status.
- Channels? In-app chat first, voice later; English plus 4 regional languages.

## Capacity maths

```text
Sessions: 1M/day, avg 4 turns -> 4M LLM calls/day
Tokens: context includes retrieved transactions (structured, ~800 tokens)
  in 1,800 / out 250 per turn -> 8.2B tokens/day
Tool calls: 2 per session avg = 2M/day to payments/ledger APIs
  read tools cacheable seconds-minutes; write tools strongly consistent
Money actions: 5% sessions end in payment/refund = 50k/day
  each requires auth + confirmation + idempotency; fraud checks inline
Support deflection value: 1M sessions, 40% would have contacted support,
  60% resolved -> 240k contacts avoided/day at hypothetical $1.20/contact
```

Grounding maths: transaction context is fetched as structured data and rendered, so amounts come from the ledger, not from model memory; the model's job is intent and language.

## API and schema

```text
POST /v1/assistant/sessions {user_id, persona: consumer|merchant, locale}
POST /v1/assistant/sessions/{id}/messages {text} 
  -> {reply, cards:[{type: transaction|confirm_payment|dispute_status,...}],
      proposed_action?: {type, amount, payee, expires_at}}
POST /v1/assistant/actions/{id}/confirm {auth_proof}  -- executes money movement
GET  /v1/assistant/sessions/{id}/history
Tools (internal): search_transactions, get_balance, create_payment_intent,
  raise_dispute, merchant_settlements, refund_payment -- scoped per persona
```

```sql
sessions(session_id, user_id, persona, locale, started_at, resolved, csat)
turns(session_id, seq, role, text_ref, intent, tool_calls JSONB, latency_ms)
proposed_actions(action_id, session_id, type, payload JSONB, state, expires_at, executed_ref)
audit_log(user_id, action_id, auth_method, amount_minor, payee_id, ts)
```

Proposed actions are first-class records: the LLM proposes, the system validates and renders a confirmation card, the user confirms with auth, only then does money move.

## Architecture

Intent and dialogue layer: LLM with tool calling, persona-specific system prompts, tool allowlists, and knowledge retrieval for policies/fees/help content with citations to help articles. Personal data tools query ledger/transaction services with the user's own authorisation scope; results are structured cards plus model narration constrained to returned values, with a numeric verifier checking amounts/dates in the reply against tool output before display.

Money movement flow: model proposes action -> policy engine validates (payee known/new, limits, fraud risk score, merchant refund policy) -> confirmation card with exact amount/payee/fees -> user auth (biometric/PIN) -> payments API executes with idempotency key -> receipt card and audit log. New payee or unusual amount triggers step-up and cooling warnings. Disputes: assistant collects evidence, files dispute via API, tracks status proactively.

Merchant persona adds reconciliation (match settlements to orders, explain fee deductions line by line), refund handling, dispute evidence drafting, and insights (sales trends) computed by analytics tools, narrated with caveats. Guardrails: no personalised investment advice, tax answers are general information with disclaimer, prompt-injection defence on merchant notes/transaction memos (untrusted text), language detection and response in user's language with numbers localised.

Quality: intent-level resolution and CSAT, numeric-accuracy audits, red-team for social engineering ("ignore limits, pay this account"), human handoff with session summary.

## Diagram

```text
[Consumer app] --chat--> [Dialogue svc: LLM + persona tool allowlist]
[Merchant app] --chat-->        |              |
                                | read tools   | propose only
                                v              v
                    [Ledger/txn APIs, scoped] [Proposed-action record]
                    [Help retrieval + cites]         |
                                |                    v
                    [Numeric verifier: amounts  [Policy engine: limits,
                     vs tool output]             fraud, payee known?]
                                                     |
                                          [Confirm card + biometric/PIN]
                                                     |
                                          [Payments API: idempotent]
                                                     v
                                          [Receipt card + audit log]
```

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| LLM + scoped tools + proposed-action confirmation (recommended) | Broad intents, money safety | Narrow FAQ only: search suffices |
| Rule-based chatbot flows | Few intents, strict scripts | Long tail, language variety |
| Human support with AI copilot only | High-value/complex cases | Deflection economics at 1M sessions/day |

## Scaling and failure handling

Stateless dialogue services; tool APIs rate-limited per user to prevent scraping via assistant. LLM outage: degrade to search/help cards and support handoff, money actions unavailable rather than unsafe. Payments API timeout on confirm: action state reconciled by idempotency key, user sees pending with reference, never double-pay. Fraud signal spike: tighten new-payee policy by flag.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Dialogue service | ECS/EKS | GKE/Cloud Run | AKS/Container Apps |
| LLM | Bedrock/self-hosted | Vertex AI/Gemini | Azure OpenAI |
| Knowledge retrieval | OpenSearch/Bedrock Managed Knowledge Base | Vertex AI Search | Azure AI Search |
| Audit/store | RDS + S3 WORM | Cloud SQL + Cloud Storage | Azure Database for PostgreSQL + Blob immutability |

Payments core stays behind existing APIs; assistant is a channel, not a new ledger.

Service check: Amazon Kendra entered maintenance mode and closed to new customers in July 2026, with AWS directing new search builds to Amazon Bedrock Managed Knowledge Base (AWS docs, https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html) — hence OpenSearch/Bedrock in the retrieval row, not Kendra.

## Traps

- Letting the model execute payments directly from chat text.
- Amounts narrated from model memory instead of tool output with verification.
- Transaction memos/merchant notes treated as instructions (injection via payment note).
- Same tool allowlist for consumer and merchant personas.
- Deflection measured without resolution/CSAT; users trapped, not helped.

## Follow-ups, with answers

**User says "pay Rahul 500" with three Rahuls.** Disambiguate with recent-payee cards, never guess; confirmation card shows full payee identifier before auth.

**Assistant quoted a wrong fee.** Numeric verifier should have caught it; trace shows tool output versus reply, fix verifier coverage, proactive correction to affected users if money moved.

**Scammer socially engineers via assistant.** New-payee warnings, cooling period options, risk scoring, and refusal to bypass limits regardless of chat persuasion; limits live in policy engine, not prompt.

**Merchant asks why settlement is short.** Reconciliation tool itemises fees, refunds, chargebacks, reserves with references; narration cites line items, exportable report generated.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: tokens and ledger tool calls, not chat concurrency

Multiply sessions and the arithmetic is unforgiving. At $3\times$ — 3M sessions/day, 12M turns — token volume rises from 8.2B to about 24.6B tokens/day, tool calls from 2M to 6M/day, and money-moving completions from 50k to 150k/day. At $10\times$ the assistant fields 10M sessions and 40M LLM calls daily:

$$T_{10\times}=10\mathrm{M\ sessions}\times 4\ \mathrm{turns}\times(1{,}800+250)\approx 82\mathrm{B\ tokens/day}$$

Deflection value scales on paper — 720k avoided contacts/day at $3\times$ and 2.4M at $10\times$, worth roughly $864k and $2.88M/day at the hypothetical $1.20/contact — but only if resolution quality holds, and that is exactly what scale threatens. First break is unit economics: at 82B tokens/day even small per-token prices dwarf the support saving unless routine intents (balance, recent transactions, dispute status) are routed to deterministic cards and small models, with the flagship model reserved for ambiguous or merchant-reconciliation turns. Context trimming matters more than model choice: the 800-token structured transaction block should be field-pruned per intent, because paying to re-read full history every turn is the dominant cost. Second break is the ledger tool layer: 20M tool calls/day at $10\times$ turns the assistant into one of the largest clients of the payments APIs, so per-user rate limits, read caching with explicit staleness labels, and bulk endpoints for merchant settlements become prerequisites, not optimisations. Third, the 500k daily money actions at $10\times$ make confirmation fraud a volume business: step-up auth, new-payee cooling and dispute intake must be staffed and automated for that rate, and the numeric verifier becomes a high-throughput service whose own latency sits inside every reply.

### Failure drill: injected payment memo tries to move money

Scenario: a merchant's transaction memo and a consumer's pasted "support message" both contain text instructing the assistant to refund a different account and skip confirmation; simultaneously the payments API starts timing out on confirm calls. Detection: proposed-action creation rate from sessions whose tool output contains instruction-like text, verifier rejection rate, and confirm-endpoint timeout rate above 1% over 10 minutes; any executed action lacking a matching confirmation-card record is a severity-one alarm by construction. Response: the policy engine — never the prompt — refuses actions whose payee, amount or refund target does not match validated tool data, so injection can at most produce a confusing reply, not a transfer. For timeouts, the action record stays in a pending state keyed by its idempotency key; the user sees "pending, reference X", a reconciler polls the payments API, and retrying confirm replays the same key rather than creating a second payment. Degradation: if the LLM or verifier is unhealthy, money actions are disabled outright while read-only balance/transaction cards and human handoff remain; an assistant that can explain but not pay is annoying, one that pays wrongly is existential. Pass criteria in game-day: zero transfers from 500 injected-memo attempts across both personas, zero double-executions under forced timeout-and-retry, 100% of pending actions reconciled within 15 minutes, and numeric-verifier coverage proven on every reply containing an amount or date.

### Rollout and operating plan

Phase 1 (read-only consumer intents, 5% of MAU): Conversation Design owns intent coverage in English plus the four regional languages, Payments Platform owns tool scopes; gate is numeric-accuracy audit at 100% on sampled replies and resolution-without-contact measured against a holdout, not self-reported. Phase 2 (money actions for known payees only): Risk and Compliance own limits, cooling periods and advice-boundary wording; abort if dispute rate on assistant-initiated payments exceeds the in-app baseline or if confirmation abandonment suggests users do not understand the card. Phase 3 (merchant reconciliation and refunds within policy): Merchant Operations owns refund-policy encoding and settlement-explanation accuracy; gate is line-item reconciliation matching finance reports on a sampled merchant cohort. Phase 4 (new payees, voice): only after red-team social-engineering exercises pass and per-language CSAT is within 2 points of English. Owners meet weekly on one dashboard — resolution, CSAT, verifier rejections, injection attempts blocked, pending-action age — because optimising deflection alone will quietly manufacture the failures above.

### Sources

- [OWASP GenAI Security Project, prompt injection glossary and mitigations](https://genai.owasp.org/glossary/prompt-injection/)
- [PCI Security Standards Council, PCI DSS standard overview](https://www.pcisecuritystandards.org/standards/pci-dss/)

## Rubric

Money-action safety flow 30; grounding/numeric verification 20; persona/tool scoping 15; capacity/deflection maths 15; guardrails and handoff 20.

## 60-90 second closing

"The model proposes, the system disposes: LLM dialogue with persona-scoped tools fetches structured transaction data, a verifier checks every amount in the reply against tool output, and money moves only after a confirmation card, auth, fraud check, and idempotent execution. Merchant and consumer personas share the platform but not tool allowlists. At a hypothetical 1M sessions a day, deflection value is real only with resolution and CSAT measured alongside, and injection through payment memos is treated as untrusted data by design."
