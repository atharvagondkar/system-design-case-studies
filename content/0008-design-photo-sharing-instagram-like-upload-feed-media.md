---
title: Design Photo Sharing (Instagram-like Upload & Feed Media)
group: Core System Design
order: 8
---
# Design Photo Sharing (Instagram-like Upload & Feed Media)

> Hypothetical teaching numbers throughout.

## Requirements

Users upload photos (and short videos), follow accounts, and scroll a home feed of followed accounts' posts plus recommended content. Core flows: upload with filters/caption, feed read, profile grid, like/comment, follow/unfollow. This case focuses on media upload/storage/delivery and feed assembly; ranking quality is covered by the recommendation case.

Non-functional: upload must feel instant (resumable, progress, post appears immediately for the author), feed p95 < 300 ms, images served at device-appropriate resolution from CDN, and durability of originals — losing a user's photos is unforgivable. Availability over strict consistency: a like count off by a few, or a post appearing seconds late in followers' feeds, is fine.

## Capacity estimation, step by step

Assume 500M DAU, 100M uploads/day. Average original photo 3 MB → ingest 300 TB/day ≈ 3.5 GB/s average, ~10 GB/s peak. That number kills any design where uploads pass through app servers synchronously: clients upload directly to object storage via pre-signed URLs. Each upload spawns derivatives: thumbnail 150px (~15 KB), feed 1080px (~250 KB), full 2048px (~800 KB), plus WebP/AVIF variants — call it ~1.5 MB of derivatives per photo. Storage growth: (3 + 1.5) MB × 100M/day = 450 TB/day; with replication/erasure coding overhead ~1.4x, ~630 TB/day of raw capacity.

Feed reads: 500M DAU × 20 feed loads/day = 10B reads/day ≈ 116k/s average, 400k/s peak. Each feed page returns ~20 post metadata records (~1 KB each) = 20 KB, so metadata egress at peak ≈ 8 GB/s — cacheable and shardable, but the image bytes dwarf it: a session viewing 100 images at 250 KB = 25 MB/user/day; 500M users → 12.5 PB/day of image egress, ~1.2 Tbps average.

Metadata: posts table grows 100M rows/day; likes at, say, 5B/day are the write-heavy part — counters must be sharded/approximate, not row updates on the post.

## API and data model

```http
POST /v1/uploads:initiate {content_type, size, sha256} -> {upload_id, presigned_put_url}
POST /v1/posts {upload_id, caption, location?} -> 201 {post_id, status:"processing"}
GET  /v1/feed?cursor=... -> [{post_id, author, media:[{w,h,url}], like_count, ...}]
POST /v1/posts/{id}/like   (idempotent per user)
```

```sql
users(id, handle, follower_count, following_count)
follows(follower_id, followee_id, created_at)  -- sharded by follower_id
posts(id, author_id, caption, media_id, created_at, status)  -- sharded by author_id
media(id, owner_id, original_key, derivatives JSONB, width, height, blurhash)
likes(post_id, user_id)  -- sharded by post_id; counts via sharded counters + cache
feed_inbox(user_id, post_id, author_id, ts)  -- materialised for most users
```

IDs are time-ordered (Snowflake-style) so feed ordering and cursor pagination fall out of the id.

## Diagram

```text
Client --presigned PUT--> object storage (originals)
Client -> API -> posts DB -> Kafka post_created
  -> media workers (derivatives, moderation) -> CDN
  -> fan-out workers -> followers' feed_inbox (skip celebrities)
Feed read -> inbox + celebrity pull -> hydrate -> ranked merge
```

## Architecture

```text
Client --presigned PUT--> object storage (originals)
Client --create post--> API --> posts DB --> Kafka "post_created"
Media workers: resize/transcode, blurhash, moderation scan --> derivatives --> CDN
Fan-out workers: push post_id into followers' feed_inbox (skip celebrity authors)
Feed read: API --> feed_inbox (recent ids) + pull celebrity posts --> hydrate
           metadata from cache/DB --> ranked merge --> response (media via CDN URLs)
Likes/comments --> sharded stores + counter aggregation --> cache
```

Upload flow detail: client requests a pre-signed URL, PUTs directly to storage (multipart/resumable for video), then creates the post referencing the upload. The post is visible to the author immediately with a client-side preview; followers see it once derivatives and moderation pass (seconds).

