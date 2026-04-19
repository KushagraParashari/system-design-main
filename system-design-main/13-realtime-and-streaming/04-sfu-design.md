# 🎯 SFU Design with mediasoup

---

## 1. Simple Explanation (Beginner Level)

**mediasoup** is the most popular open-source SFU (Selective Forwarding Unit) library for Node.js. It handles the hard parts of WebRTC — media routing, bandwidth estimation, simulcast layer selection — so you focus on your app logic.

```
Your App:
├── Signaling (Socket.IO / WebSocket) — you build this
├── Business Logic (rooms, auth, recording) — you build this
└── Media Handling (receive/forward video/audio) — mediasoup does this
```

---

## 2. Real-World Analogy

| mediasoup Concept | Analogy |
|---|---|
| **Worker** | A factory building with machinery (uses one CPU core) |
| **Router** | A room in the factory where media flows get routed |
| **Transport** | A road connecting a person to the factory |
| **Producer** | A person speaking into a microphone (sending media) |
| **Consumer** | A person wearing headphones (receiving media) |

---

## 3. Technical Working (Step-by-Step)

### mediasoup Architecture

```
┌──────────────────────────────────────────────────────────┐
│              MEDIASOUP ARCHITECTURE                       │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Node.js Process                                         │
│  │                                                       │
│  ├── Worker 1 (C++ subprocess, 1 CPU core)               │
│  │   ├── Router (Room "engineering")                     │
│  │   │   ├── Transport → Producer (User A video)         │
│  │   │   ├── Transport → Producer (User A audio)         │
│  │   │   ├── Transport → Consumer (User A ← B video)     │
│  │   │   ├── Transport → Producer (User B video)         │
│  │   │   ├── Transport → Producer (User B audio)         │
│  │   │   └── Transport → Consumer (User B ← A video)     │
│  │   │                                                   │
│  │   └── Router (Room "design")                          │
│  │       └── ... more transports/producers/consumers     │
│  │                                                       │
│  ├── Worker 2 (another CPU core)                         │
│  │   └── Router (Room "standup")                         │
│  │       └── ...                                         │
│  │                                                       │
│  └── Worker 3                                            │
│      └── Router (Room "all-hands")                       │
│                                                          │
│  Rule: 1 Worker per CPU core                             │
│  A Worker can have many Routers                          │
│  A Router can have many Transports                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Transport Types

```
┌──────────────────────────────────────────────────────────┐
│              TRANSPORT TYPES                              │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  WebRtcTransport:                                        │
│  ├── For browser clients (standard WebRTC)               │
│  ├── Uses ICE + DTLS                                     │
│  └── Most common                                         │
│                                                          │
│  PlainTransport:                                         │
│  ├── For RTP/RTCP without WebRTC                         │
│  ├── FFmpeg, GStreamer integration                        │
│  └── Used for recording, streaming to RTMP               │
│                                                          │
│  PipeTransport:                                          │
│  ├── Connect two Routers (same or different Workers)     │
│  └── Used for multi-room or cascading SFUs               │
│                                                          │
│  DirectTransport:                                        │
│  ├── Inject/extract media from Node.js directly          │
│  └── Used for audio mixing, AI processing                │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Scaling Strategy

```
┌──────────────────────────────────────────────────────────┐
│          MEDIASOUP SCALING                                │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Single Server Scaling:                                  │
│  8-core server → 8 Workers → ~800 participants           │
│  (Rule of thumb: ~100 consumers per Worker core)         │
│                                                          │
│  Multi-Server Scaling (Cascading):                       │
│                                                          │
│  ┌─────────────┐    PipeTransport    ┌─────────────┐    │
│  │  SFU Server  │←══════════════════→│  SFU Server  │    │
│  │  Mumbai      │                    │  Virginia    │    │
│  │              │                    │              │    │
│  │  Users:      │                    │  Users:      │    │
│  │  India       │                    │  US East     │    │
│  └─────────────┘                    └─────────────┘    │
│         │                                   │           │
│         │         PipeTransport             │           │
│         └────────────┐    ┌─────────────────┘           │
│                      ▼    ▼                             │
│               ┌─────────────┐                           │
│               │  SFU Server  │                           │
│               │  Frankfurt   │                           │
│               │  Users: EU   │                           │
│               └─────────────┘                           │
│                                                          │
│  Each user connects to nearest SFU                       │
│  SFUs exchange media via PipeTransport                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Platform | mediasoup Usage |
|---|---|
| **Discord** | Based on mediasoup for voice/video |
| **Edumeet** | Open-source video conferencing (mediasoup) |
| **Whereby** | Video meeting platform (mediasoup) |
| **Livestorm** | Webinar platform (mediasoup) |
| **Huddle01** | Web3 video meetings (mediasoup) |

---

## 5. Practical Example

### Production-Ready SFU Server
```javascript
const mediasoup = require('mediasoup');
const express = require('express');
const https = require('https');
const fs = require('fs');
const { Server } = require('socket.io');

