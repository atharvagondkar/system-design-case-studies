---
title: Design Video Streaming (YouTube / Netflix-like VOD)
group: Core System Design
order: 26
---
# Design Video Streaming (YouTube / Netflix-like VOD)

> All scale figures are hypothetical teaching numbers.

## Requirements

Upload videos, transcode to adaptive bitrate ladder, stream VOD to web/mobile/TV with instant start, seek, resume across devices; browse/search/recommendations surface; captions, thumbnails, content moderation/copyright matching. Live streaming is a separate case. Out of scope: creator monetisation depth, DRM specifics beyond licensing flow.

Targets: playback start p95 < 2 s, rebuffer ratio < 0.5%, availability 99.99% for playback of popular content, upload processing: watchable preview in minutes, full ladder within an hour for typical videos.

## Capacity estimation, step by step

Assume 500M DAU watching 1 hour/day average at 5 Mbps average bitrate → egress = 500M × 3,600 s × 5 Mbps / 8 ≈ 1.1 EB/day ≈ 104 Tbps average, peak ~250 Tbps. No origin serves that; CDN with >95% byte hit ratio and ISP-embedded caches is the architecture. Storage: uploads 1M videos/day × 10 min × 100 MB original = 100 TB/day ingest — unrealistic for most platforms, so scale down: 100k uploads/day × 500 MB = 50 TB/day originals. Ladder: 6 renditions (144p–4K) × codecs (H.264 + VP9/AV1) total maybe 1.5x original size in derivatives. Catalogue storage grows PBs/month; cold originals to archive tiers, popular derivatives on CDN SSD.

Transcoding compute: 100k videos/day × 10 min = 1M video-minutes/day; transcoding 1080p at ~2x realtime per core-class worker per rendition… total compute is a fleet-sizing exercise: chunked parallel transcoding (split video into GOP-aligned chunks, transcode in parallel, stitch) cuts wall-clock for a 10-min video to ~1–2 min.

Viewing concentration: top 1% videos take majority of watch time — cache admission and pre-positioning follow that curve.

## API and data model

```http
POST /v1/uploads:initiate {size, title} -> resumable upload URL(s)
POST /v1/videos {upload_id, metadata, visibility} -> video_id, status: processing
GET /v1/videos/{id}/playback -> {manifest_url (HLS/DASH), captions, drm_license_url}
POST /v1/watch-progress {video_id, position_s} (throttled)
GET /v1/home, /v1/search?q
```

```sql
videos(id, owner_id, title, description, status, visibility, duration, created_at)
renditions(video_id, codec, resolution, bitrate, manifest_ref, size)
chunks/segments in object storage; manifests reference segment URLs (CDN)
watch_history(user_id, video_id, position, updated_at); subscriptions, likes, comments
copyright_fingerprints, moderation_labels per video
```

Segments immutable, content-addressed URLs; manifest is the only mutable pointer (versioned).

## Architecture

```text
Upload -> object storage (resumable, chunked) -> processing pipeline:
  probe -> split chunks -> parallel transcode ladder + thumbnails + captions (ASR)
  -> moderation + copyright match -> package HLS/DASH manifests -> publish
Playback: client -> manifest (API/CDN) -> segments from CDN edge (shield -> origin)
  adaptive bitrate: player measures throughput, switches rendition per segment
Discovery: metadata/search index, recommendation candidates, home feed service
Progress/events -> Kafka -> history, analytics, recommendations features
```

Per-title encoding: analyse complexity, choose ladder per video (animation needs lower bitrate than sports); AV1/VP9 save 30–50% bandwidth vs H.264 at higher encode cost — encode AV1 for popular/predicted-popular, H.264 for everything (compatibility), VP9 middle.

## Diagram

```text
[Creator upload: resumable chunks] -> [Object storage: originals]
                                            |
                                            v
                              [Probe -> GOP-aligned chunk split]
                                            |
              +-----------------------------+----------------------+
              v                             v                      v
     [Parallel transcode ladder]   [Thumbnails + ASR captions]  |
     [360p preview first; AV1      [Moderation + copyright     |
      only if popularity pays]      fingerprint match]         |
              +-----------------------------+----------------------+
                                            v
                              [HLS/DASH manifests, versioned]
                                            |
[Player: ABR per segment] <- [CDN edge <- origin shield <- segments]
[Watch events] -> [History/resume, recommendations, view counting]
```

## Deep dives

