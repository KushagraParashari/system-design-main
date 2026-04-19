# 📹 WebRTC Fundamentals

---

## 1. Simple Explanation (Beginner Level)

**WebRTC (Web Real-Time Communication)** lets browsers and apps communicate directly — video, audio, and data — **without going through a server**. It's the technology behind Google Meet, Discord calls, and Zoom's web client.

```
Traditional video call:
  User A ──→ Server ──→ User B
  (Server relays every frame — expensive, adds latency)

WebRTC (peer-to-peer):
  User A ←──────────→ User B
  (Direct connection — low latency, free bandwidth)
```

---

## 2. Real-World Analogy

| WebRTC Concept | Analogy |
|---|---|
| **Signaling** | Exchange phone numbers before calling (via mutual friend) |
| **ICE Candidates** | Trying different routes to reach someone (direct road, highway, toll road) |
| **STUN Server** | Asking a friend "what's my public address?" (NAT discovery) |
| **TURN Server** | When direct route is blocked, relay through a middleman |
| **Peer Connection** | The actual phone call once connected |
| **SDP** | Agreeing on language before conversation starts (codec negotiation) |

---

## 3. Technical Working (Step-by-Step)

### WebRTC Connection Flow

```
┌──────────────────────────────────────────────────────────────┐
│              WEBRTC CONNECTION FLOW                           │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  User A (Caller)          Signaling Server          User B   │
│      │                         │                      │      │
│  1.  │── Create Offer ────────→│                      │      │
│      │   (SDP: codecs,         │──── Forward ────────→│      │
│      │    media types)         │                      │      │
│      │                         │                      │      │
│  2.  │                         │←── Create Answer ────│      │
│      │←─── Forward ────────────│    (SDP: accepted    │      │
│      │                         │     codecs)          │      │
│      │                         │                      │      │
│  3.  │── ICE Candidates ──────→│──────────────────────→│     │
│      │←───────────────────────←│←── ICE Candidates ───│      │
│      │   (Network paths)       │    (Network paths)   │      │
│      │                         │                      │      │
│  4.  │←═══════ DIRECT P2P CONNECTION ═══════════════→│      │
│      │         (UDP: Video/Audio/Data)                │      │
│      │                                                │      │
│  Signaling server is ONLY used for setup (steps 1-3)         │
│  Media flows directly between peers (step 4)                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### NAT Traversal (STUN/TURN)

```
┌──────────────────────────────────────────────────────────┐
│           NAT TRAVERSAL                                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Problem: Both users are behind NAT/firewalls            │
│           They don't know their public IP                │
│                                                          │
│  Step 1: STUN (Session Traversal Utilities for NAT)      │
│  ┌──────────┐                    ┌──────────┐            │
│  │ User A   │──→ STUN Server ←──│ User B   │            │
│  │ Private: │    "Your public    │ Private: │            │
│  │ 192.168.1│    IP is 203.0.x"  │ 10.0.0.1 │            │
│  └──────────┘                    └──────────┘            │
│                                                          │
│  Step 2: Try direct connection using public IPs          │
│  ✅ Success (~80% of cases) → P2P works!                │
│                                                          │
│  Step 3: If blocked → TURN (Traversal Using Relays)      │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐             │
│  │ User A   │──→│  TURN    │←──│ User B   │             │
│  │          │   │  Server  │   │          │             │
│  └──────────┘   │ (Relay)  │   └──────────┘             │
│                 └──────────┘                             │
│  ❌ Not P2P anymore but works through strict firewalls   │
│  ⚠️ TURN is expensive (relays all media traffic)        │
│                                                          │
│  ICE (Interactive Connectivity Establishment):           │
│  Tries all candidates in order:                          │
│  1. Host (direct LAN) — fastest                          │
│  2. Server Reflexive (STUN) — direct through NAT         │
│  3. Relay (TURN) — fallback, always works                │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### SDP (Session Description Protocol)

```
SDP Offer from User A:
┌────────────────────────────────────────────┐
│ v=0                                        │
│ o=- 123456 2 IN IP4 0.0.0.0               │
│ s=-                                        │
│ t=0 0                                      │
│ m=audio 9 UDP/TLS/RTP/SAVPF 111 103       │
│ a=rtpmap:111 opus/48000/2     ← Audio codec│
│ m=video 9 UDP/TLS/RTP/SAVPF 96 97         │
│ a=rtpmap:96 VP8/90000         ← Video codec│
│ a=rtpmap:97 H264/90000                     │
│ a=candidate:... ← ICE candidates           │
└────────────────────────────────────────────┘

Translation: "I support Opus audio, VP8 and H264 video.
              Here are my network addresses. Let's connect."
```

---

## 4. Where Used in Real Systems?

