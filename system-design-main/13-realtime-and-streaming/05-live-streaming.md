# 📡 Live Streaming Architecture

---

## 1. Simple Explanation (Beginner Level)

**Live streaming** sends video/audio from one person to thousands (or millions) of viewers in near real-time. Unlike video calling (bidirectional), streaming is mostly **one-to-many**.

```
Video Call (WebRTC):          Live Stream:
  A ←──→ B                    Streamer ──→ 1,000,000 viewers
  Bidirectional                Unidirectional
  ~100ms latency               3-30 second latency
  2-50 people                  Unlimited viewers
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **RTMP ingest** | Performer arrives at TV station and goes into the studio |
| **Transcoding** | TV station creates multiple channel qualities (HD, SD) |
| **CDN distribution** | Cable companies carry the signal to every city |
| **HLS/DASH** | Your TV receives and plays the signal |
| **Adaptive Bitrate** | TV automatically switches to SD when signal is weak |

---

## 3. Technical Working (Step-by-Step)

### Live Streaming Pipeline

```
┌──────────────────────────────────────────────────────────────┐
│              LIVE STREAMING PIPELINE                         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Streamer (OBS/Browser)                                      │
│       │                                                      │
│       │ RTMP / WebRTC / SRT                                  │
│       ▼                                                      │
│  ┌─────────────┐                                             │
│  │   Ingest     │  Receives raw stream from streamer         │
│  │   Server     │                                            │
│  └──────┬──────┘                                             │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                             │
│  │  Transcoder  │  Converts to multiple qualities:           │
│  │  (FFmpeg)    │  1080p @ 4.5Mbps                           │
│  │              │  720p  @ 2.5Mbps                           │
│  │              │  480p  @ 1.0Mbps                           │
│  │              │  360p  @ 0.5Mbps                           │
│  └──────┬──────┘                                             │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                             │
│  │  Packager    │  Segments video into small chunks:         │
│  │              │  HLS (.m3u8 + .ts files, 2-6 sec each)     │
│  │              │  DASH (.mpd + .m4s files)                  │
│  └──────┬──────┘                                             │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                             │
│  │  Origin      │  Stores segments + manifest files          │
│  │  Server / S3 │                                            │
│  └──────┬──────┘                                             │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                             │
│  │  CDN         │  400+ edge locations worldwide             │
│  │  (CloudFront)│  Caches segments near viewers              │
│  └──────┬──────┘                                             │
│         │                                                    │
│         ▼                                                    │
│  Viewers (Browser/App)                                       │
│  Player requests segments, adaptive bitrate switches quality │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Streaming Protocols Comparison

| Protocol | Latency | Direction | Use Case |
|---|---|---|---|
| **RTMP** | 1-3s | Ingest (streamer → server) | OBS to server |
| **HLS** | 6-30s | Delivery (server → viewer) | Most viewers (Apple) |
| **LL-HLS** | 2-5s | Delivery | Low-latency Apple |
| **DASH** | 6-30s | Delivery | Most viewers (Google) |
| **LL-DASH** | 2-5s | Delivery | Low-latency Google |
| **WebRTC** | <1s | Both | Ultra-low latency |
| **SRT** | 0.5-2s | Ingest | Professional broadcast |
| **WHIP/WHEP** | <1s | Ingest/Delivery | WebRTC-based streaming |

### HLS (HTTP Live Streaming) Deep Dive

