---
title: Design a Social News Feed
group: Core System Design
order: 10
---
# Design a Social News Feed

> All scale figures are hypothetical teaching numbers.

## Requirements

Home feed mixing followed accounts, groups and recommended posts, ranked (not purely chronological), with cursor pagination that does not repeat or skip items mid-scroll. Actions: like/comment/share/hide ("see less"), which feed ranking signals. Freshness: a followed account's post eligible within seconds; ranking may lag slightly. Out of scope: stories, notifications, ads insertion (mention slot allocation only).

Targets: feed page p95 < 300 ms, availability 99.99% (feed is the home screen), graceful degradation to chronological followed-posts if ranking fails. Consistency is loose except hide/block (must take effect immediately for that user) and privacy (never surface a post the viewer may not see).

## Capacity estimation, step by step

Assume 1B DAU, each loading feed 10 times/day, 20 posts/page: 10B feed requests/day ≈ 116k/s average, 400k/s peak. Each request considers ~1,000 candidates, scores them, returns 20. Scoring 400k × 1,000 = 400M scores/s at peak if done naively per request — impossible in one stage, hence multi-stage ranking: cheap candidate generation and lightweight pre-ranking (in-memory features, simple model) cut 1,000 → 100, heavy model scores 100 → 20. Even then 40M heavy scores/s demands batching, GPU/CPU inference fleets, and caching of user/post features close to rankers.

Writes: 500M posts/day, 20B likes/comments/day. Fan-out-on-write for a median author (200 followers) = 100B inbox writes/day ≈ 1.16M/s — feasible in a sharded wide-column store; celebrity authors (10M+ followers) must be pulled at read time, as in the photo-sharing case. Feature storage: user embeddings 1B × 128 floats × 4 B = 512 GB; post features similar order — in-memory feature store sharded by id.

Feed response: 20 posts × 1 KB metadata = 20 KB; peak egress 400k × 20 KB = 8 GB/s before media (CDN-served).

## API and data model

```http
GET /v1/feed?cursor=<opaque>&limit=20 -> {items:[{post_id, author, media, counts, reason}], next_cursor}
POST /v1/feed/feedback {post_id, action: hide|see_less|report}
```

```sql
posts(id, author_id, created_at, visibility, media_ref, engagement_counters)
feed_inbox(user_id, post_id, author_id, ts)        -- pushed candidates, capped ~2000/user
follows(follower_id, followee_id); blocks/mutes(user_id, target_id)
features: user_embedding, post_embedding, author_affinity(user,author) in feature store
```

Cursor encodes (score, post_id, ranking_snapshot_id) so pagination continues within one ranked snapshot rather than re-ranking per page and repeating items.

## Diagram

```text
Post -> Kafka --+-- fan-out -> feed_inbox (non-celebrity authors)
                +-- indexing/features (embeddings, safety labels)
Feed req -> candidates (inbox + celebrity pull + recommended)
  -> privacy/seen/safety filter -> pre-rank -> heavy rank
  -> diversity re-rank -> hydrate metadata -> page + cursor
Engagement events -> Kafka -> counters, affinity, training data
```

## Architecture

```text
Post created -> Kafka -> fan-out workers -> feed_inbox (non-celebrity authors)
                      -> indexing/feature pipeline (embeddings, quality, safety labels)
Feed request -> candidate generation: inbox + celebrity pull + recommendations
             -> filtering: privacy, blocks, seen, safety
             -> pre-rank (light model) -> rank (heavy model) -> re-rank/diversity
             -> hydrate metadata (cache) -> page + cursor
Engagement events -> Kafka -> counters, affinity features, training data
```

Candidate sources have quotas (e.g. 60% followed, 40% recommended) adjusted by product policy and user controls ("following only" toggle = quota change, not separate system).

## Deep dives

**Ranking funnel.** Stage 1 retrieval: inbox recency, followed authors' recent posts, embedding nearest-neighbours for recommendations (ANN index over post embeddings vs user embedding), trending by region/interest. Stage 2 pre-rank: logistic model on cheap features (author affinity, age, media type, early engagement velocity). Stage 3 rank: gradient-boosted/deep model predicting P(like), P(comment), P(share), P(hide) combined into a value score with explicit weights — hides and reports weighted heavily negative. Stage 4 re-rank: diversity (not 10 posts from one author), freshness injection, ads slots, seen-post demotion. Latency budget split: retrieval 50 ms, pre-rank 20 ms, rank 80 ms, hydration 50 ms, slack for tail.