| App | WebRTC Usage |
|---|---|
| **Google Meet** | Full WebRTC with SFU (Odin architecture) |
| **Discord** | Voice channels (WebRTC), video (WebRTC via SFU) |
| **Facebook Messenger** | Video calling (WebRTC) |
| **Zoom** | Web client uses WebRTC; native apps use custom UDP |
| **Figma** | WebRTC data channels for cursor positions |
| **Omegle/Chatroulette** | 1:1 WebRTC video |
| **Loom** | Screen recording + webcam via WebRTC |

---

## 5. Practical Example

### Signaling Server (Node.js + Socket.IO)
```javascript
const io = require('socket.io')(3000, {
  cors: { origin: '*' },
});

// Rooms for grouping peers
io.on('connection', (socket) => {
  console.log('Client connected:', socket.id);
  
  socket.on('join-room', (roomId) => {
    socket.join(roomId);
    socket.room = roomId;
    
    // Notify others in room
    socket.to(roomId).emit('user-joined', { userId: socket.id });
    
    // Send existing users to the new joiner
    const clients = io.sockets.adapter.rooms.get(roomId);
    if (clients) {
      socket.emit('existing-users', [...clients].filter(id => id !== socket.id));
    }
  });
  
  // Relay SDP offer/answer
  socket.on('offer', ({ to, sdp }) => {
    io.to(to).emit('offer', { from: socket.id, sdp });
  });
  
  socket.on('answer', ({ to, sdp }) => {
    io.to(to).emit('answer', { from: socket.id, sdp });
  });
  
  // Relay ICE candidates
  socket.on('ice-candidate', ({ to, candidate }) => {
    io.to(to).emit('ice-candidate', { from: socket.id, candidate });
  });
  
  socket.on('disconnect', () => {
    if (socket.room) {
      socket.to(socket.room).emit('user-left', { userId: socket.id });
    }
  });
});
```