```
┌──────────────────────────────────────────────────────────┐
│                   HLS STRUCTURE                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Master Playlist (stream.m3u8):                          │
│  ┌──────────────────────────────────────────┐            │
│  │ #EXTM3U                                  │            │
│  │ #EXT-X-STREAM-INF:BANDWIDTH=4500000,     │            │
│  │   RESOLUTION=1920x1080                   │            │
│  │ 1080p/playlist.m3u8                      │            │
│  │ #EXT-X-STREAM-INF:BANDWIDTH=2500000,     │            │
│  │   RESOLUTION=1280x720                    │            │
│  │ 720p/playlist.m3u8                       │            │
│  │ #EXT-X-STREAM-INF:BANDWIDTH=1000000,     │            │
│  │   RESOLUTION=854x480                     │            │
│  │ 480p/playlist.m3u8                       │            │
│  └──────────────────────────────────────────┘            │
│                                                          │
│  Quality Playlist (1080p/playlist.m3u8):                 │
│  ┌──────────────────────────────────────────┐            │
│  │ #EXTM3U                                  │            │
│  │ #EXT-X-TARGETDURATION:6                  │            │
│  │ #EXT-X-MEDIA-SEQUENCE:42                 │            │
│  │ #EXTINF:6.0,                             │            │
│  │ segment-42.ts                            │            │
│  │ #EXTINF:6.0,                             │            │
│  │ segment-43.ts       ← 6-second chunks    │            │
│  │ #EXTINF:6.0,                             │            │
│  │ segment-44.ts                            │            │
│  └──────────────────────────────────────────┘            │
│                                                          │
│  Player flow:                                            │
│  1. Fetch master playlist → see available qualities      │
│  2. Choose quality based on bandwidth                    │
│  3. Fetch quality playlist → get segment URLs            │
│  4. Download segments sequentially                       │
│  5. Monitor bandwidth → switch quality up/down           │
│  6. Poll playlist every segment duration for new segs    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Latency Comparison

```
                    Latency Scale

  WebRTC     LL-HLS/DASH     Standard HLS      VOD
  <1s         2-5s            6-30s            N/A
  ├──────────┼───────────────┼─────────────────┤
  │          │               │                 │
  │ Auction  │ Sports        │ Entertainment   │
  │ Gaming   │ Live commerce │ News            │
  │ Bidding  │ Esports       │ Concerts        │

  Lower latency = higher cost + lower scalability
  Higher latency = cheaper + CDN-friendly + millions of viewers
```

---

## 4. Where Used in Real Systems?

| Platform | Stack |
|---|---|
| **Twitch** | RTMP ingest → transcode → HLS delivery (custom low-latency) |
| **YouTube Live** | RTMP/WebRTC ingest → ABR transcoding → DASH + HLS |
| **Disney+ Hotstar** | RTMP → AWS MediaLive → CloudFront (25M concurrent for IPL) |
| **Instagram Live** | RTMP ingest → custom transcoding → HLS |
| **Zoom Webinar** | WebRTC → selective SFU → HLS for large audiences |

---

## 5. Practical Example

### RTMP Ingest + HLS Output with Node.js
```javascript
const NodeMediaServer = require('node-media-server');
const { exec } = require('child_process');
const path = require('path');
const fs = require('fs');

// RTMP ingest server
const nms = new NodeMediaServer({
  rtmp: {
    port: 1935,
    chunk_size: 60000,
    gop_cache: true,
    ping: 30,
    ping_timeout: 60,
  },
  http: {
    port: 8000,
    allow_origin: '*',
    mediaroot: './media',
  },
});

// Authentication: validate stream key
nms.on('prePublish', async (id, StreamPath, args) => {
  const streamKey = StreamPath.split('/').pop();
  
  // Validate stream key against database
  const isValid = await validateStreamKey(streamKey);
  if (!isValid) {
    const session = nms.getSession(id);
    session.reject();
    return;
  }
  
  console.log(`Stream started: ${streamKey}`);
  
  // Start transcoding to multiple qualities
  startTranscoding(streamKey);
});

nms.on('donePublish', (id, StreamPath) => {
  const streamKey = StreamPath.split('/').pop();
  console.log(`Stream ended: ${streamKey}`);
  // Upload VOD to S3, cleanup temp files
});

