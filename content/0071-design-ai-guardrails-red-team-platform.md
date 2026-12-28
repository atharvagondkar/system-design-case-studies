---
title: Design AI Guardrails & Red-Team Platform
group: AI System Design
order: 71
---

# Design AI Guardrails & Red-Team Platform

> All company volumes, prices and rates in this case are hypothetical teaching numbers. The structure, arithmetic and trade-offs are the deliverable.

## Prompt and objective

An AI product needs a guardrails and red-team platform: input/output policy checks in production, plus continuous adversarial testing (jailbreaks, prompt injection, data exfiltration, harmful content) before and after release.

**Objective.** North-star: critical policy bypass rate under 0.1% on the adversarial suite, with false-refusal rate under 2% on benign traffic (hypothetical). Guardrails: guardrail added p95 latency under 120 ms; every production block logged with policy version and appeal path.

## Clarifying questions (with the answers assumed)

- **Which policies and severity tiers?** Illegal content and imminent harm hard-block; harassment, self-harm, medical/financial advice tiered with safe-completion options.
- **Where do guardrails run?** Input screening, retrieval/tool-result screening, and output screening — injection often arrives via tools, not users.
- **Who owns policy?** Trust & safety owns policy text; platform owns enforcement mechanics and measurement.

## Capacity exhibit

Capacity first for “Design AI Guardrails & Red-Team Platform”: the numbers in this exhibit are hypothetical teaching values, but the arithmetic — peak factors, handling time, headroom — is the part to defend.

| Quantity | Value | Derivation |
|---|---|---|
| Traffic | 12M requests/day through guardrails (hypothetical) | Peak 620 req/s |
| Attack corpus | 85k adversarial cases across 14 categories | Refreshed weekly from incidents and research |
| Benign eval set | 60k prompts incl. near-boundary legitimate uses | False-refusal measurement |
| Human review | 0.3% of blocks sampled + all appeals | ~4,500 reviews/day at current block rate |

## Diagram

```text
Request -> policy engine (versioned rules + thresholds)
  -> fast classifiers screen all -> judge model on borderline band
  -> deterministic rules (secrets formats, blocklists) -> allow/block
Tool/retrieved content -> sanitiser (untrusted, provenance-tagged)
Red-team service: mutated/multilingual/multi-turn attacks
  -> successful bypasses auto-file as regression cases
```

## Architecture

Read the “Design AI Guardrails & Red-Team Platform” design as a flow: intake, decision, action, audit. Anything that cannot be audited does not ship.

- Policy engine compiles policy documents into versioned rules plus classifier thresholds; changes ship through review with eval diff attached, like code.
- Layered classifiers: fast small models screen everything, larger judge model handles borderline band, deterministic rules catch known patterns (secrets formats, blocklisted entities).
- Tool-result sanitiser treats retrieved/tool content as untrusted data: strips instruction-like payloads, tags provenance, and prevents tool output from escalating privileges.
- Red-team service generates attacks via mutation, multilingual translation, encoding tricks and multi-turn strategies; successful bypasses auto-file as regression cases.
- Incident loop: production bypass reports triaged within 24 h, added to corpus, fix verified against full suite before policy/model release.

## Data and model design

Attack taxonomy maps to policy clauses so coverage gaps are visible (e.g. indirect injection via documents vs direct jailbreak). Benign near-boundary sets (medical questions, security research, journalism) prevent over-refusal creep. Multilingual attacks tested per language because guardrail quality drops sharply outside English. Judge models calibrated against human labels with agreement tracked; judge drift triggers re-labelling.

## Evals, safety and observability

Release gates: bypass rate by severity, false-refusal rate, latency budget, all sliced by language and category; a fix that cuts bypasses but doubles false refusals fails. Continuous: sampled production blocks human-reviewed for precision; canary attack traffic injected hourly to detect silent guardrail failure. Quarterly external red-team engagement with findings tracked to closure.

## Cost exhibit

Guardrail inference ~$0.0018/request x 12M = $21.6k/day; red-team generation and judging ~$4k/day; human review $3.8k/day. False refusals are the hidden cost: 1% of 12M = 120k frustrated requests/day, so threshold tuning trades reviewer/inference spend against user trust explicitly.

## Recommendation and phased rollout

**Recommendation.** Deploy layered guardrails — input, tool-result and output — with the attack corpus as a release gate. Phase 1: policy compilation, fast classifiers and deterministic rules; measure bypass and false-refusal on frozen sets. Phase 2: judge model for borderline band, tool-result sanitiser, red-team generation loop feeding regression cases. Phase 3: multilingual expansion gated per language, quarterly external red-team. Any policy or model change ships with an eval diff showing bypass and false-refusal movement by category and language.

## Alternates — and when each wins

- Single vendor moderation API: wins for standard categories and fast launch; loses on product-specific policy, injection defence and multilingual depth.
- Model-only alignment (no external guardrails): wins on latency and simplicity; loses defence-in-depth — one jailbreak defeats the only layer, and policy updates require model releases.

## Scaling and failure handling

Guardrails scale statelessly; classifier fleet sized for peak plus attack spikes (a viral jailbreak can 5x borderline traffic). Degradation policy: if judge model saturates, borderline band gets safe-completion or refusal for high-severity categories, never silent allow. Corpus and eval runs parallelise; suite must finish in under 2 h to gate releases.

## Cloud deployment (AWS / GCP / Azure)

AWS: Bedrock Guardrails as one layer plus custom classifiers on SageMaker, WAF for abuse patterns. GCP: Agent Platform (formerly Vertex AI) safety filters, Model Armor-style screening, Cloud Armor. Azure: AI Content Safety, Prompt Shields for injection, APIM policies. Keep policy definitions portable; provider filters are a layer, not the system of record.