**Seen state and pagination.** Record impressions (post_ids shown) in a per-user recent-seen set (Redis/Bloom + store) to avoid repeats across sessions; demote rather than hard-filter so a thin feed still fills. Snapshot cursor prevents the classic bug where new posts inserted at top shift page 2 into duplicates.

**Feedback loops.** Engagement-trained ranking amplifies outrage/clickbait and popular authors (rich-get-richer). Countermeasures: value model includes hide/report and survey-based quality signals, exploration quota for new authors, position-bias correction in training, and guardrail metrics (hide rate, author concentration, session quality) reviewed alongside engagement. State this unprompted — it separates senior answers.

**Privacy and safety filtering.** Visibility checked at candidate generation using author privacy + viewer relationship; blocks/mutes applied before ranking (filtering after ranking leaks through counts and empty slots). Safety labels (graphic, misinformation demotion, age-gating) from classifiers at post creation, refreshed async; takedown propagates via status check at hydration from cache.

**Cold start.** New user: onboarding interest picks, popular-in-region, followed-suggested accounts; ranking features default to priors. New author: exploration impressions to a sample of likely-interested users, early engagement velocity decides wider distribution.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Chronological pull | Simplicity, trust, small graphs | Misses best content; spam floods |
| Push inbox + ranked read (chosen) | Scale, latency, personalisation | Fan-out cost; two paths with celebrity pull |
| Precomputed feed per user (batch) | Very read-heavy, tolerant staleness | Freshness; storage per user; feedback lag |

## Scaling and failure handling

Ranking service timeout → serve pre-rank order; feature store degradation → chronological inbox; candidate source failure → quotas reallocate to surviving sources. Feed must never 500 because recommendations are down. Hot author pull: cache celebrity recent-post lists. Fan-out lag during spikes: inbox staleness bounded, pull path covers followed authors if lag exceeds threshold. Load shedding: reduce candidates scored (1,000 → 200) before adding latency.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Feed/ranking compute | EKS + SageMaker | GKE + Agent Platform (formerly Vertex AI) | AKS + Azure ML |
| Inbox/feature store | DynamoDB + ElastiCache | Bigtable + Memorystore | Cosmos DB + Azure Managed Redis |
| Stream | MSK/Kinesis | Pub/Sub/Dataflow | Event Hubs |
| ANN retrieval | OpenSearch k-NN | Agent Platform Vector Search | Azure AI Search |
| Media | S3 + CloudFront | Cloud Storage + CDN | Blob + Front Door |

## Traps

- Re-ranking every page; duplicates/skips while scrolling.
- Privacy filtering after ranking.
- Optimising clicks only; hide/report and quality unmeasured.
- Fan-out-on-write for celebrities; pull for everyone (read melts).
- No fallback when ranking/features fail.
- Training on raw engagement without position-bias correction.

## Follow-ups, with answers

**"Following" chronological tab?** Same candidates, quota 100% followed, sort by time; cheap to offer, builds trust.

**How fresh is a viral post?** Engagement velocity features update via streaming counters (seconds); candidate injection from trending source within ~1 minute.

**Measure ranking quality offline?** Replay logged impressions with logged propensities, plus interleaving/A-B online; offline metrics alone mislead due to feedback loops.

**User hides a post — immediate effect?** Hide writes to user filter set checked at candidate generation; also a strong negative training signal for that author/topic for this user.

**Ads in feed?** Reserved slots in re-rank with auction candidates scored on value + revenue; frequency caps and separation rules; organic ranking unchanged.

## Deep dive — sensitivity, failure drills and operating plan

### What triples, what breaks

Take the stated peak as the unit: $400{,}000$ feed requests/s, $100$ heavy-model candidates after pre-ranking, $20$ KB of metadata per page, and roughly $1.16$ million inbox writes/s from ordinary authors. Heavy scoring therefore starts at $40$ million scores/s and metadata egress at $8$ GB/s. A $3\times$ session surge — a major live event, not $3$ billion new users — implies $1.2$ million requests/s, $120$ million heavy scores/s, $24$ GB/s before media, and, if posting rises in proportion, about $3.5$ million inbox writes/s. The first wall is inference queueing inside the $80$ ms ranking slice: batching efficiency improves briefly, then p95 latency climbs because every request still waits for its slowest feature shard. Feature-store hot keys for a few viral posts are second; the wide-column inbox, being partitionable by recipient, is comparatively comfortable.