// Transcode RTMP to HLS with multiple qualities
function startTranscoding(streamKey) {
  const inputUrl = `rtmp://localhost:1935/live/${streamKey}`;
  const outputDir = `./media/hls/${streamKey}`;
  
  fs.mkdirSync(outputDir, { recursive: true });
  
  const ffmpegCmd = `ffmpeg -i ${inputUrl} \
    -filter_complex "[0:v]split=3[v1][v2][v3]; \
      [v1]scale=1920:1080[v1out]; \
      [v2]scale=1280:720[v2out]; \
      [v3]scale=854:480[v3out]" \
    \
    -map "[v1out]" -map 0:a -c:v libx264 -preset veryfast \
      -b:v 4500k -maxrate 4500k -bufsize 9000k \
      -c:a aac -b:a 128k -ar 48000 \
      -f hls -hls_time 4 -hls_list_size 10 \
      -hls_flags delete_segments \
      -hls_segment_filename ${outputDir}/1080p_%03d.ts \
      ${outputDir}/1080p.m3u8 \
    \
    -map "[v2out]" -map 0:a -c:v libx264 -preset veryfast \
      -b:v 2500k -maxrate 2500k -bufsize 5000k \
      -c:a aac -b:a 128k -ar 48000 \
      -f hls -hls_time 4 -hls_list_size 10 \
      -hls_flags delete_segments \
      -hls_segment_filename ${outputDir}/720p_%03d.ts \
      ${outputDir}/720p.m3u8 \
    \
    -map "[v3out]" -map 0:a -c:v libx264 -preset veryfast \
      -b:v 1000k -maxrate 1000k -bufsize 2000k \
      -c:a aac -b:a 96k -ar 48000 \
      -f hls -hls_time 4 -hls_list_size 10 \
      -hls_flags delete_segments \
      -hls_segment_filename ${outputDir}/480p_%03d.ts \
      ${outputDir}/480p.m3u8`;
  
  exec(ffmpegCmd, (err) => {
    if (err) console.error('FFmpeg error:', err);
  });
  
  // Generate master playlist
  const masterPlaylist = `#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:BANDWIDTH=4500000,RESOLUTION=1920x1080
1080p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720
720p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1000000,RESOLUTION=854x480
480p.m3u8`;
  
  fs.writeFileSync(`${outputDir}/master.m3u8`, masterPlaylist);
}

nms.run();
console.log('RTMP server on port 1935, HLS on port 8000');
```

### AWS MediaLive + CloudFront (Managed)
```javascript
const AWS = require('aws-sdk');
const mediaLive = new AWS.MediaLive({ region: 'ap-south-1' });
const mediaPackage = new AWS.MediaPackage({ region: 'ap-south-1' });

// Create a live streaming channel
async function createLiveChannel(streamName) {
  // 1. Create MediaPackage channel (output)
  const packageChannel = await mediaPackage.createChannel({
    Id: `${streamName}-pkg`,
    Description: `Package channel for ${streamName}`,
  }).promise();
  
  // 2. Create HLS endpoint on MediaPackage
  const hlsEndpoint = await mediaPackage.createOriginEndpoint({
    ChannelId: `${streamName}-pkg`,
    Id: `${streamName}-hls`,
    ManifestName: 'index',
    HlsPackage: {
      SegmentDurationSeconds: 4,
      PlaylistWindowSeconds: 60,
      AdMarkers: 'NONE',
      StreamSelection: {
        MinVideoBitsPerSecond: 0,
        MaxVideoBitsPerSecond: 10000000,
      },
    },
  }).promise();
  
  // 3. Create MediaLive input (RTMP push)
  const input = await mediaLive.createInput({
    Name: `${streamName}-input`,
    Type: 'RTMP_PUSH',
    Destinations: [
      { StreamName: `${streamName}/primary` },
      { StreamName: `${streamName}/secondary` },
    ],
  }).promise();
  
  console.log('RTMP Ingest URL:', input.Input.Destinations[0].Url);
  console.log('HLS Playback URL:', hlsEndpoint.Url);
  
  // 4. Serve via CloudFront for global delivery
  // Create CloudFront distribution with hlsEndpoint.Url as origin
  
  return {
    rtmpUrl: input.Input.Destinations[0].Url,
    hlsUrl: hlsEndpoint.Url,
  };
}
```

### Live Chat alongside Stream
```javascript
const Redis = require('ioredis');
const WebSocket = require('ws');

