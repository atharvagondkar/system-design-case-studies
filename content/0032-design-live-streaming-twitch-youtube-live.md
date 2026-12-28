---
title: Design Live Streaming (Twitch / YouTube Live)
group: Core System Design
order: 32
---
# Design Live Streaming (Twitch / YouTube Live)

> Hypothetical teaching numbers for case 32; every figure is an assumption to be challenged, not a reported metric.

## Prompt, objective, constraints

Design ingest-to-playback for creators broadcasting live to many viewers, with chat, low delay for interactive streams, VOD replay, and moderation. Objective: p95 glass-to-glass delay under 8 seconds in standard mode and under 2 seconds in low-latency mode, rebuffering below 0.5% of watch time, 99.95% playback availability. Constraints: creators upload over unstable home uplinks; one viral stream can take 40% of concurrent viewers; copyrighted audio must be muted within minutes; egress dominates cost, so cache hit ratio is a first-class metric.

## Clarifying questions, with assumed answers

- One-way broadcast or interactive (auctions, gaming)? Assume both: two latency tiers, chosen per stream.
- Peak concurrency and creator count? Assume 2M concurrent viewers, 50k concurrent streams at peak, median stream only 12 viewers.
- Is chat in scope? Yes, but as a separate fan-out system; it must never block video.
- Recording retention? VOD kept 60 days for partners, 14 days otherwise; clips permanent.

## Capacity maths

```text
Ingest: 50k streams x 6 Mbps source        = 300 Gbps aggregate ingest
Renditions per stream: 1080p6 + 720p3 + 480p1.5 + 360p0.8 + audio0.128
                                           = ~11.4 Mbps stored/served ladder
Transcode output: 50k x 11.4 Mbps          = 570 Gbps into origin (mostly unwatched)
Viewer egress: 2M viewers x 2.5 Mbps avg   = 5 Tbps at peak
Segment size: 2 s segments, 720p at 3 Mbps = 750 KB per segment
Chat: 2M viewers, 1% send/min              = ~333 msgs/s average, 50k/s on a viral channel
Storage: 50k streams x 2 h x 11.4 Mbps / 8 = ~513 TB/day before VOD expiry
```

The median stream has 12 viewers, so transcoding every stream into five renditions immediately wastes roughly 70% of encode compute. Just-in-time transcoding for the long tail, full ladder only above 100 viewers, is the central cost decision.

## API and schema

```text
POST /v1/streams                 {title, latency_mode, category} -> {stream_id, ingest_key, rtmp_url}
POST /v1/streams/{id}/end
GET  /v1/streams/{id}/playback   -> {hls_url, dash_url, webrtc_url?, token, expires_at}
POST /v1/streams/{id}/chat       {body, client_msg_id}  (idempotent)
GET  /v1/channels/{id}/vod?cursor=
```

```sql
streams(stream_id, creator_id, state, latency_mode, started_at, region, viewer_peak)
renditions(stream_id, quality, bitrate_kbps, codec, segment_prefix)
segments(stream_id, quality, seq, pts_ms, s3_key, duration_ms)  -- manifest source
chat_messages(stream_id, seq, user_id, body, ts, moderation_state)
```

Segment sequence numbers, not wall-clock, order playback; presentation timestamps align audio/video renditions for ABR switching.

## Diagram

```text
Creator --RTMP/SRT/WebRTC--> regional ingest (key check, probe)
  -> source segments -> object storage
  -> transcoder pool (JIT ladder; full ladder if popular)
  -> packager: HLS/DASH, 2s CMAF (LL mode: 200ms parts)
  -> multi-CDN -> viewers        chat: WS gateways (separate)
Audio fingerprint -> mute VOD ranges; takedown -> slate in 1 segment
```

## Architecture

Creator pushes RTMP/SRT/WebRTC to a regional ingest edge; SRT preferred for lossy uplinks because it retransmits within a latency budget. Ingest validates the stream key, probes codecs, and writes source segments to object storage while a transcoder pool (GPU NVENC) produces the ladder for popular streams; small streams get source-plus-360p and on-demand renditions when a viewer requests a quality that does not exist yet, with the first viewer waiting one segment.

A packager emits HLS/DASH manifests referencing 2-second CMAF segments; low-latency mode uses partial segments (200 ms parts) and blocking playlist reload. Manifests are generated from the segments table by a stateless service behind CDN with 1-second TTL; segments themselves are immutable and cached for the VOD lifetime. Multi-CDN steering by measured throughput per ASN/region protects against one CDN's regional failure during a final.