### WebRTC Client (Browser)
```javascript
const socket = io('https://signaling.example.com');
const peers = new Map(); // peerId → RTCPeerConnection

const ICE_SERVERS = {
  iceServers: [
    { urls: 'stun:stun.l.google.com:19302' },              // Free STUN
    { urls: 'turn:turn.example.com', username: 'user', credential: 'pass' }, // TURN fallback
  ],
};

// Get local media
async function getLocalStream() {
  return await navigator.mediaDevices.getUserMedia({
    video: { width: 1280, height: 720, frameRate: 30 },
    audio: { echoCancellation: true, noiseSuppression: true },
  });
}

// Create peer connection
function createPeerConnection(peerId, localStream) {
  const pc = new RTCPeerConnection(ICE_SERVERS);
  
  // Add local tracks
  localStream.getTracks().forEach(track => {
    pc.addTrack(track, localStream);
  });
  
  // Handle incoming tracks (remote video/audio)
  pc.ontrack = (event) => {
    const remoteVideo = document.getElementById(`video-${peerId}`);
    if (remoteVideo) {
      remoteVideo.srcObject = event.streams[0];
    }
  };
  
  // Send ICE candidates to peer via signaling
  pc.onicecandidate = (event) => {
    if (event.candidate) {
      socket.emit('ice-candidate', {
        to: peerId,
        candidate: event.candidate,
      });
    }
  };
  
  // Connection state monitoring
  pc.onconnectionstatechange = () => {
    console.log(`Connection to ${peerId}: ${pc.connectionState}`);
    if (pc.connectionState === 'failed') {
      // Retry connection
      pc.restartIce();
    }
  };
  
  peers.set(peerId, pc);
  return pc;
}

// Caller: create and send offer
async function callPeer(peerId, localStream) {
  const pc = createPeerConnection(peerId, localStream);
  
  const offer = await pc.createOffer();
  await pc.setLocalDescription(offer);
  
  socket.emit('offer', { to: peerId, sdp: offer });
}

// Callee: receive offer, send answer
socket.on('offer', async ({ from, sdp }) => {
  const localStream = await getLocalStream();
  const pc = createPeerConnection(from, localStream);
  
  await pc.setRemoteDescription(new RTCSessionDescription(sdp));
  
  const answer = await pc.createAnswer();
  await pc.setLocalDescription(answer);
  
  socket.emit('answer', { to: from, sdp: answer });
});

// Receive answer
socket.on('answer', async ({ from, sdp }) => {
  const pc = peers.get(from);
  await pc.setRemoteDescription(new RTCSessionDescription(sdp));
});

// Receive ICE candidates
socket.on('ice-candidate', async ({ from, candidate }) => {
  const pc = peers.get(from);
  if (pc) {
    await pc.addIceCandidate(new RTCIceCandidate(candidate));
  }
});

// Start call
async function startCall(roomId) {
  const localStream = await getLocalStream();
  document.getElementById('local-video').srcObject = localStream;
  
  socket.emit('join-room', roomId);
  
  socket.on('existing-users', (userIds) => {
    userIds.forEach(id => callPeer(id, localStream));
  });
  
  socket.on('user-joined', ({ userId }) => {
    callPeer(userId, localStream);
  });
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No TURN server (only STUN) | Always have TURN — ~15% users can't connect P2P |
| Using WebRTC for 20+ person calls | Use SFU (Selective Forwarding Unit) for group calls |
| Not handling ICE restart | Implement reconnection on ICE failure |
| Sending high-res video always | Use adaptive bitrate — lower quality on slow connections |
| Not testing behind corporate firewalls | Corporate networks often block UDP — need TURN fallback |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│          WEBRTC FUNDAMENTALS                         │
├──────────────────────────────────────────────────────┤
│                                                      │
│  What: Browser-to-browser real-time communication    │
│                                                      │
│  Flow: Signaling (TCP) → ICE → P2P (UDP)             │
│                                                      │
│  Components:                                         │
│  ├── Signaling: Exchange SDP (offer/answer)          │
│  ├── STUN: Discover public IP (~85% success)         │
│  ├── TURN: Relay fallback (~15% need this)           │
│  ├── ICE: Try all connection paths                   │
│  └── SRTP: Encrypted media over UDP                  │
│                                                      │
│  P2P works for: 1:1 calls, small groups (3-4)        │
│  For larger groups: Need SFU server                  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why does WebRTC need a signaling server if it's peer-to-peer?**
2. **STUN vs TURN — what's the difference and cost implications?**
3. **How does WebRTC handle encryption? Can the signaling server spy on the call?**
4. **Why can't you use WebRTC P2P for a 50-person video call?**
5. **Design the WebRTC architecture for a telemedicine app.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** WebRTC is P2P for media (audio/video), but peers first need to find each other and agree on connection parameters. The signaling server handles: (1) Discovery — User A needs to tell User B "I want to call you", (2) SDP exchange — agreeing on codecs and media types, (3) ICE candidate exchange — sharing network addresses to try connecting through. Without signaling, peers have no way to discover each other. The signaling server can be simple (WebSocket, HTTP polling, even carrier pigeons — WebRTC doesn't care about the signaling mechanism). Once P2P connection is established, signaling server is no longer needed for media.

**2.** STUN (Session Traversal Utilities for NAT): Lightweight server that tells you your public IP and port. Cost: almost zero — tiny request/response, minimal bandwidth. Google provides free STUN servers (stun:stun.l.google.com:19302). Works ~85% of the time. TURN (Traversal Using Relays): Relays ALL media traffic when P2P fails (symmetric NAT, strict firewalls). Cost: HIGH — all video/audio flows through your server. A 720p video call = ~2Mbps × 2 directions = ~4Mbps per call. 1000 concurrent calls = 4Gbps bandwidth. TURN servers need: high bandwidth, low latency, geographic distribution. Services like Twilio/Xirsys provide managed TURN. Budget: plan for ~15% of users needing TURN.

**3.** WebRTC encryption: DTLS (Datagram TLS) for key exchange, SRTP (Secure Real-time Transport Protocol) for media encryption. All media is encrypted end-to-end — the signaling server CANNOT spy on audio/video. The signaling server only sees SDP (codec info) and ICE candidates (network addresses), not media content. However: SFU servers (for group calls) DO decrypt and re-encrypt media because they need to process it. This is why E2E encryption in group calls (like Google Meet) requires additional protocols on top of WebRTC.

**4.** P2P mesh with 50 users: each user sends their video to 49 others and receives from 49 others. Upload: 49 × 1Mbps = 49Mbps (impossible for most connections). CPU: encoding 49 streams simultaneously. This is O(n²) — doesn't scale. Solution: SFU (Selective Forwarding Unit) — each user sends ONE stream to the server, server forwards to everyone. Upload per user: 1 stream (1Mbps). Download per user: 49 × 1Mbps (server has bandwidth). The server doesn't transcode — just forwards packets. This is how Google Meet, Zoom, and Discord handle group calls.

**5.** Telemedicine WebRTC architecture: Signaling: WebSocket server (Node.js) for call setup, authenticated via JWT. STUN/TURN: Deployed in major regions (TURN is critical — hospital networks have strict firewalls). Media: WebRTC for doctor-patient 1:1 video (P2P or via TURN). Recording: Media server (like Janus/mediasoup) for recording consent-based sessions — stored encrypted in S3 with retention policies (HIPAA compliance). Screen sharing: WebRTC data channel for sharing X-rays, reports. Chat: WebSocket alongside video for text messages during consultation. Additional: waiting room (signaling server manages queue), bandwidth detection (lower quality for rural connections), fallback to audio-only, session recording with consent, HIPAA-compliant infrastructure (encrypted at rest and in transit).

</details>

---

*Next: [03-webrtc-architectures.md](./03-webrtc-architectures.md)*
