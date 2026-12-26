---
title: Design a Recommendation System (For-You Feed)
group: Core System Design
order: 33
---
# Design a Recommendation System (For-You Feed)

> Hypothetical teaching numbers for case 33; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design the ranked feed for a short-video app: each open returns a personalised sequence, refreshed as the user watches, skips, likes, and follows. Objective: maximise satisfied watch time per session subject to guardrails on reports, repetitive content, and creator diversity. Constraints: first video must start in under 1 second; ranking decision budget 150 ms p95; new users and new videos (cold start) are a large share; the system must not amplify borderline content even if it retains.

## Clarifying questions, with assumed answers

- Catalogue size and upload rate? Assume 500M videos, 5M uploads/day, most never exceeding 100 views.
- Session shape? Assume 100M DAU, 30 videos watched per session, 2 sessions/day.
- Signals available? Watch time, completion, rewatch, skip speed, like, share, follow, report, plus content embeddings from audio/vision/text.
- Is watch time the objective or a proxy? Proxy; optimise predicted satisfied watch with explicit penalties, validate by holdout.

## Capacity maths

```text
Feed requests: 100M DAU x 2 sessions x ~6 refills = 1.2B/day  (~14k/s avg, 50k/s peak)
Candidates scored per request: retrieval 2,000 -> light rank 500 -> heavy rank 100 -> slate 30
Heavy model: 100 candidates x 200 features, 150 ms budget -> batched GPU/CPU inference
Events: 100M x 60 interactions/day = 6B events/day (~70k/s, peak 250k/s)
Embedding index: 500M videos x 128 dims x 1 byte (quantised) = 64 GB per replica set
Feature reads: 50k req/s x 500 candidates = 25M feature-vector reads/s (must be in-memory)
```

The 25M reads/s figure kills any design that fetches features per candidate from a remote store at request time; candidate features must be precomputed into the retrieval index or a co-located cache.

## API and schema

```text
GET  /v1/feed?cursor=&session_id=   -> {items:[{video_id, play_url, reason_codes}], next_cursor}
POST /v1/events                     {event_id, user_id, video_id, type, watch_ms, ts, position}
POST /v1/feed/feedback              {video_id, action: not_interested|report|hide_creator}
```

```sql
videos(video_id, creator_id, created_at, duration_ms, language, safety_tier, embedding_ref)
user_state(user_id, interest_vector, recent_video_ids, blocked_creators, updated_at)
interactions(user_id, video_id, type, watch_ratio, ts)  -- append-only event log
item_stats(video_id, impressions, completions, shares, reports, window) -- streaming aggregates
```

Event ingestion is idempotent on event_id; late events (offline mobile) accepted up to 24 h with event-time, not arrival-time, ordering for training.

## Diagram

```text
Events -> feature/embedding pipelines -> quantised ANN index
Feed req -> retrieval (2,000: two-tower, followed, trending, fresh)
  -> safety filter -> light rank (500) -> heavy rank (100)
  -> value model -> diversity re-rank -> slate of 30
Watch/like/share/report events -> training + online features
```

## Architecture

Three-stage funnel. Retrieval (candidate generation) merges several sources: two-tower embedding nearest neighbours over the quantised index, followed-creator recent uploads, trending by region/language, fresh-upload exploration pool, and similar-to-last-liked. Each source returns a few hundred; union is deduplicated and safety-filtered. Light ranking, a small gradient-boosted or shallow model with cheap features, cuts 2,000 to 500. Heavy ranking, a multi-task neural model, predicts P(complete), P(like), P(share), P(follow), P(report), expected watch ratio; a value model combines them:

```text
score = 1.0*E[watch_ratio] + 2.0*P(share) + 1.5*P(follow) + 0.5*P(like)
        - 8.0*P(report) - 0.3*repetition_penalty - freshness_decay
```

