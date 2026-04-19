# 🏗️ WebRTC Architectures (Mesh, SFU, MCU)

---

## 1. Simple Explanation (Beginner Level)

When more than 2 people join a video call, you need an architecture to manage all the connections. There are three approaches:

```
Mesh:  Everyone connects to everyone (P2P)
SFU:   Everyone sends to a server, server forwards to everyone
MCU:   Everyone sends to a server, server mixes into one stream
```

---

## 2. Real-World Analogy

| Architecture | Analogy |
|---|---|
| **Mesh** | Group conversation where everyone talks directly to each other — works with 3-4 people, chaos with 20 |
| **SFU** | Conference room with a PA system — you speak into one mic, speakers broadcast to everyone separately |
| **MCU** | TV news panel — director mixes all camera feeds into one composite output |

---

## 3. Technical Working (Step-by-Step)

### Architecture Comparison

```
MESH (P2P):                          
  A ←──→ B         Connections: n(n-1)/2
  │╲   ╱│         4 users = 6 connections
  │  ╲╱  │         Each user uploads n-1 streams
  │  ╱╲  │         
  │╱   ╲│         
  C ←──→ D         

SFU (Selective Forwarding Unit):     
       ┌─────┐     Connections: n
  A ──→│     │──→ B  Each user uploads 1 stream
  B ──→│ SFU │──→ A  Server forwards (no transcoding)
  C ──→│     │──→ D  Download: n-1 streams per user
  D ──→│     │──→ C  
       └─────┘     

MCU (Multipoint Control Unit):       
       ┌─────┐     Connections: n
  A ──→│     │     Each user uploads 1 stream
  B ──→│ MCU │──→ All  Server mixes into 1 composite
  C ──→│     │     Download: 1 stream per user
  D ──→│     │     Server CPU: VERY HIGH (transcoding)
       └─────┘     
```

### Detailed Comparison

| Feature | Mesh | SFU | MCU |
|---|---|---|---|
| **Max users** | 3-4 | 50-100 | 50-100 |
| **Server cost** | None (P2P) | Medium (forwarding) | Very High (transcoding) |
| **Client upload** | (n-1) streams | 1 stream | 1 stream |
| **Client download** | (n-1) streams | (n-1) streams | 1 stream |
| **Latency** | Lowest (direct) | Low (~50ms added) | Medium (~200ms added) |
| **Server CPU** | None | Low | Very High |
| **Quality control** | Each peer decides | SFU can select layers | MCU controls everything |
| **Recording** | Hard | Easy (server has streams) | Easy |
| **Scalability** | ❌ Poor | ✅ Good | ⚠️ CPU-limited |
| **Used by** | Small apps | Google Meet, Discord, Zoom | Legacy systems |

### SFU with Simulcast

```
┌──────────────────────────────────────────────────────────┐
│              SFU + SIMULCAST                              │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Sender A sends 3 quality layers:                        │
│  ┌────────────────────────────────────┐                  │
│  │ High:   1080p @ 2.5 Mbps          │                  │
│  │ Medium: 720p  @ 1.0 Mbps          │  ──→  SFU        │
│  │ Low:    360p  @ 0.3 Mbps          │                  │
│  └────────────────────────────────────┘                  │
│                                                          │
│  SFU decides which layer to forward:                     │
│  ├── User B (good WiFi) → receives High (1080p)         │
│  ├── User C (4G mobile) → receives Medium (720p)        │
│  ├── User D (slow network) → receives Low (360p)        │
│  └── User E (screen pinned) → receives High for          │
│       pinned, Low for others (bandwidth optimization)    │
│                                                          │
│  Key: SFU does NOT transcode!                            │
│  It just selects which pre-encoded layer to forward.     │
│  This is why SFU is lightweight vs MCU.                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### SFU with SVC (Scalable Video Coding)

```
Traditional Simulcast:
  Encoder produces 3 separate streams (3x encoding cost)
  
  [1080p stream] [720p stream] [360p stream]

SVC (Scalable Video Coding):
  Encoder produces 1 layered stream
  
  [Base Layer: 360p] + [Enhancement 1: 720p] + [Enhancement 2: 1080p]
  
  SFU strips layers based on receiver capability:
  ├── Good network → all layers (1080p)
  ├── Medium network → base + enhancement 1 (720p)
  └── Poor network → base only (360p)
  
  Benefit: Sender encodes once, SFU just drops layers