const redis = new Redis();
const sub = new Redis();
const wss = new WebSocket.Server({ port: 3001 });

// Chat messages via Redis Pub/Sub
const streamViewers = new Map(); // streamId → Set<WebSocket>

wss.on('connection', (ws) => {
  ws.on('message', async (raw) => {
    const msg = JSON.parse(raw);
    
    if (msg.type === 'join-chat') {
      if (!streamViewers.has(msg.streamId)) {
        streamViewers.set(msg.streamId, new Set());
        sub.subscribe(`chat:${msg.streamId}`);
      }
      streamViewers.get(msg.streamId).add(ws);
      ws.streamId = msg.streamId;
      
      // Send recent messages (last 50)
      const recent = await redis.lrange(`chat:history:${msg.streamId}`, -50, -1);
      ws.send(JSON.stringify({ type: 'history', messages: recent.map(JSON.parse) }));
    }
    
    if (msg.type === 'chat') {
      const chatMsg = {
        userId: msg.userId,
        text: msg.text,
        timestamp: Date.now(),
      };
      
      // Publish to all servers via Redis
      await redis.publish(`chat:${ws.streamId}`, JSON.stringify(chatMsg));
      
      // Store in history
      await redis.rpush(`chat:history:${ws.streamId}`, JSON.stringify(chatMsg));
      await redis.ltrim(`chat:history:${ws.streamId}`, -1000, -1); // Keep last 1000
    }
  });
  
  ws.on('close', () => {
    if (ws.streamId && streamViewers.has(ws.streamId)) {
      streamViewers.get(ws.streamId).delete(ws);
    }
  });
});