Weights are product decisions tuned by experiment, not learned end-to-end, so policy can move them. Re-ranking then builds the slate: diversity constraints (no more than 2 consecutive same creator/topic), exploration slots (roughly 10% fresh or uncertain items), and position-bias-aware ordering. Serving is stateless rankers behind a gateway; user interest vectors update in near-real-time from the event stream (a like changes the next refill, not tomorrow's batch). Training uses logged impressions with position and slate context to correct selection bias; features are point-in-time correct from the feature store to avoid leakage.

Cold start: new user gets popularity-by-locale plus diverse topic probes, and the interest vector moves fast for the first 50 interactions (higher learning rate). New video enters the exploration pool with a guaranteed test audience (for example 200-500 impressions matched by topic embedding); promotion depends on completion rate versus topic baseline, which gives every upload a fair, bounded trial.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| Funnel: retrieval + heavy ranker (recommended) | Large catalogue, latency budget tight | Small catalogue where scoring everything is feasible |
| Single end-to-end transformer over history | Rich sequential signal, huge compute budget | Interpretability, policy control, cost per request |
| Pure popularity / editorial | Launch, tiny catalogue, trust-first surface | Retention at scale; no personalisation moat |

## Scaling and failure handling

Index sharding by video_id hash with replicas per region; embedding updates are versioned so a bad model deploy can roll back index and ranker together. If heavy ranker times out, serve light-ranker order; if retrieval fails, serve trending cache — the feed must never be empty. Event pipeline lag degrades personalisation gracefully; monitor feature staleness as an SLO. Feedback loops: popularity bias is countered by exploration budget and by training with inverse-propensity weighting; audit creator exposure concentration weekly.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Retrieval index | OpenSearch k-NN / custom on EC2 | Agent Platform Vector Search | Azure AI Search |
| Ranking serving | SageMaker / EKS GPU | Agent Platform (formerly Vertex AI) / GKE | Azure ML / AKS |
| Event stream | Kinesis / MSK | Pub/Sub + Dataflow | Event Hubs |
| Feature store | SageMaker Feature Store | Agent Platform Feature Store (V2, not legacy) | Azure ML feature store |

The portable parts are the event schema and value-model weights; keep them out of any vendor's proprietary ranking service.

## Traps

- Optimising raw watch time and discovering outrage retains best; guardrails must be in the score, not a dashboard.
- Training on clicks without position bias correction; the model learns to love slot 1.
- Feature leakage: using aggregate stats computed after the impression as training features.
- No exploration budget, so new creators never break in and the catalogue calcifies.
- Fetching per-candidate features remotely at 25M reads/s.

## Follow-ups, with answers

**How do you know a ranking change is good?** Offline replay for sanity, then A/B with user-level randomisation, primary metric satisfied watch time, guardrails reports/session and 7-day retention; pre-register minimum detectable effect so noise is not shipped.

**A harmful video is going viral before moderation.** Safety tier gates retrieval, not just ranking: borderline items are capped in exploration until reviewed; a kill switch removes a video_id from all indexes within minutes via tombstone propagation.

**Latency p95 creeps to 300 ms.** Profile by stage; usual culprits are feature fetching and oversized heavy-rank candidate set. Cut candidates 500 to 300, cache user features at the ranker, quantise the model; measure quality loss per millisecond saved.

**Users say the feed feels repetitive.** Repetition penalty in re-ranking, topic-level fatigue from recent slate, and a diversity metric in the experiment guardrails; check whether exploration slots were silently squeezed by a score change.

## Rubric

Funnel architecture and latency budget 25; capacity maths 20; value model and guardrails 20; cold start and exploration 15; training bias/leakage handling 10; failure degradation 10.

## 60-90 second closing

"A three-stage funnel: multi-source retrieval over a quantised embedding index, a light ranker, then a multi-task heavy ranker whose predictions feed an explicit value model with report and repetition penalties. At a hypothetical 50k requests per second peak, candidate features must be precomputed and co-located, or the 150 ms budget is fiction. Cold start is handled by guaranteed exploration impressions for new videos and fast-moving interest vectors for new users. The metric is satisfied watch time under guardrails, proven by holdout experiments, not by offline AUC alone."