```

---

## 4. Where Used in Real Systems?

| Platform | Architecture | Details |
|---|---|---|
| **Google Meet** | SFU (Odin) | Custom SFU, simulcast, up to 500 participants |
| **Zoom** | SFU + MCU hybrid | SFU for gallery, MCU for composite layouts |
| **Discord** | SFU (mediasoup-based) | Voice + video channels |
| **Jitsi Meet** | SFU (Jitsi Videobridge) | Open-source, self-hostable |
| **Twilio** | SFU | Video API, up to 50 participants |
| **Daily.co** | SFU | Developer-focused video API |

---

## 5. Practical Example

### SFU Server with mediasoup (Node.js)
```javascript
const mediasoup = require('mediasoup');
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: '*' } });

let worker;
let router;
const peers = new Map(); // peerId → { transports, producers, consumers }

// Initialize mediasoup worker
async function initMediasoup() {
  worker = await mediasoup.createWorker({
    logLevel: 'warn',
    rtcMinPort: 10000,
    rtcMaxPort: 10100,
  });
  
  router = await worker.createRouter({
    mediaCodecs: [
      {
        kind: 'audio',
        mimeType: 'audio/opus',
        clockRate: 48000,
        channels: 2,
      },
      {
        kind: 'video',
        mimeType: 'video/VP8',
        clockRate: 90000,
        parameters: { 'x-google-start-bitrate': 1000 },
      },
    ],
  });
  
  console.log('mediasoup router created');
}

io.on('connection', (socket) => {
  console.log('Peer connected:', socket.id);
  
  peers.set(socket.id, {
    transports: new Map(),
    producers: new Map(),
    consumers: new Map(),
  });
  
  // Send router capabilities to client
  socket.emit('router-rtp-capabilities', router.rtpCapabilities);
  
  // Create WebRTC transport (for sending OR receiving)
  socket.on('create-transport', async ({ direction }, callback) => {
    const transport = await router.createWebRtcTransport({
      listenIps: [{ ip: '0.0.0.0', announcedIp: process.env.PUBLIC_IP }],
      enableUdp: true,
      enableTcp: true, // Fallback
      preferUdp: true,
      initialAvailableOutgoingBitrate: 1000000,
    });
    
    peers.get(socket.id).transports.set(transport.id, transport);
    
    callback({
      id: transport.id,
      iceParameters: transport.iceParameters,
      iceCandidates: transport.iceCandidates,
      dtlsParameters: transport.dtlsParameters,
    });
  });
  
  // Connect transport
  socket.on('connect-transport', async ({ transportId, dtlsParameters }, callback) => {
    const transport = peers.get(socket.id).transports.get(transportId);
    await transport.connect({ dtlsParameters });
    callback();
  });
  
  // Produce (send media)
  socket.on('produce', async ({ transportId, kind, rtpParameters }, callback) => {
    const transport = peers.get(socket.id).transports.get(transportId);
    
    const producer = await transport.produce({ kind, rtpParameters });
    peers.get(socket.id).producers.set(producer.id, producer);
    
    // Notify all other peers about new producer
    socket.broadcast.emit('new-producer', {
      producerId: producer.id,
      peerId: socket.id,
      kind: producer.kind,
    });
    
    callback({ producerId: producer.id });
  });
  
  // Consume (receive media from another peer's producer)
  socket.on('consume', async ({ producerId, rtpCapabilities, transportId }, callback) => {
    if (!router.canConsume({ producerId, rtpCapabilities })) {
      return callback({ error: 'Cannot consume' });
    }
    
    const transport = peers.get(socket.id).transports.get(transportId);
    
    const consumer = await transport.consume({
      producerId,
      rtpCapabilities,
      paused: true, // Start paused, resume when client is ready
    });
    
    peers.get(socket.id).consumers.set(consumer.id, consumer);
    
    callback({
      consumerId: consumer.id,
      producerId,
      kind: consumer.kind,
      rtpParameters: consumer.rtpParameters,
    });
  });
  
  // Resume consumer
  socket.on('resume-consumer', async ({ consumerId }) => {
    const consumer = peers.get(socket.id).consumers.get(consumerId);
    await consumer.resume();
  });
  
  // Disconnect cleanup
  socket.on('disconnect', () => {
    const peer = peers.get(socket.id);
    if (peer) {
      peer.transports.forEach(t => t.close());
      peers.delete(socket.id);
    }
    socket.broadcast.emit('peer-left', { peerId: socket.id });
  });
});