Chat runs on WebSocket gateways sharded by stream_id; messages go through a per-stream sequencer, automated filters (rate limit, banned terms, link policy), then fan-out via pub/sub. A 500k-viewer channel cannot deliver every message to every viewer usefully, so slow-mode, sampled display, and per-viewer rate caps are product features, not afterthoughts. Viewer counts are approximate, computed from CDN logs and heartbeat sampling, never exact counters on the hot path.

Moderation: audio fingerprinting on a 30-second sliding window mutes VOD ranges; live takedown is a stream-state flip that makes the packager serve a slate within one segment.

## Alternates, and when each wins

| Option | Wins when | Loses when |
| --- | --- | --- |
| HLS/DASH over CDN (recommended) | Mass audiences, cost per viewer-hour matters | Sub-second interaction required |
| WebRTC SFU for everyone | Auctions, co-hosting, <1 s delay | Egress cost: SFU media is not CDN-cacheable; 2M viewers is prohibitive |
| Peer-to-peer assisted delivery | Bandwidth cost crisis, desktop-heavy audience | NAT failures, rights-holder objections, unpredictable quality |

Hybrid is the answer: WebRTC for hosts/guests and low-latency small rooms, HLS for the mass audience, same ingest.

## Scaling and failure handling

Hot stream: pre-warm CDN caches when viewer growth exceeds 10k/min, pin segments at mid-tier caches, and shed chat before video. Ingest region failure: creators reconnect to a backup ingest URL with the same key; segments already stored remain playable, manifest shows a discontinuity tag. Transcoder saturation: degrade ladder (drop 1080p) before delaying segments; delay destroys liveness for everyone, resolution only for some. Thundering herd at stream start: signed playback tokens issued by a cached endpoint, manifest TTL jitter.

## Deployment: AWS / GCP / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Ingest/transcode | IVS or MediaLive + EC2 GPU | Livestream API / GKE GPU | Partner encoder / AKS GPU (Azure Media Services retired 2024) |
| Storage/CDN | S3 + CloudFront | GCS + Cloud CDN | Blob + Front Door |
| Chat | API Gateway WebSocket / ECS | GKE + Pub/Sub | SignalR / AKS |
| Fingerprinting | Custom fingerprinting on ECS/EKS | custom on Dataflow | custom on AKS |

Managed IVS-style ingest wins until transcode customisation or egress pricing at 5 Tbps forces self-managed packagers.

## Traps

- Transcoding the full ladder for 12-viewer streams; compute bill with no viewers.
- Exact viewer counters and per-viewer state in the playback path.
- Treating chat fan-out as trivial because average rate is low; one channel is the load.
- 6-second segments with a "low latency" claim; segment duration sets the floor.
- No discontinuity handling on creator reconnect, so players stall on timestamp gaps.

## Follow-ups, with answers

**A stream jumps from 1k to 800k viewers in 3 minutes. What breaks?** CDN cache fill and manifest origin first. Mitigate with request collapsing at mid-tier, pre-warming triggered by growth rate, and serving stale manifests for 2 seconds rather than erroring.

**How do you cut egress cost 30%?** Raise cache hit ratio (longer segment reuse, fewer renditions), AV1 for top streams where decode support exists (30-40% bitrate saving), and cap default quality on mobile data. Measure cost per viewer-hour by rendition.

**Creator's uplink drops to 1 Mbps mid-stream.** Ingest accepts, transcodes down, player ABR drops to 360p; show "source unstable" to creator with bitrate graph. Never buffer-ingest to catch up; liveness beats completeness, gaps become VOD discontinuities.

**Chat raid with 20k bot accounts.** Account-age and follower-only modes, per-IP/ASN rate limits, shadow-drop filtered messages so bots get no signal, human mods get a bulk-action queue.

## Deep dive — sensitivity, failure drills and operating plan

### Viewer growth and creator growth are different incidents