// Configuration
const config = {
  listenIp: '0.0.0.0',
  publicIp: process.env.PUBLIC_IP || '127.0.0.1',
  listenPort: 3000,
  mediasoup: {
    numWorkers: require('os').cpus().length,
    worker: {
      rtcMinPort: 10000,
      rtcMaxPort: 10100,
      logLevel: 'warn',
    },
    router: {
      mediaCodecs: [
        { kind: 'audio', mimeType: 'audio/opus', clockRate: 48000, channels: 2 },
        {
          kind: 'video',
          mimeType: 'video/VP8',
          clockRate: 90000,
          parameters: { 'x-google-start-bitrate': 1000 },
        },
        {
          kind: 'video',
          mimeType: 'video/H264',
          clockRate: 90000,
          parameters: {
            'packetization-mode': 1,
            'profile-level-id': '42e01f',
            'level-asymmetry-allowed': 1,
          },
        },
      ],
    },
    webRtcTransport: {
      maxIncomingBitrate: 1500000,
      initialAvailableOutgoingBitrate: 1000000,
    },
  },
};

// State management
const workers = [];
let nextWorkerIdx = 0;
const rooms = new Map(); // roomId → { router, peers }

// Create mediasoup workers
async function createWorkers() {
  for (let i = 0; i < config.mediasoup.numWorkers; i++) {
    const worker = await mediasoup.createWorker(config.mediasoup.worker);
    
    worker.on('died', () => {
      console.error(`Worker ${worker.pid} died! Restarting...`);
      setTimeout(() => process.exit(1), 2000); // Let PM2 restart
    });
    
    workers.push(worker);
    console.log(`Worker ${worker.pid} created`);
  }
}

// Round-robin worker selection
function getNextWorker() {
  const worker = workers[nextWorkerIdx];
  nextWorkerIdx = (nextWorkerIdx + 1) % workers.length;
  return worker;
}

// Get or create room
async function getOrCreateRoom(roomId) {
  if (rooms.has(roomId)) return rooms.get(roomId);
  
  const worker = getNextWorker();
  const router = await worker.createRouter({
    mediaCodecs: config.mediasoup.router.mediaCodecs,
  });
  
  const room = { router, peers: new Map() };
  rooms.set(roomId, room);
  
  console.log(`Room ${roomId} created on Worker ${worker.pid}`);
  return room;
}

// Socket.IO signaling
const app = express();
const server = https.createServer({
  cert: fs.readFileSync('./certs/cert.pem'),
  key: fs.readFileSync('./certs/key.pem'),
}, app);

const io = new Server(server, { cors: { origin: '*' } });