initMediasoup().then(() => {
  server.listen(3000, () => console.log('SFU server on port 3000'));
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using Mesh for 10+ person calls | Use SFU — mesh doesn't scale beyond 4-5 |
| Running MCU when you can use SFU | SFU is 10x cheaper (no transcoding CPU cost) |
| Not implementing simulcast | Without simulcast, all receivers get same quality |
| Single SFU server for global users | Deploy SFU in multiple regions (cascading SFUs) |
| Not handling network changes (WiFi → 4G) | Implement bandwidth estimation and layer switching |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│       WEBRTC ARCHITECTURES                            │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Mesh: P2P, max 3-4 users, no server cost            │
│  SFU: Server forwards, 50+ users, low CPU            │
│  MCU: Server mixes, 50+ users, very high CPU         │
│                                                      │
│  Industry standard: SFU + Simulcast                  │
│  ├── Each sender: 3 quality layers                   │
│  ├── SFU selects best layer per receiver             │
│  └── No transcoding = low server cost                │
│                                                      │
│  Popular SFU frameworks:                             │
│  ├── mediasoup (Node.js) — most popular              │
│  ├── Janus (C) — mature, plugins                     │
│  ├── LiveKit (Go) — modern, easy                     │
│  └── Jitsi Videobridge (Java) — open-source          │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why is SFU preferred over MCU in modern video conferencing?**
2. **What is simulcast and why is it essential for SFU?**
3. **Design the architecture for a 1000-person webinar with Q&A.**
4. **How do cascading SFUs work for global video calls?**
5. **Google Meet supports 500 participants. How is this possible with SFU?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** SFU advantages over MCU: (1) CPU: SFU just forwards packets (no transcoding) — 10-100x less CPU per room. MCU must decode all incoming streams, composite them, and re-encode. (2) Cost: SFU server can handle 100+ rooms; MCU server handles maybe 5-10 rooms. (3) Latency: SFU adds ~50ms (forwarding). MCU adds ~200-500ms (decode + composite + encode). (4) Quality: SFU preserves original quality per stream. MCU's composite reduces everyone to one resolution. (5) Flexibility: SFU clients can choose layout (gallery, speaker, pinned). MCU locks one layout for everyone. MCU is only used now for specific cases: legacy SIP/H.323 interop, or when clients have extremely limited bandwidth (only download 1 stream).

**2.** Simulcast: sender encodes their video at multiple qualities simultaneously (e.g., 1080p + 720p + 360p). SFU receives all layers and selects which to forward per receiver. Why essential: without simulcast, SFU sends the same stream to everyone. If one receiver has slow internet, you must lower quality for everyone (OR that user gets buffering). With simulcast: good-network users get 1080p, poor-network users get 360p — independently. Cost: sender encodes 3 streams (more CPU/bandwidth from sender). But modern devices handle this easily. Alternative: SVC (Scalable Video Coding) — one layered stream, SFU strips layers.

**3.** 1000-person webinar: Speakers (5 max): send media via WebRTC to SFU. SFU forwards speaker video/audio to all 1000 viewers. But: SFU sending 1000 × 5 streams = 5000 outbound streams — too much for one SFU. Solution: Cascading SFUs (3-5 regional SFUs). Primary SFU receives from speakers → forwards to regional SFUs → regional SFUs forward to local viewers. Alternatively: convert WebRTC to HLS/DASH for viewers (accept 5-10s delay for massive scale). Q&A: WebSocket for text questions. "Raise hand" → moderator promotes viewer to speaker (viewer starts producing to SFU). Chat: WebSocket pub/sub (Redis) for real-time chat alongside video. Recording: SFU records speaker streams server-side.

**4.** Cascading SFUs: Problem — User A in India, User B in US, User C in Europe. Single SFU in US → India users get 200ms latency. Solution: deploy SFUs in each region, connect them: India SFU ←→ US SFU ←→ Europe SFU. Each user connects to nearest SFU. SFU forwards media to other SFUs (inter-SFU link). Each remote SFU then distributes to local users. Latency: User sees local peers with ~50ms, remote peers with ~150ms (inter-SFU hop). This is how Google Meet, Zoom, and LiveKit handle global calls. Challenge: bandwidth between SFUs — need dedicated links or high-quality internet between regions.

**5.** Google Meet with 500 participants: Not all 500 send video. Meeting modes: (1) Only active speakers send video (voice activity detection), (2) Most participants are "viewers" — only receive, don't send, (3) Gallery view shows top ~49 tiles (not all 500), (4) Tiles not visible → don't receive video for them. SFU optimization: only forward streams that are actually being rendered. With simulcast: pinned speaker gets high quality, gallery tiles get low quality (360p). Audio: mix top 3 speakers server-side, send one audio stream. Result: actual bandwidth per client = ~3-5 streams (not 499). The SFU handles the intelligence of "who needs what." Plus cascading SFUs across Google's global infrastructure handle geographic distribution.

</details>

---

*Next: [04-sfu-design-mediasoup.md](./04-sfu-design-mediasoup.md)*