**Adaptive streaming.** HLS/DASH segments 2–6 s; player ABR algorithm balances throughput estimate, buffer health, switch smoothness; start at conservative rendition for fast start, ramp up. Low-latency vs stability trade-off by segment duration. CDN cache key per segment; range requests for seek. Signed URLs/cookies for paid/private content; DRM (Widevine/FairPlay/PlayReady) license service for premium catalogue.

**Processing pipeline.** DAG workflow with retries per chunk; priority queues (creator with large audience / predicted viral first, preview rendition 360p first so video is watchable fast). Thumbnail extraction + selection, sprite sheets for seek preview, ASR captions + translation, loudness normalisation. Copyright fingerprint matching against reference database before publish (block/monetise/track policies); moderation classifiers + human review queue for borderline.

**CDN strategy.** Multi-CDN steering by performance/cost, origin shield tier, pre-positioning predicted hits (new release from big creator pushed to edges), cache admission for long tail (first view from shield, admit to edge on repeat). Egress cost dominates P&L: codec efficiency, ABR tuning (not over-serving bitrate beyond screen size), and download/offline quality caps are product decisions with direct margin impact.

**Discovery and watch state.** Home feed = recommendation funnel (candidates from subscriptions, history embeddings, trending; ranking by predicted watch time/satisfaction with diversity and freshness). Search index over titles/descriptions/captions. Resume position synced with conflict rule (latest device wins, finished = reset). View counting deduped/validated for creator analytics and ads.

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Build pipeline + multi-CDN (chosen) | Scale, cost control | Transcode/CDN ops burden |
| Managed video platform (Mux/Cloudflare Stream) | Fast launch, moderate volume | Cost at 100 Tbps, control |
| Single codec/resolution MP4 | Tiny audience | Bandwidth, device fit, seek |
| Peer-assisted delivery | Egress cost extreme | Complexity, ISP/NAT reality, rights |

## Scaling and failure handling

Viral video: CDN absorbs; origin shield coalesces segment fetches; pre-warm on velocity detection. Transcode backlog: priority by predicted views, shed AV1 encodes first, preview renditions protected. CDN failure: multi-CDN failover via DNS/steering, manifests reference switchable hosts. Region failure: playback from other regions' CDN; uploads queue. Corrupt segment/rendition: manifest version rollback, re-encode chunk.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Storage/CDN | S3 + CloudFront | Cloud Storage + Media CDN | Blob + Front Door |
| Transcoding | MediaConvert / ECS GPU-CPU fleet | Transcoder API / GKE | partner encoder / AKS |
| Metadata/search | DynamoDB + OpenSearch | Bigtable + Vertex AI Search | Cosmos DB + AI Search |
| Events | MSK/Kinesis | Pub/Sub | Event Hubs |
| DRM/licenses | SPEKE partner / MediaPackage | Widevine via partner | PlayReady/Widevine partners |