## Deep dives

**Feed fan-out: push vs pull.** Fan-out-on-write: a post from an author with 500 followers writes 500 inbox rows — cheap, feed reads are one indexed query. An author with 50M followers writing 50M rows per post is not cheap and most followers will not open the app today. Hybrid, the industry answer: push for authors below a threshold (e.g. < 100k followers), pull for celebrities at read time and merge. Threshold tuned by cost: write cost per post vs read cost per follower-view.

**Ranking vs chronology.** Even a "following" feed is ranked: candidate generation from inbox + celebrity pull + recommendations, then scoring (affinity, recency, predicted engagement) in a ranking service with a strict latency budget (~50 ms) and fallback to chronological on timeout. Keep this case's focus on plumbing: candidates and hydration must be fast enough that ranking has budget left.

**Media pipeline.** Derivatives generated once, served forever via CDN with immutable URLs (content-hash in path). Choose format by client capability (AVIF > WebP > JPEG) via URL variants, not `Vary` negotiation, for cache efficiency. Blurhash/placeholder in metadata so the feed renders instantly.

**Counters.** Like counts: write like row (dedupe), increment sharded counter (post_id + shard 0..15), aggregate into cache periodically; display approximate counts ("12.4k") so small lag is invisible. Exact counts computed on demand only for the author's analytics.

**Privacy.** Private accounts: follow requires approval; media URLs are signed with short expiry, and CDN checks signature — otherwise a "private" photo URL is guessable/shareable forever. Blocking and story close-friends lists are enforced at candidate generation, not filtered after ranking (which leaks via counts).

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Fan-out-on-write for all | Small follow graphs, read-heavy | Celebrity posts melt writers |
| Fan-out-on-read for all | Write-light, users follow few accounts | Feed read merges hundreds of timelines |
| Hybrid push/pull (chosen) | Real social graphs with celebrities | Two code paths; merge complexity |
| Chronological only | Simplicity, user trust | Engagement; spam floods feed |

## Scaling and failure handling

Upload spike (event-driven): object storage absorbs it; media workers autoscale from queue depth, derivatives for new posts prioritised over reprocessing. Fan-out lag: feed is eventually consistent; author's own post pinned via read-your-write path. CDN or region failure: media URLs are multi-CDN capable; metadata served from regional replicas. A celebrity post going viral: pull-path reads are cached per author (their recent posts list is one hot cache key, replicated).

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Media storage | S3 (+ Glacier for originals) | Cloud Storage | Blob Storage |
| CDN | CloudFront | Cloud CDN/Media CDN | Front Door |
| Metadata DB | DynamoDB / Aurora sharded | Bigtable/Spanner | Cosmos DB |
| Queues/stream | MSK/Kinesis + SQS | Pub/Sub | Event Hubs/Service Bus |
| Media processing | ECS/Lambda + MediaConvert | Cloud Run + Transcoder API | Container Apps + partner/self-hosted transcoding (FFmpeg) |

## Traps

- Uploads proxied through app servers (bandwidth and memory blow up).
- Fan-out-on-write for celebrity accounts.
- Synchronous derivative generation before the post exists.
- Unsigned CDN URLs for private-account media.
- Exact like counters updated on one hot row.
- Serving original 3 MB images to phones on mobile data.

## Follow-ups, with answers

**Stories (24 h ephemeral)?** Separate store with TTL, view-tracking per viewer, fan-out to followers' story trays (ids only); media deleted after expiry, with legal-hold exceptions.

**Explore/recommendations feed?** Candidate generation from embeddings/interest graph, separate from following feed; cold-start via popular-by-region. Ranking case covers depth.

**How do you handle a post reported for abuse?** Report → priority moderation queue → takedown sets status, purges CDN, removes from inboxes lazily (filtered at hydration by status check in cache).

**Data residency for media?** Pin originals/derivatives to region buckets by user home region; CDN still global for public content, signed URLs region-checked for private.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: bytes punish storage, feeds punish metadata