At $10\times$, the arithmetic stops being a capacity purchase and becomes a product change:

$$
R_{10}=4.0\times10^{6}\ \mathrm{req/s},\qquad
H_{10}=R_{10}\times100=4.0\times10^{8}\ \mathrm{heavy\ scores/s},\qquad
E_{10}=80\ \mathrm{GB/s}
$$

Even cutting heavy candidates from $100$ to $30$ leaves $120$ million scores/s. User embeddings would not grow if sessions rather than people multiplied, which is the useful distinction: storage stays near $512$ GB, while compute, seen-state writes and impression logging grow tenfold. Impression logging is the quiet casualty — $4$ million pages/s $\times 20$ posts is $80$ million impression records/s before likes are counted, so training-data ingestion and the recent-seen store need sampling or aggregation long before the inbox does. The planned degradation ladder is therefore candidate count first ($1{,}000\to300\to200$), then heavy-model depth, then recommended-source quota, preserving followed-account freshness and privacy filtering throughout.

### Drill: a ranking deploy that learns to love outrage

Quarterly, inject a shadow model whose hide/report weight is accidentally ten times too small into $1\%$ of traffic in one region during a simulated celebrity-post spike. Detection is not engagement rising — that is expected and misleading — but hide rate per $1{,}000$ impressions exceeding its seven-day same-hour baseline by $25\%$ for ten minutes, report rate doubling, and author-concentration (share of impressions from the top $0.1\%$ of authors) crossing its guardrail while p95 stays deceptively healthy. The ranking on-call freezes model promotion, the feed SRE shifts the canary cohort back to the previous model snapshot, and candidate quotas temporarily favour followed accounts over recommendations. Rollback is complete only when hide rate returns within $5\%$ of baseline and the snapshot cursor proves no user received a mixed-model page sequence. Any post whose safety label changed during the drill is rechecked at hydration rather than trusted from cache.

### Rollout and ownership

A new ranker ships as: offline replay owned by the ranking lead; shadow scoring with no user-visible effect, owned by ML platform; $0.1\%$, $1\%$ and $10\%$ canaries gated jointly by ranking, trust-and-safety and feed SRE; then regional expansion. Success requires p95 below $300$ ms, no privacy-filter regressions in sampled audits, hide/report rates no worse than control, and meaningful-interaction gains that survive position-bias correction. Abort on any confirmed privacy leak, a sustained $10\%$ relative hide-rate increase, fan-out lag above $60$ s for ordinary authors, or inference cost per $1{,}000$ pages rising $20\%$ without quality gain. Product owns the value weights; nobody tunes them during an incident to make a graph look better.

### A note on candidate quotas under stress

Quota policy is where capacity and editorial judgement collide. If recommended candidates are cut first during a surge, the feed becomes safer and cheaper but also narrower, and new authors lose the exploration impressions that keep the graph from fossilising. Reserve a small exploration slice even in degraded mode, funded by trimming heavy candidates for users with abundant followed content. Conversely, a user who follows twelve accounts needs recommendations to fill a page at all. Measure degraded-mode quality separately by follow-graph density; a global average will hide the cold-start users whom load shedding hurt most.

### Sources

- [Meta Engineering, News Feed ranking powered by machine learning](https://engineering.fb.com/2021/01/26/core-infra/news-feed-ranking/)
- [Meta Engineering, client-side ranking for feed stories](https://engineering.fb.com/2016/10/20/networking-traffic/client-side-ranking-to-more-efficiently-show-people-stories-in-feed/)

## Rubric and closing

Rubric: requirements/degradation (15), capacity incl. scoring funnel maths (25), candidate generation + hybrid fan-out (20), ranking stages and feedback loops (20), pagination/seen/privacy (10), failure fallbacks (10).

Closing: "Candidates come from a pushed inbox for normal authors, pull for celebrities, and embedding retrieval for recommendations; then a funnel — filter, pre-rank, heavy rank, diversity re-rank — fits 1,000 candidates into a 300 ms page at 400k requests a second. Pagination runs inside a ranked snapshot so scrolling never repeats, privacy and blocks filter before ranking, and every stage has a dumber fallback so the feed degrades to chronological instead of erroring. Engagement is the objective only with hide/report and quality guardrails beside it."