Service check: Azure Media Services was retired on 30 June 2024, so the Azure column uses a partner encoder on AKS rather than a first-party transcoder (Microsoft Azure updates, https://azure.microsoft.com/updates/retirement-notice-azure-media-services-is-being-retired-on-30-june-2024/); HLS itself is documented in IETF RFC 8216 (https://www.rfc-editor.org/rfc/rfc8216).

## Traps

- Serving original files; no ladder/ABR.
- Transcoding whole video serially; hours to publish.
- CDN cache key including signed query params per user (hit ratio zero).
- AV1 for everything regardless of popularity/encode cost.
- Copyright/moderation after publish at scale.
- Counting every segment fetch as a view.

## Follow-ups, with answers

**Live-to-VOD?** Live ingest records segments; VOD manifest published from same segments minutes after stream ends (separate live case for ingest).

**Offline downloads?** Encrypted rendition download with license expiry, device limits, quality caps by plan.

**Shorts vertical feed?** Prefetch next videos' first segments, aggressive cache, ranking by completion; same pipeline, different player economics.

**Creator analytics freshness?** Stream aggregation minute-level for views/watch time, batch finalisation; revenue numbers labelled estimates until settled.

**4K HDR premium tier?** Higher ladder + DRM + device capability checks; bandwidth cost priced into plan.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: egress, hit ratio, encode queue

Watching dominates. At $500$M daily viewers for one hour at $5\,\mathrm{Mbps}$, egress is about $1.1\,\mathrm{EB/day}$, $104\,\mathrm{Tbps}$ average and $250\,\mathrm{Tbps}$ peak. Triple viewing and those become $3.3\,\mathrm{EB/day}$, $312\,\mathrm{Tbps}$ average and $750\,\mathrm{Tbps}$ peak; tenfold viewing is $11\,\mathrm{EB/day}$, roughly $1.0\,\mathrm{Pbps}$ average and $2.5\,\mathrm{Pbps}$ peak:

$$E_{\text{day}}=N_{\text{viewers}}\times3{,}600\,\mathrm{s}\times5\,\mathrm{Mbps}/8$$

Uploads scale separately: $100$k videos/day at $500\,\mathrm{MB}$ is $50\,\mathrm{TB/day}$ of originals and perhaps $75\,\mathrm{TB/day}$ of derivatives, becoming $150$/$225\,\mathrm{TB/day}$ at $3\times$ and $500$/$750\,\mathrm{TB/day}$ at $10\times$, with transcoding rising from $1$M to $3$M and $10$M video-minutes/day. The first break is CDN economics. With a $95\%$ byte hit ratio, origin or shield still sees about $12.5\,\mathrm{Tbps}$ at baseline peak; if hit ratio slips to $90\%$, that doubles to $25\,\mathrm{Tbps}$ without a single extra viewer. At $3\times$ viewing, the same slip moves shield load from about $37.5$ to $75\,\mathrm{Tbps}$. Per-title ladders, AV1 only where popularity repays encode cost, cache admission for the long tail and not serving bitrates beyond screen size therefore matter more than origin instance count. Transcode backlog breaks second, and preview renditions must be protected when it does.

### Drill: viral premiere, one CDN degrades

Rehearse a premiere that concentrates viewing on one title while a major CDN region returns rising segment errors. Detection: playback-start p95 above $2$ seconds, rebuffer ratio above the $0.5\%$ target, segment error rate above $1\%$ on one CDN, origin-shield egress doubling within ten minutes, and manifest requests succeeding while segment fetches fail — the signature of a delivery rather than API fault. Playback on-call steers traffic to the alternate CDN, pre-warms the title's segments at edges, caps maximum rendition temporarily for affected networks, and rolls back the manifest version if a corrupt rendition is implicated. Upload processing degrades by shedding AV1 encodes and delaying full ladders while keeping $360$p previews flowing. Rollback restores normal steering only after rebuffer ratio stays below target for thirty minutes; abort the premiere's promotional push if start failures exceed $2\%$, because sending more viewers into a broken funnel harms creators and viewers alike.

### Rollout and ownership

Introduce a new codec or per-title ladder by catalogue slice: predicted-popular uploads first, then back-catalogue titles whose watch time justifies re-encode. Encoding owns ladder quality and compute cost, CDN platform owns steering and hit ratio, player teams own ABR behaviour across TV, mobile and web, and rights and safety own copyright and moderation gates before publish. Success means rebuffer ratio and start p95 no worse than control, bytes per watch-hour down, encode cost per viewed hour down, and no device class regressing. Abort if older TVs fall back to lower quality, if caption or DRM licence failures rise, or if savings appear only because viewers are silently receiving worse renditions.

Short-form feeds rewrite the playback economics: prefetching the first segments of the next several vertical videos multiplies segment requests and cache churn, and most prefetched bytes are never watched, so prefetch depth should adapt to swipe velocity and network type. Captions and audio description are pipeline stages with their own queues — automatic speech recognition for $100$k uploads/day is a fleet of its own, and caption quality for low-resource languages needs human review sampling rather than blind trust in word-error averages. View counting is an integrity system, not a counter: segment fetches, autoplay impressions and bot playback must be filtered before creator analytics or ad revenue depend on the number, with the same stream-versus-batch reconciliation pattern used for billing elsewhere. Offline downloads add licence-expiry and device-limit enforcement to what looks like a file copy. Finally, thumbnail and title testing changes click-through without changing watch satisfaction; ranking experiments should guard on completion and return visits, or the home feed will optimise toward packaging that viewers regret opening.

### Sources

- [RFC 8216: HTTP Live Streaming](https://www.rfc-editor.org/rfc/rfc8216)
- [DASH-IF Interoperability Guidelines v5](https://dashif.org/guidelines/iop-v5/)

## Rubric and closing

Rubric: requirements/playback targets (15), egress/storage/transcode maths (25), chunked pipeline + per-title ladder (20), ABR/CDN strategy (25), moderation/copyright/discovery (10), failure handling (5).

Closing: "Uploads land in object storage and a chunked parallel pipeline transcodes a per-title ladder — preview first, AV1 where popularity justifies encode cost — with moderation and copyright checks before publish. Playback is HLS/DASH segments from a multi-CDN with shield tier and pre-positioning, because at a hundred terabits a second the CDN hit ratio is the business. Players adapt bitrate per segment, manifests are versioned pointers to immutable segments, and watch state syncs across devices."