At $100$ million uploads/day and $3$ MB per original, ingest is $300$ TB/day. Derivatives add about $1.5$ MB per photo, so logical growth is $450$ TB/day and raw capacity growth is roughly $630$ TB/day after the stated $1.4\times$ overhead. Triple uploads and ingest reaches $900$ TB/day, with about $1.35$ PB/day logical growth and $1.89$ PB/day raw. Tenfold uploads mean $1$ billion photos/day, $3$ PB/day of originals alone, $4.5$ PB/day logical growth, and about $6.3$ PB/day raw. Retention and deletion policy therefore become financial architecture: keeping every derivative forever is a choice with a visible daily price, while regenerating rarely viewed sizes from originals trades compute for storage.

Feed reads scale on a separate axis. Today's $400{,}000$ reads/s peak becomes $1.2$ million/s at $3\times$ and $4$ million/s at $10\times$ if daily actives and sessions grow proportionally. Metadata egress at $20$ KB per page rises from about $8$ GB/s to $24$ GB/s and $80$ GB/s. Image egress is larger still: $12.5$ PB/day, averaging roughly $1.2$ Tbps, becomes about $37.5$ PB/day at $3\times$ and $125$ PB/day at $10\times$, or approximately

$$
1.2\ \text{Tbps} \times 10 = 12\ \text{Tbps average image egress}
$$

before peak factors. Likes at $5$ billion/day average about $58{,}000$/s, rising to $174{,}000$/s and $580{,}000$/s. What breaks first depends on which driver grows: upload growth saturates derivative workers and moderation queues; viewing growth saturates feed hydration and CDN egress; a celebrity-heavy graph breaks fan-out writes. Pre-signed uploads keep app servers out of the byte path, but they do not make downstream processing free.

### Drill: a stadium moment floods uploads and one celebrity post

Simulate a match-winning goal: uploads triple for twenty minutes, one account with $50$ million followers posts, and derivative workers fall behind. Detection uses derivative-ready p95 above $60$ seconds, moderation queue age above five minutes, fan-out inbox writes per post spiking, feed p95 above $300$ ms, and CDN cache-hit ratio falling as new media URLs proliferate. The media lead prioritises a small feed-sized derivative and blurhash over full-resolution variants, so posts become viewable before every size exists. The feed lead lowers the celebrity pull threshold temporarily, preventing a $50$-million-row inbox write, and serves the author's recent posts from replicated cache. Ranking falls back to chronological candidates if scoring latency threatens the feed budget. Like counters aggregate less frequently and display rounded counts, shedding precision before availability. Rollback restores thresholds gradually after queues drain, then backfills missing derivatives in popularity order. The drill fails if authors cannot see their own posts promptly, even if follower feeds remain fast.

### Rolling out AVIF derivatives

The media PM owns quality and data-saving goals, the media infrastructure lead owns encoders, mobile leads own decoder compatibility, Trust and Safety owns moderation parity, and the SRE lead owns CDN behaviour. AVIF generation begins for $1\%$ of new uploads, with JPEG and WebP still produced so rollback never leaves a post without an image. Clients receive AVIF only when capability reporting and OS version are known to decode it correctly. Promotion requires at least $15\%$ byte savings at equivalent perceptual quality, decode-error rate below $0.1\%$, derivative p95 no worse than the current pipeline, and no rise in reported blurry images. Abort stops advertising AVIF URLs and returns clients to WebP or JPEG while encoders are investigated; already generated AVIF files can remain unused. Storage savings are counted only after old derivatives are safely expired, not when the first AVIF file is written.

The financial model should show storage growth, derivative compute, and CDN egress as separate curves, since each responds to a different product lever. Shorter derivative retention saves storage, better formats save egress, and upload limits save everything, but only the first two can be changed without directly restricting creators.

### Sources

- [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Amazon Dynamo paper](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)

## Rubric and closing

Rubric: requirements and consistency stance (15), capacity maths — ingest, storage, egress (25), upload/media pipeline (20), hybrid fan-out (20), counters/privacy/moderation (10), failure handling (10).

Closing: "Uploads go straight to object storage on pre-signed URLs — 300 TB a day never touches an app server — and an async pipeline makes derivatives, blurhashes and moderation decisions before distribution. Feeds are hybrid fan-out: push into inboxes for normal authors, pull-and-merge for celebrities, with time-ordered ids making pagination trivial. Media is immutable and CDN-served at device resolution in modern formats, private media is signed, and like counts are sharded and approximate.