io.on('connection', (socket) => {
  let currentRoom = null;
  let currentPeer = null;
  
  // Join room
  socket.on('join-room', async ({ roomId, displayName }, callback) => {
    try {
      const room = await getOrCreateRoom(roomId);
      
      currentRoom = room;
      currentPeer = {
        id: socket.id,
        displayName,
        transports: new Map(),
        producers: new Map(),
        consumers: new Map(),
      };
      
      room.peers.set(socket.id, currentPeer);
      socket.join(roomId);
      
      // Send existing producers to new peer
      const existingProducers = [];
      room.peers.forEach((peer, peerId) => {
        if (peerId !== socket.id) {
          peer.producers.forEach((producer, producerId) => {
            existingProducers.push({
              producerId,
              peerId,
              kind: producer.kind,
              displayName: peer.displayName,
            });
          });
        }
      });
      
      callback({
        routerRtpCapabilities: room.router.rtpCapabilities,
        existingProducers,
        peers: [...room.peers.entries()]
          .filter(([id]) => id !== socket.id)
          .map(([id, p]) => ({ id, displayName: p.displayName })),
      });
    } catch (err) {
      callback({ error: err.message });
    }
  });
  
  // Create transport
  socket.on('create-transport', async ({ direction }, callback) => {
    try {
      const transport = await currentRoom.router.createWebRtcTransport({
        listenIps: [{ ip: config.listenIp, announcedIp: config.publicIp }],
        enableUdp: true,
        enableTcp: true,
        preferUdp: true,
        initialAvailableOutgoingBitrate:
          config.mediasoup.webRtcTransport.initialAvailableOutgoingBitrate,
      });
      
      // Set max incoming bitrate
      if (direction === 'send') {
        await transport.setMaxIncomingBitrate(
          config.mediasoup.webRtcTransport.maxIncomingBitrate
        );
      }
      
      transport.on('dtlsstatechange', (state) => {
        if (state === 'closed') transport.close();
      });
      
      currentPeer.transports.set(transport.id, transport);
      
      callback({
        id: transport.id,
        iceParameters: transport.iceParameters,
        iceCandidates: transport.iceCandidates,
        dtlsParameters: transport.dtlsParameters,
      });
    } catch (err) {
      callback({ error: err.message });
    }
  });
  
  // Connect transport
  socket.on('connect-transport', async ({ transportId, dtlsParameters }, callback) => {
    const transport = currentPeer.transports.get(transportId);
    await transport.connect({ dtlsParameters });
    callback();
  });
  
  // Produce
  socket.on('produce', async ({ transportId, kind, rtpParameters, appData }, callback) => {
    const transport = currentPeer.transports.get(transportId);
    
    const producer = await transport.produce({
      kind,
      rtpParameters,
      appData: { ...appData, peerId: socket.id },
    });
    
    currentPeer.producers.set(producer.id, producer);
    
    producer.on('transportclose', () => {
      producer.close();
      currentPeer.producers.delete(producer.id);
    });
    
    // Notify others in the room
    socket.to([...currentRoom.peers.keys()].filter(id => id !== socket.id))
      .emit('new-producer', {
        producerId: producer.id,
        peerId: socket.id,
        kind: producer.kind,
        displayName: currentPeer.displayName,
      });
    
    callback({ producerId: producer.id });
  });
  
  // Consume
  socket.on('consume', async ({ producerId, rtpCapabilities, transportId }, callback) => {
    if (!currentRoom.router.canConsume({ producerId, rtpCapabilities })) {
      return callback({ error: 'Cannot consume' });
    }
    
    const transport = currentPeer.transports.get(transportId);
    
    const consumer = await transport.consume({
      producerId,
      rtpCapabilities,
      paused: true,
    });
    
    currentPeer.consumers.set(consumer.id, consumer);
    
    consumer.on('transportclose', () => consumer.close());
    consumer.on('producerclose', () => {
      consumer.close();
      currentPeer.consumers.delete(consumer.id);
      socket.emit('consumer-closed', { consumerId: consumer.id });
    });
    
    callback({
      consumerId: consumer.id,
      producerId,
      kind: consumer.kind,
      rtpParameters: consumer.rtpParameters,
    });
  });
  
  // Resume consumer
  socket.on('resume-consumer', async ({ consumerId }, callback) => {
    const consumer = currentPeer.consumers.get(consumerId);
    await consumer.resume();
    callback();
  });
  
  // Pause/resume producer (mute/unmute)
  socket.on('pause-producer', async ({ producerId }) => {
    const producer = currentPeer.producers.get(producerId);
    await producer.pause();
    socket.to([...currentRoom.peers.keys()]).emit('producer-paused', {
      producerId, peerId: socket.id,
    });
  });
  
  socket.on('resume-producer', async ({ producerId }) => {
    const producer = currentPeer.producers.get(producerId);
    await producer.resume();
    socket.to([...currentRoom.peers.keys()]).emit('producer-resumed', {
      producerId, peerId: socket.id,
    });
  });
  
  // Disconnect
  socket.on('disconnect', () => {
    if (!currentRoom || !currentPeer) return;
    
    // Close all transports (automatically closes producers/consumers)
    currentPeer.transports.forEach(t => t.close());
    currentRoom.peers.delete(socket.id);
    
    // Notify others
    socket.to([...currentRoom.peers.keys()]).emit('peer-left', {
      peerId: socket.id,
    });
    
    // Delete empty room
    if (currentRoom.peers.size === 0) {
      currentRoom.router.close();
      // Find and delete room from rooms Map
      for (const [roomId, room] of rooms) {
        if (room === currentRoom) {
          rooms.delete(roomId);
          console.log(`Room ${roomId} closed (empty)`);
          break;
        }
      }
    }
  });
});

// Health check
app.get('/health', (req, res) => {
  res.json({
    workers: workers.length,
    rooms: rooms.size,
    totalPeers: [...rooms.values()].reduce((sum, r) => sum + r.peers.size, 0),
  });
});

