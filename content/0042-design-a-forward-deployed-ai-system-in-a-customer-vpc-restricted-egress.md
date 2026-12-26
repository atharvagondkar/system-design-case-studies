---
title: Design a Forward-Deployed AI System in a Customer VPC (Restricted Egress)
group: Core System Design
order: 42
---
# Design a Forward-Deployed AI System in a Customer VPC (Restricted Egress)

> Lens: none (Core)

> Company numbers are hypothetical teaching data, not internal or leaked figures.


## Prompt

You are the system design lead facing this situation: **Design a Forward-Deployed AI System in a Customer VPC (Restricted Egress)**. The interviewer wants a decision, not a survey: clarify, structure, quantify with labelled hypothetical numbers, recommend, and defend the trade-off under follow-ups.

## Clarifying questions to ask first

- Who is affected, how many, and what does success look like in one metric plus one guardrail?
- What is the time horizon and what is explicitly out of scope?
- What data exists today, and where is it known to lie?
- What constraints are hard: budget, latency, regulation, team size, existing contracts?

## Structure

1. **Frame** — restate the problem as an outcome gap with a measurable baseline.
2. **Segment** — split users/requests by value and risk; the average hides the decision.
3. **Options** — at least three: do nothing/minimal, the recommended path, and the aggressive path.
4. **Economics** — cost per successful outcome, not cost per attempt; include human review and failure cost.
5. **Risk and guardrails** — worst credible failure, detection, rollback, owner.
6. **Rollout** — smallest measurable launch, eval gate, expansion criteria, kill criterion.

## Model solution outline

Start from the metric tree: primary outcome, input metrics you control, guardrails you must not break. Hypothetical sizing example (labelled teaching numbers): if 100,000 monthly users hit this flow and 8% fail today, that is 8,000 failures; halving failure at a fully-loaded cost of 2 units per attempt costs 200,000 units to save 4,000 failures — 50 units per saved failure. Compare that with the value of a saved failure before recommending anything. Sensitivity-check the two numbers that flip the decision and say so out loud.

Then design the intervention in layers: deterministic rules for the known-safe slice, model/AI for the ambiguous middle, human review for the high-stakes tail. Each layer needs an eval set, a quality bar, and monitoring that would catch silent degradation — acceptance rate alone lies, so pair it with outcome and complaint metrics.

## Alternate solutions

- **Minimal / rules-first** — wins when volume is low, stakes are high, or data is thin; loses on coverage and maintenance.
- **Platform / build-for-reuse** — wins when three or more teams share the problem; loses on time-to-first-value.
- **Buy / partner** — wins when the capability is undifferentiated and time matters; loses on unit cost at scale and roadmap control.
State the evidence that would switch you between these.

## Scaling

At 10x: unit cost, latency tail, and review-queue capacity break first — automate triage, cache, and tier by risk. At 100x: data freshness, abuse, and organisational ownership break — you need platform guardrails, budgets per team, and evals in CI, not heroics.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Model serving | Bedrock / SageMaker | Vertex AI / Gemini Enterprise | Microsoft Foundry / Azure OpenAI |
| Retrieval | OpenSearch / Kendra | Vertex AI Search | Azure AI Search |
| Orchestration | Step Functions / Lambda | Cloud Run / Workflows | Container Apps / Functions |
| Observability | CloudWatch / X-Ray | Cloud Monitoring / Trace | Azure Monitor / App Insights |
| Identity & policy | IAM / SCPs | IAM / VPC-SC | Entra ID / Azure Policy |

Pick based on data gravity and existing identity, not feature checklists; keep the eval and prompt layer portable.

## Traps

- Solving the stated symptom without checking the baseline or segment mix.
- Quoting model quality without cost per successful outcome.
- No guardrail metric, no rollback, no owner for silent degradation.
- Treating hypothetical numbers as facts instead of labelled assumptions.

## Follow-up questions

- What metric would make you kill this after launch?
- Where does a human stay in the loop, and what does that cost at 10x?
- How do you eval this before launch and monitor it after?
- What breaks first at 10x and 100x?
- Build, buy, or partner — and what flips the answer?

## Rubric

- **Structure and framing** — 20 pts
- **Quantification and economics** — 25 pts
- **Solution depth and trade-offs** — 25 pts
- **Risk, evals and guardrails** — 15 pts
- **Communication and recommendation** — 15 pts

## 60-90 second closing

"My recommendation is the layered path: rules for the safe slice, AI for the ambiguous middle, humans for the high-stakes tail, launched behind an eval gate with [primary metric] and [guardrail] reviewed weekly. The decision flips if [flip condition]. The first thing I would validate this week is [cheapest falsifying experiment]."