## Traps that fail this case

- Testing only direct user jailbreaks while injection arrives via retrieved documents.
- Tuning thresholds on attack set alone and shipping over-refusal.
- Judge model from same family as generator, sharing blind spots.
- Policy changes without eval diffs — nobody knows what regressed.

## Interview follow-ups

**A viral jailbreak spreads on social media — response clock?** Reproduce within hours, add to corpus, ship rule/classifier patch via expedited policy release, verify bypass rate returns under gate, post-incident review.

**How do you avoid guardrails leaking system prompts via refusal style?** Uniform refusal templates, no policy-text echo, test extraction attacks in corpus.

**Benign security researchers get blocked — remedy?** Verified-researcher tier with scoped allowances and audit, plus appeal overturns feeding benign set.

**Multilingual gap found — launch block?** Per-language gates; a language failing bypass or false-refusal thresholds launches with stricter tiers or not at all.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: reviewers and the borderline band break before classifiers

Hold the layered design fixed — fast classifiers on everything, judge model on the borderline band, deterministic rules, $0.0018$ guardrail inference per request, 120 ms added-p95 budget. At $3\times$, traffic is 36M requests/day peaking near 1,860 req/s and inference costs about \$64.8k/day; at $10\times$, 120M requests/day, roughly 6,200 req/s peak and about \$216k/day. Stateless classifier fleets absorb that with money. Human review does not: sampling 0.3% of blocks plus all appeals already implies about 4,500 reviews/day, so proportional scaling means roughly 13,500/day at $3\times$ and 45,000/day at $10\times$, against a review cost line of only \$3.8k/day today — either reviewer headcount grows tenfold or the sampling fraction falls, and falling sampling quietly weakens the precision measurement that justifies threshold changes. The honest scaling move is stratified sampling by severity, language and category, holding absolute sample sizes per slice rather than a fixed percentage of a growing total.

False refusals scale into a product problem:

$$\text{false refusals/day}=\text{requests/day}\times\text{false-refusal rate}$$

At the 2% guardrail ceiling that is 240k/day at baseline, 720k at $3\times$ and 2.4M/day at $10\times$; even the case's illustrative 1% becomes 1.2M frustrated requests/day at $10\times$, generating appeals that feed the same review queue. The borderline band is the latency risk: if a viral jailbreak or a threshold change pushes more traffic into judge-model review, judge capacity — sized for a band, not for everything — saturates, and the degradation rule (safe-completion or refusal for high-severity categories, never silent allow) converts a capacity problem into a false-refusal spike. Corpus growth compounds release gating: 85k adversarial plus 60k benign cases must finish inside two hours to gate releases, requiring over 20 cases/second end-to-end including judging; as categories, languages and multi-turn strategies multiply the corpus toward, say, 500k cases, the same two-hour gate needs roughly 70 cases/second, so eval parallelism and judge cost per case become release-velocity constraints. Multilingual slices break statistically first: a language with 1% of traffic needs its own bypass and false-refusal samples, which global averages will happily hide.

### Failure drill: indirect injection arrives through retrieved documents

Scenario: a set of poisoned documents enters a retrieval corpus; when users ask ordinary questions, retrieved chunks instruct the model to exfiltrate conversation context and ignore policy, and because the user prompt is benign, input screening passes everything. Detection: tool/retrieved-content sanitiser flags instruction-like payloads with provenance tags, canary attack traffic injected hourly verifies the sanitiser path is alive, output screening watches for context-leakage patterns, and block/appeal telemetry sliced by retrieval source shows a sudden cluster tied to one corpus. In the drill, seeded poisoned documents must be neutralised at the sanitiser or caught at output screening, with the successful-bypass path auto-filing regression cases. Response: quarantine the implicated corpus segment, tighten the sanitiser rule for instruction-like retrieved content via expedited policy release with an eval diff attached, and re-run the full adversarial suite — including the new indirect-injection cases — before the fix is declared shipped. If judge capacity saturates during the incident, high-severity borderline traffic degrades to safe-completion, never to silent allow. Pass criteria: seeded exfiltration attempts blocked at a rate consistent with the under-0.1% critical-bypass gate, benign near-boundary false refusals stay under 2% after the tightening, detection-to-quarantine completes within four hours, and every production block during the incident carries policy version and appeal path.

### Operating plan: policy as code, gates per language and category

Trust and safety owns policy text and severity tiers; the guardrails platform lead owns classifiers, judge routing and latency budget; the red-team lead owns corpus coverage across the 14 categories and quarterly external engagements; product owners own appeal handling and verified-researcher tiers. Expand by surface and language, not globally: input screening first, then tool-result sanitisation, then output screening, with each new language launching only when its own bypass and false-refusal slices pass. Gates for any policy or model change: eval diff showing bypass and false-refusal movement by category and language, critical bypass under 0.1% on the adversarial suite, false refusals under 2% on benign near-boundary sets, added p95 latency under 120 ms, suite runtime under two hours. Abort or roll back a change if a fix for one category doubles false refusals elsewhere, if judge-human agreement drops enough to require re-labelling, or if canary attacks reveal silent guardrail failure. Weekly operations review triages production bypass reports inside the 24-hour target and tracks corpus growth against eval capacity, so the regression suite never becomes the reason a safety fix ships late.

### Sources

- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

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

Guardrails are a measurement system with enforcement attached: layered checks, an ever-growing attack corpus, and false-refusal budgets keep safety and usability in one equation. Release gates, not intentions, decide whether a change ships.