// Start
createWorkers().then(() => {
  server.listen(config.listenPort, () => {
    console.log(`SFU server running on port ${config.listenPort}`);
  });
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Creating one Worker for all rooms | Create Workers = CPU cores, distribute rooms across |
| Not closing transports on disconnect | Always clean up — memory leaks crash SFU servers |
| Starting consumers in resumed state | Start paused, let client resume when ready |
| Ignoring `producerclose` event | Handle it to clean up consumers when producer disconnects |
| Single SFU for global users | Use PipeTransport for cascading across regions |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│       SFU DESIGN WITH MEDIASOUP                       │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Hierarchy: Worker → Router → Transport →            │
│             Producer/Consumer                        │
│                                                      │
│  Workers: 1 per CPU core (~100 consumers each)       │
│  Router: 1 per room (handles media routing)          │
│  Transport: 1 send + 1 receive per peer              │
│  Producer: outgoing media (your camera/mic)          │
│  Consumer: incoming media (others' camera/mic)       │
│                                                      │
│  Scaling:                                            │
│  ├── Vertical: more CPU cores = more Workers         │
│  ├── Horizontal: PipeTransport between servers       │
│  └── Global: cascading SFUs per region               │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **What is the relationship between Worker, Router, Transport, Producer, and Consumer?**
2. **How many participants can a single 8-core SFU server handle?**
3. **How do you implement recording with mediasoup?**
4. **What happens when a Worker crashes? How do you handle it?**
5. **Design a video conferencing SFU that handles 10,000 concurrent rooms.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Worker: C++ subprocess that handles media processing on one CPU core. Router: Media routing table within a Worker — represents a "room" where media flows. One Router per meeting room. Transport: Network connection between a peer and the Router. Each peer needs at least 2 transports (1 send, 1 receive). Producer: A media source — when you turn on your camera, a video Producer is created. Your mic = audio Producer. Consumer: A media sink — for each remote Producer you want to see/hear, a Consumer is created. The Consumer is attached to your receive Transport. Flow: Your camera → Producer → Router → Consumer → Remote peer's speakers/screen.

**2.** Rule of thumb: ~100 consumers per Worker core. 8 cores = 800 consumers. In a 10-person meeting: each person has ~9 consumers (video) + ~9 consumers (audio) = 18 consumers per person. Total: 10 × 18 = 180 consumers. So 8-core server handles: ~800/18 ≈ 44 participants in one room, or ~4 rooms of 10 people. Factors: video resolution (lower = more capacity), audio-only (much lighter), simulcast layers, CPU architecture. For large scale: use multiple servers with PipeTransport.

**3.** Recording with mediasoup: Option 1 — PlainTransport + FFmpeg: Create a PlainTransport, pipe media to it, receive raw RTP on a local port, FFmpeg reads RTP and encodes to MP4/WebM. Option 2 — Use `@mediasoup/recorder` or similar. Option 3 — Create a "recording bot" that joins as a Consumer for all Producers, writes to file. Best practice: record individual tracks (per-user audio/video) for post-processing flexibility. Store raw tracks in S3, use Lambda/ECS to composite final video later. This allows: speaker-view recording, gallery-view, individual downloads.

**4.** Worker crash handling: mediasoup Worker emits 'died' event. Recovery: (1) Log the crash with context, (2) Notify all peers in rooms on that Worker that connection is lost, (3) Create a new Worker, (4) Peers reconnect — create new Router, Transports, Producers, Consumers. Automatic recovery: use PM2/container orchestrator to restart the Node.js process. Prevention: monitor Worker CPU/memory, distribute load evenly, set resource limits. mediasoup Workers are C++ — crashes are rare but happen with malformed packets or resource exhaustion.

**5.** 10,000 concurrent rooms: Assume 5 people per room average = 50,000 participants. Each participant ≈ 8 consumers. Total consumers: 400,000. Per server (16 cores): ~1,600 consumers = ~20 rooms of 5. Servers needed: 10,000/20 = 500 SFU servers. Architecture: Load balancer routes room creation to SFU servers (consistent hashing by roomId). Room registry (Redis): maps roomId → SFU server IP. Signaling servers (stateless, 10-20): handle WebSocket connections, look up room location from Redis. Auto-scaling: monitor consumer count per server, add servers when threshold reached. Multi-region: deploy SFU clusters in 3-5 regions. Cross-region rooms: PipeTransport between regional SFUs. Infrastructure: Kubernetes for orchestration, Prometheus for monitoring, each SFU pod = 16 cores, 32GB RAM.

</details>

---

*Next: [05-live-streaming.md](./05-live-streaming.md)*