At baseline, 50k concurrent streams ingest about 300 Gbps, a full rendition ladder would produce roughly 570 Gbps into origin, 2M viewers at $2.5\ \text{Mbps}$ average require 5 Tbps egress, and storage before expiry is about 513 TB/day. If viewers triple to 6M while creators stay fixed, egress rises to about 15 Tbps, but ingest and transcoding barely move; the bill and CDN contracts break first. If creators also triple to 150k streams, ingest reaches roughly 900 Gbps, full-ladder output about 1.71 Tbps, and daily stored media about 1.54 PB. At ten times both dimensions, the design faces 500k streams, 3 Tbps ingest, 20M viewers, 50 Tbps egress, and about 5.13 PB/day before VOD expiry. No single scaling knob covers that: egress is a CDN and codec problem, creator growth is an ingest and transcode-scheduling problem.

Egress cost sensitivity can be written as

$$
\text{egress} = \text{viewers} \times \text{average bitrate} \times (1-\text{cache offload benefit on origin}),
$$

with the last term affecting origin rather than viewer-facing delivery. Cutting average bitrate from 2.5 Mbps to 1.75 Mbps through AV1 on popular streams and saner mobile defaults saves about 1.5 Tbps at baseline and 15 Tbps at 10x viewer scale. Just-in-time transcoding matters most in the long tail: if the median stream has 12 viewers, producing five renditions for every creator wastes encode capacity that a viral stream later needs. Chat is the hidden fan-out: average volume near 333 messages/s is trivial, while one viral channel at 50k messages/s can exceed the video control plane if it shares queues or databases with playback.

### Drill: a final goes viral while one CDN region degrades

Replay a stream growing from 1k to 800k viewers in three minutes while injecting manifest 5xx errors and cache misses in one region. Page on rebuffering above 0.5% of watch time, segment age at the packager above two segment durations, manifest error rate above 0.1%, cache hit ratio falling by more than 5 percentage points, or glass-to-glass delay above 8 seconds in standard mode and 2 seconds in low-latency mode. Mitigation is to steer affected ASNs to the second CDN, pin current segments at mid-tier caches, serve slightly stale manifests rather than errors, collapse origin requests, and pre-warm the next rendition segments. Degrade deliberately: drop 1080p before delaying segments, switch chat to slow mode with sampled display, and pause VOD post-processing and fingerprint backfills. Rollback means reverting the steering or packager release that preceded the errors, not restarting ingest for creators who are already live. The drill succeeds if playback starts recover, rebuffering returns under target, and chat degradation does not leak into video latency.

### Launch plan for low-latency mode

Enable partial-segment low-latency playback for internal channels, then small interactive categories, then partner events with rehearsed rollback to standard 2-second segments. Ingest engineering owns SRT/RTMP stability, transcoding owns ladder policy, playback owns player ABR behaviour, CDN operations owns steering and cache-hit targets, and trust-and-safety owns fingerprint muting and takedown slates. Promote a cohort when p95 delay meets its tier target, rebuffering stays below 0.5%, startup failure does not rise against control, and cost per viewer-hour is inside the approved envelope. Abort if delay improves only by pushing rebuffering up, if manifest request rate threatens origin, or if takedown-to-slate exceeds one segment. A latency feature that makes the biggest event fragile is not ready, however good the median stream looks.

Retention policy is another cost lever with product consequences. Keeping partner VOD for 60 days at the baseline storage rate implies roughly 30 PB before replication and expiry, while non-partner 14-day retention is far smaller but still material. Tier older VOD to colder storage, delete unwatched renditions before deleting source, and regenerate a rendition on demand when a long-tail replay suddenly matters.

### Sources

- [RFC 8216, HTTP Live Streaming](https://datatracker.ietf.org/doc/html/rfc8216)
- [Apple, HLS authoring specification for Apple devices](https://developer.apple.com/streaming/hls-authoring-specification-for-apple-devices.html)

## Rubric

Capacity maths with ladder/egress numbers 25; ingest-transcode-CDN architecture 25; latency tier trade-offs 15; chat and moderation separation 15; failure and hot-stream handling 10; cost awareness 10.

## 60-90 second closing

"Ingest regionally over SRT, transcode just-in-time so the 12-viewer median stream does not burn a five-rendition ladder, package 2-second CMAF segments to multi-CDN HLS, and reserve WebRTC for hosts and genuinely interactive rooms. At a hypothetical 2M concurrent viewers that is 5 Tbps of egress, so cache hit ratio and AV1 on top streams are where the money is. Chat is a separate sharded fan-out that can degrade without touching video. The design flips only if sub-second delay becomes the default product, at which point egress cost, not engineering, is the argument to have."
