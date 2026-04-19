# 🎬 YouTube / Netflix System Design

---

## 1. Simple Explanation (Beginner Level)

**Video Platform Design** = Building a system where users upload videos, the system processes/stores them, and millions of viewers watch them simultaneously with smooth playback.

```
Upload: User uploads 1 GB video → System transcodes it into 
        multiple resolutions (1080p, 720p, 480p, 360p) →
        Stores on CDN worldwide

Watch:  User clicks play → CDN serves nearest copy →
        Adaptive bitrate adjusts quality based on bandwidth
```

The hard parts: petabytes of storage, transcoding at scale, global delivery, and smooth streaming.

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **Video upload** | Sending a big parcel to a warehouse |
| **Transcoding** | Warehouse creates copies in different sizes (small, medium, large) |
| **CDN** | Franchise stores in every city — same product, delivered from nearest store |
| **Adaptive bitrate** | Auto-adjusting AC temperature based on room — video quality adjusts to your internet speed |
| **Chunking** | Cutting a movie into scenes — you can start watching scene 5 without downloading scene 1-4 |

---

## 3. Technical Working (Step-by-Step)

### Video Upload Pipeline

```
┌──────────────────────────────────────────────────────────┐
│       VIDEO UPLOAD PIPELINE                               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  User → Upload 1 GB video file                           │
│         │                                                │
│         ▼                                                │
│  1. Upload Service                                       │
│     ├── Multipart/resumable upload (handle large files)  │
│     ├── Upload to S3/GCS (object storage)                │
│     ├── Generate video_id (UUID)                         │
│     └── Return upload_id to user                         │
│         │                                                │
│         ▼                                                │
│  2. Message Queue (SQS/Kafka)                            │
│     Event: { video_id, s3_path, user_id }                │
│         │                                                │
│         ▼                                                │
│  3. Transcoding Service (Workers)                        │
│     ├── Download original from S3                        │
│     ├── FFmpeg transcode into multiple resolutions:      │
│     │   ├── 2160p (4K)  — 20 Mbps                       │
│     │   ├── 1080p (HD)  — 5 Mbps                        │
│     │   ├── 720p        — 2.5 Mbps                      │
│     │   ├── 480p        — 1 Mbps                        │
│     │   └── 360p        — 0.5 Mbps                      │
│     ├── Generate HLS/DASH segments (10-sec chunks)       │
│     ├── Extract thumbnails (every 10 seconds)            │
│     └── Upload all variants to S3 + CDN                  │
│         │                                                │
│         ▼                                                │
│  4. Metadata Service                                     │
│     ├── Update video status: "ready"                     │
│     ├── Store metadata in DB (title, description, etc.)  │
│     └── Notify user: "Video is live!"                    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Transcoding Architecture

```
┌──────────────────────────────────────────────────────────┐
│       TRANSCODING AT SCALE                                │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Challenge: 500 hours of video uploaded every minute      │
│  (YouTube's actual number!)                              │
│                                                          │
│  Original: 1 GB, 1080p, 30 fps, H.264                   │
│       │                                                  │
│       ▼                                                  │
│  ┌─────────────────────────────────────────────┐         │
│  │ Transcoding DAG (Directed Acyclic Graph)    │         │
│  │                                             │         │
│  │  Split video into segments (parallel)       │         │
│  │       │                                     │         │
│  │  Seg1  Seg2  Seg3  Seg4  Seg5 ... Seg100    │         │
│  │   │     │     │     │     │         │       │         │
│  │   ▼     ▼     ▼     ▼     ▼         ▼       │         │
│  │  [Transcode each segment in parallel]       │         │
│  │  1080p → 720p → 480p → 360p                 │         │
│  │   │     │     │     │     │         │       │         │
│  │   ▼     ▼     ▼     ▼     ▼         ▼       │         │
│  │  [Merge segments per resolution]            │         │
│  │   │                                         │         │
│  │   ▼                                         │         │
│  │  Generate manifest files (HLS .m3u8)        │         │
│  └─────────────────────────────────────────────┘         │
│                                                          │
│  Parallel transcoding:                                   │
│  1 hour video → split into 360 x 10-sec segments        │
│  Each segment transcoded independently on different      │
│  workers → 100 workers = 3.6 segments each               │
│  Total time: ~5 min instead of 2 hours                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Video Streaming (HLS / DASH)

```
┌──────────────────────────────────────────────────────────┐
│       ADAPTIVE BITRATE STREAMING (ABR)                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  HLS (HTTP Live Streaming) — Apple, most common          │
│  DASH (Dynamic Adaptive Streaming) — open standard       │
│                                                          │
│  How it works:                                           │
│                                                          │
│  1. Client requests master.m3u8 (manifest file)          │
│     ┌──────────────────────────────────┐                 │
│     │ #EXTM3U                          │                 │
│     │ #EXT-X-STREAM-INF:BANDWIDTH=5M   │                │
│     │ 1080p/playlist.m3u8              │                 │
│     │ #EXT-X-STREAM-INF:BANDWIDTH=2.5M │                │
│     │ 720p/playlist.m3u8              │                  │
│     │ #EXT-X-STREAM-INF:BANDWIDTH=1M   │                │
│     │ 480p/playlist.m3u8              │                  │
│     └──────────────────────────────────┘                 │
│                                                          │
│  2. Client picks quality based on bandwidth              │
│     Fast internet → 1080p                                │
│     Slow internet → 480p                                 │
│                                                          │
│  3. Downloads 10-second chunks one at a time             │
│     chunk001.ts, chunk002.ts, chunk003.ts...             │
│                                                          │
│  4. Bandwidth changes mid-stream:                        │
│     chunk001.ts (1080p, 5 Mbps)                          │
│     chunk002.ts (1080p, 5 Mbps)                          │
│     chunk003.ts (720p, 2.5 Mbps) ← bandwidth dropped    │
│     chunk004.ts (720p, 2.5 Mbps)                         │
│     chunk005.ts (1080p, 5 Mbps) ← bandwidth recovered   │
│                                                          │
│  Player buffers 30-60 sec ahead to prevent buffering     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### CDN + Global Distribution

```
┌──────────────────────────────────────────────────────────┐
│       CDN ARCHITECTURE                                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Origin: S3 bucket (US-East)                             │
│       │                                                  │
│       ▼                                                  │
│  ┌────────────┐                                         │
│  │ CDN Edge   │ ← Popular videos cached here             │
│  │ Mumbai     │                                          │
│  │ 50TB cache │                                          │
│  └────────────┘                                         │
│  ┌────────────┐                                         │
│  │ CDN Edge   │                                          │
│  │ Tokyo      │                                          │
│  │ 50TB cache │                                          │
│  └────────────┘                                         │
│  ┌────────────┐                                         │
│  │ CDN Edge   │                                          │
│  │ London     │                                          │
│  │ 50TB cache │                                          │
│  └────────────┘                                         │
│                                                          │
│  Cache Strategy:                                         │
│  ├── Hot videos (top 20%): cached at ALL edges            │
│  ├── Warm videos: cached at regional PoPs only           │
│  └── Cold videos (long tail): served from origin         │
│                                                          │
│  YouTube/Netflix: own CDN (YouTube = Google's CDN,       │
│  Netflix = Open Connect Appliances in ISP data centers)  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Recommendation System (High Level)

```
┌──────────────────────────────────────────────────────────┐
│       RECOMMENDATION ENGINE                               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────┐                                       │
│  │ User Signals │                                       │
│  │ Watch history│                                       │
│  │ Likes/saves  │                                       │
│  │ Search queries│                                      │
│  │ Watch time   │                                       │
│  └──────┬───────┘                                       │
│         │                                                │
│         ▼                                                │
│  ┌──────────────────────────────────────────┐            │
│  │ Two-stage recommendation pipeline       │             │
│  │                                         │             │
│  │ Stage 1: Candidate Generation (fast)    │             │
│  │ ├── Collaborative filtering             │             │
│  │ │   "Users like you also watched..."    │             │
│  │ ├── Content-based                       │             │
│  │ │   "Similar genre, director, actors"   │             │
│  │ └── Returns ~1000 candidates            │             │
│  │                                         │             │
│  │ Stage 2: Ranking (ML model)             │             │
│  │ ├── Input: user features + video features│            │
│  │ ├── Predict: P(user watches > 50%)      │             │
│  │ ├── Sort by predicted engagement        │             │
│  │ └── Returns top 50 recommendations      │             │
│  └──────────────────────────────────────────┘            │
│         │                                                │
│         ▼                                                │
│  ┌──────────────┐                                       │
│  │ Homepage Feed│ ← Personalized for each user          │
│  └──────────────┘                                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Platform | Key Architecture Decision |
|---|---|
| **YouTube** | Google CDN, parallel transcoding with Borg, Vitess for MySQL sharding |
| **Netflix** | Open Connect (own CDN in ISP DCs), microservices (600+), pre-positioned content |
| **Twitch** | Low-latency HLS (LL-HLS), FTL protocol for real-time streaming |
| **Disney+** | AWS-based, BAMTech streaming infrastructure |
| **TikTok** | Short-form optimized: lightweight HLS, aggressive caching, ByteDance CDN |

---

## 5. Practical Example

### Video Upload + Streaming Service (Node.js)
```javascript
const express = require('express');
const multer = require('multer');
const { exec } = require('child_process');
const path = require('path');
const fs = require('fs');
const { v4: uuidv4 } = require('uuid');
const Redis = require('ioredis');

const app = express();
const redis = new Redis();
const upload = multer({ dest: 'uploads/' });

// ========== VIDEO UPLOAD ==========

app.post('/api/videos/upload', upload.single('video'), async (req, res) => {
  const videoId = uuidv4();
  const inputPath = req.file.path;
  const outputDir = path.join('processed', videoId);
  
  fs.mkdirSync(outputDir, { recursive: true });
  
  // Store metadata
  const metadata = {
    id: videoId,
    title: req.body.title || 'Untitled',
    status: 'processing',
    uploadedAt: new Date().toISOString(),
    originalSize: req.file.size,
    resolutions: {}
  };
  
  await redis.set(`video:${videoId}`, JSON.stringify(metadata));
  
  // Start transcoding (async)
  transcodeVideo(videoId, inputPath, outputDir).catch(console.error);
  
  res.json({ 
    videoId, 
    status: 'processing',
    message: 'Video uploaded. Transcoding in progress.' 
  });
});

// ========== TRANSCODING ==========

async function transcodeVideo(videoId, inputPath, outputDir) {
  const resolutions = [
    { name: '1080p', width: 1920, height: 1080, bitrate: '5000k' },
    { name: '720p', width: 1280, height: 720, bitrate: '2500k' },
    { name: '480p', width: 854, height: 480, bitrate: '1000k' },
    { name: '360p', width: 640, height: 360, bitrate: '500k' }
  ];
  
  const metadata = JSON.parse(await redis.get(`video:${videoId}`));
  
  for (const res of resolutions) {
    const resDir = path.join(outputDir, res.name);
    fs.mkdirSync(resDir, { recursive: true });
    
    // FFmpeg: transcode + create HLS segments
    const ffmpegCmd = [
      'ffmpeg', '-i', inputPath,
      '-vf', `scale=${res.width}:${res.height}`,
      '-b:v', res.bitrate,
      '-c:v', 'libx264',
      '-c:a', 'aac',
      '-hls_time', '10',                // 10-second segments
      '-hls_playlist_type', 'vod',
      '-hls_segment_filename', `${resDir}/segment_%03d.ts`,
      `${resDir}/playlist.m3u8`
    ].join(' ');
    
    await execPromise(ffmpegCmd);
    metadata.resolutions[res.name] = `${resDir}/playlist.m3u8`;
    
    console.log(`Transcoded ${videoId} → ${res.name}`);
  }
  
  // Generate master playlist
  const masterPlaylist = generateMasterPlaylist(videoId, resolutions, outputDir);
  
  // Generate thumbnails
  const thumbCmd = `ffmpeg -i ${inputPath} -vf "fps=1/10,scale=320:180" ${outputDir}/thumb_%03d.jpg`;
  await execPromise(thumbCmd);
  
  // Update metadata
  metadata.status = 'ready';
  metadata.masterPlaylist = `processed/${videoId}/master.m3u8`;
  metadata.processedAt = new Date().toISOString();
  await redis.set(`video:${videoId}`, JSON.stringify(metadata));
  
  // Cleanup original file
  fs.unlinkSync(inputPath);
  
  console.log(`Video ${videoId} processing complete!`);
}

function generateMasterPlaylist(videoId, resolutions, outputDir) {
  const lines = ['#EXTM3U'];
  
  const bandwidths = { '1080p': 5000000, '720p': 2500000, '480p': 1000000, '360p': 500000 };
  
  for (const res of resolutions) {
    lines.push(`#EXT-X-STREAM-INF:BANDWIDTH=${bandwidths[res.name]},RESOLUTION=${res.width}x${res.height}`);
    lines.push(`${res.name}/playlist.m3u8`);
  }
  
  const content = lines.join('\n');
  fs.writeFileSync(path.join(outputDir, 'master.m3u8'), content);
  return content;
}

// ========== VIDEO STREAMING ==========

app.get('/api/videos/:videoId/stream', async (req, res) => {
  const { videoId } = req.params;
  const metadata = JSON.parse(await redis.get(`video:${videoId}`));
  
  if (!metadata || metadata.status !== 'ready') {
    return res.status(404).json({ error: 'Video not found or still processing' });
  }
  
  // Track view
  await redis.hincrby(`views:${videoId}`, 'total', 1);
  await redis.hincrby(`views:${videoId}`, new Date().toISOString().split('T')[0], 1);
  
  // Serve master playlist
  const playlistPath = metadata.masterPlaylist;
  res.setHeader('Content-Type', 'application/vnd.apple.mpegurl');
  res.sendFile(path.resolve(playlistPath));
});

// Serve HLS segments and playlists
app.use('/processed', express.static('processed'));

// ========== WATCH HISTORY + RESUME ==========

app.post('/api/videos/:videoId/progress', express.json(), async (req, res) => {
  const { videoId } = req.params;
  const { userId, currentTime, duration } = req.body;
  
  await redis.hset(`progress:${userId}`, videoId, JSON.stringify({
    currentTime,
    duration,
    percentage: Math.round((currentTime / duration) * 100),
    updatedAt: Date.now()
  }));
  
  res.json({ saved: true });
});

app.get('/api/users/:userId/continue-watching', async (req, res) => {
  const { userId } = req.params;
  const progress = await redis.hgetall(`progress:${userId}`);
  
  const videos = [];
  for (const [videoId, data] of Object.entries(progress)) {
    const parsed = JSON.parse(data);
    if (parsed.percentage < 95) { // Not finished
      const metadata = JSON.parse(await redis.get(`video:${videoId}`) || '{}');
      videos.push({ videoId, title: metadata.title, ...parsed });
    }
  }
  
  // Sort by most recently watched
  videos.sort((a, b) => b.updatedAt - a.updatedAt);
  res.json({ continueWatching: videos.slice(0, 10) });
});

// ========== SIMPLE RECOMMENDATION ==========

app.get('/api/recommendations/:userId', async (req, res) => {
  const { userId } = req.params;
  
  // Simple content-based recommendation
  // In production: ML model (collaborative filtering + neural nets)
  const watchHistory = await redis.hgetall(`progress:${userId}`);
  const watchedIds = Object.keys(watchHistory);
  
  // Get tags of watched videos
  const tagCounts = {};
  for (const videoId of watchedIds) {
    const meta = JSON.parse(await redis.get(`video:${videoId}`) || '{}');
    if (meta.tags) {
      meta.tags.forEach(tag => { tagCounts[tag] = (tagCounts[tag] || 0) + 1; });
    }
  }
  
  // Find videos with similar tags (not yet watched)
  // In production: use a proper search engine or ML pipeline
  res.json({ 
    recommendations: [],
    basedOn: tagCounts,
    message: 'Full ML pipeline needed for production recommendations' 
  });
});

function execPromise(cmd) {
  return new Promise((resolve, reject) => {
    exec(cmd, (err, stdout, stderr) => {
      if (err) reject(err);
      else resolve(stdout);
    });
  });
}

app.listen(3000, () => console.log('Video Platform on port 3000'));
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Transcoding synchronously during upload | Async via message queue — return immediately, process in background |
| Storing only one resolution | Transcode into 4-5 resolutions for adaptive bitrate |
| Serving videos from origin server | Use CDN — edge servers close to users |
| Single monolithic video file | HLS/DASH chunking — 10-sec segments for seek + ABR |
| No resumable upload | Use tus protocol or multipart upload for large files |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       VIDEO PLATFORM DESIGN                               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Upload Pipeline:                                        │
│  Resumable upload → S3 → Queue → Transcode (parallel)    │
│  → HLS segments → CDN → Ready                            │
│                                                          │
│  Streaming:                                              │
│  Client → CDN edge → master.m3u8 → pick quality →        │
│  download chunks → adaptive bitrate switching            │
│                                                          │
│  Key Numbers:                                            │
│  ├── YouTube: 500 hrs uploaded/min, 1B hours watched/day │
│  ├── Netflix: 17% of global internet traffic             │
│  ├── Storage: 1 video × 5 resolutions × 2 codecs = 10x  │
│  └── CDN: 95%+ of traffic served from edge               │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why do video platforms use HLS/DASH chunking instead of serving a single file?**
2. **How would you design the transcoding pipeline to handle 500 hours of video uploaded per minute?**
3. **Explain how Netflix's Open Connect works differently from a traditional CDN.**
4. **Design the "Continue Watching" feature — how do you track and resume playback?**
5. **How does adaptive bitrate streaming work at the protocol level?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Single file problems: (a) User must download entire file before playing — 1 GB for a 1-hour video = unacceptable wait. (b) Seeking requires downloading everything before the seek point. (c) Can't switch quality mid-stream. (d) No CDN caching efficiency (entire file or nothing). Chunking solves all: (a) Start playing after first 10-sec chunk downloads (~5 MB). (b) Seek to any point — just download that chunk. (c) Switch quality at chunk boundaries (every 10 seconds). (d) CDN caches individual chunks — popular chunks (beginning of videos) stay cached. (e) Parallel download of chunks for faster buffering. HLS: .m3u8 playlist + .ts segments (Apple). DASH: .mpd manifest + .mp4 segments (open standard). Industry moving toward CMAF (Common Media Application Format) — single segment format for both.

**2.** 500 hours/min transcoding: (a) Parallel segment processing: split each video into 10-sec segments. 1 hour = 360 segments. Each segment transcoded independently → massively parallel. (b) Worker pool: Kubernetes cluster with GPU-enabled workers (NVIDIA T4/V100). Each worker handles 1 segment × 1 resolution. For 1 video (1 hour, 5 resolutions): 360 × 5 = 1800 tasks. With 200 workers: ~9 batches = ~5 min total. (c) Queue management: Kafka/SQS with priority queues (premium users first). Backpressure: if queue grows > threshold, auto-scale workers. (d) Cost optimization: Spot instances for transcoding (60-80% savings). Pre-emption handling: checkpoint progress, resume on new instance. (e) DAG execution: use Temporal/Airflow for workflow orchestration. Dependencies: split → transcode → merge → generate manifest → upload to CDN.

**3.** Netflix Open Connect: traditional CDN (Akamai, CloudFront) — shared infrastructure, Netflix has no control over hardware, data goes CDN PoP → ISP → user. Open Connect: Netflix places custom hardware boxes (OCAs — Open Connect Appliances) directly inside ISP data centers. During off-peak hours (2-6 AM), Netflix pre-fills OCAs with content likely to be popular in that region (based on ML predictions). When user watches: data travels from OCA inside their ISP → zero public internet traversal. Result: lower latency, higher quality, ISP saves bandwidth (no traffic leaving their network). Netflix serves 95%+ of traffic from OCAs. Each OCA: custom FreeBSD server with 100TB+ SSDs, 100 Gbps NIC. Netflix provides hardware + software for free to ISPs (win-win).

**4.** Continue Watching: (a) Client-side: video player reports progress every 10-30 seconds. Payload: {videoId, currentTime, duration, timestamp}. (b) API: POST /api/progress → store in Redis hash: progress:{userId} → {videoId: {time, duration, %}}. (c) Resume: GET /api/continue-watching → return videos where progress < 95%. Sort by lastUpdated DESC. Limit to 10-20 items. (d) Playback resume: player loads master.m3u8, calculates which chunk contains the resume timestamp. E.g., resume at 5:30 → chunk = Math.floor(330 / 10) = chunk_033. Request chunk_033.ts → start playback. (e) Cross-device: progress stored server-side → watch on phone, resume on TV. (f) Edge cases: video re-uploaded (version changed) → invalidate progress. Video deleted → remove from continue watching. Multiple profiles (Netflix) → separate progress per profile.

**5.** ABR at protocol level (HLS): (a) Client requests master.m3u8 → contains list of available qualities with bandwidth requirements. (b) Client measures available bandwidth (from download speed of previous chunks). (c) ABR algorithm selects quality: if downloadTime(chunk) < chunkDuration → bandwidth sufficient → try higher quality. If downloadTime(chunk) > chunkDuration → buffer depleting → switch to lower quality. (d) Buffer-based: maintain 30-60 sec buffer. Buffer > 30s → try higher quality. Buffer < 15s → switch down. Buffer < 5s → switch to lowest quality immediately. (e) Netflix's algorithm: uses throughput prediction (moving average of last 5 chunks) + buffer level. Conservative: only switches up when confident. Aggressive switches down to prevent rebuffering. (f) Quality switching happens at chunk boundaries only → seamless transition (both chunks start with keyframe/IDR frame). Codec: H.264 (compatibility), H.265/HEVC (50% smaller, newer devices), AV1 (open, best compression, Netflix/YouTube adopting).

</details>

---

*Next: [08-hotel-reservation.md](./08-hotel-reservation.md)*