// Receive from Redis and broadcast to local WebSocket clients
sub.on('message', (channel, message) => {
  const streamId = channel.replace('chat:', '');
  const viewers = streamViewers.get(streamId) || new Set();
  
  for (const ws of viewers) {
    if (ws.readyState === WebSocket.OPEN) {
      ws.send(JSON.stringify({ type: 'chat', message: JSON.parse(message) }));
    }
  }
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using WebRTC for 10K+ viewers | Use HLS/DASH — WebRTC doesn't scale to thousands |
| 10-second HLS segments (high latency) | Use 2-4 second segments for lower latency |
| Not using CDN for delivery | CDN is essential — origin server can't handle millions |
| Single transcoding quality | Always offer adaptive bitrate (multiple qualities) |
| No stream key authentication | Validate stream keys before allowing ingest |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│          LIVE STREAMING ARCHITECTURE                  │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Pipeline:                                           │
│  Streamer → Ingest → Transcode → Package → CDN      │
│                                                      │
│  Ingest: RTMP (OBS), WebRTC, SRT                     │
│  Transcode: FFmpeg (multiple qualities)              │
│  Package: HLS (.m3u8) or DASH (.mpd)                 │
│  Deliver: CloudFront CDN (millions of viewers)       │
│                                                      │
│  Latency tiers:                                      │
│  Ultra-low (<1s): WebRTC (100s of viewers)           │
│  Low (2-5s): LL-HLS/LL-DASH (thousands)             │
│  Standard (6-30s): HLS/DASH (millions)               │
│                                                      │
│  AWS: MediaLive + MediaPackage + CloudFront          │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Design Hotstar's IPL live streaming for 25 million concurrent viewers.**
2. **Why is HLS latency 6-30 seconds? How does LL-HLS reduce it?**
3. **RTMP vs SRT vs WebRTC for ingest — when to use each?**
4. **How does adaptive bitrate streaming work?**
5. **Design a live e-commerce platform (like Amazon Live).**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Hotstar IPL architecture: Ingest: RTMP/SRT from stadium cameras → AWS MediaLive in Mumbai region. Transcoding: MediaLive creates 5 quality profiles (1080p, 720p, 480p, 360p, 240p). Packaging: AWS MediaPackage creates HLS and DASH segments (4-second segments). CDN: CloudFront with 400+ edge locations — pre-warm edges before match starts. Estimated bandwidth: 25M viewers × 2Mbps average = 50Tbps. CloudFront handles this with edge caching — each edge serves cached segments locally. Redundancy: dual ingest paths, multi-AZ MediaLive, CloudFront automatically routes around failed edges. Additional: live chat via WebSocket + Redis, real-time scorecard API, ad insertion via SCTE-35 markers.

**2.** HLS latency breakdown: Segment duration (6s) + encoding time (~2s) + CDN propagation (~1s) + player buffer (usually 3 segments = 18s) + playlist polling interval (~segment duration). Total: 6 + 2 + 1 + 18 + 6 = ~30s worst case. LL-HLS reduces this by: (1) Partial segments (CMAF chunks) — send tiny parts before full segment is ready, (2) Blocking playlist reload — server holds response until new segment is available (no polling delay), (3) Smaller segments (2s instead of 6s), (4) Preload hints — tell player which segment comes next. Result: 2-5s latency. Trade-off: more requests to CDN (more small files), higher CDN cost.

**3.** RTMP: Most compatible — every streaming software supports it (OBS, Streamlabs). TCP-based, reliable delivery. Used by: Twitch, YouTube, Facebook for ingest. Downside: older protocol, no modern encryption, limited to H.264. SRT (Secure Reliable Transport): UDP-based, designed for poor networks (handles packet loss and jitter). Better for: professional broadcast over internet (remote reporters). Supports encryption. Lower latency than RTMP. WebRTC: Ultra-low latency (<1s), browser-native (no software needed). Best for: browser-based streaming (screen share, webcam). Downside: more complex, harder to ingest at scale. Use RTMP for: standard streaming (most cases). Use SRT for: professional/remote broadcast over unreliable internet. Use WebRTC for: browser-based low-latency streaming.

**4.** Adaptive Bitrate (ABR) streaming: Transcoder creates multiple quality renditions (1080p, 720p, 480p). Each rendition is segmented independently (same timestamp boundaries). Master playlist lists all renditions with bandwidth info. Player: (1) Starts with lowest quality, (2) Measures download speed of each segment, (3) If segment downloaded faster than its duration → switch up, (4) If segment downloaded slower → switch down, (5) Maintains buffer (typically 3-6 segments ahead). Algorithms: simple throughput-based, or sophisticated (like BBA — Buffer-Based Approach). Key: segments at same timestamp across qualities = seamless switching without rebuffering.

**5.** Live e-commerce platform: Video streaming: RTMP ingest → transcode → LL-HLS (2-5s latency for reactions to products). Product overlay: API sends product data synced with video timestamps (SCTE-35 markers or custom metadata). Live chat: WebSocket + Redis Pub/Sub for real-time comments. Reactions: WebSocket for live emoji reactions (throttled). Purchase: "Buy Now" button synced with current product shown. Cart: Redis for real-time cart, PostgreSQL for order placement. Architecture: seller's phone → RTMP → MediaLive → LL-HLS → CloudFront → viewer's phone/browser. WebSocket server for chat, reactions, product sync. API server for purchases, inventory checks. Analytics: Kafka for real-time viewership, engagement, conversion tracking. Scale: CDN for video, horizontally scaled WebSocket servers behind NLB.

</details>

---

*Next: [../08-ai-systems/01-rag-pipelines.md](../08-ai-systems/01-rag-pipelines.md)*
