# 🔄 TCP vs UDP for Realtime

---

## 1. Simple Explanation (Beginner Level)

**TCP** is like registered mail — guaranteed delivery, in order, with confirmation. **UDP** is like shouting in a crowd — fast, no confirmation, some words might get lost. For realtime systems, the choice between them determines latency, reliability, and user experience.

```
TCP (Transmission Control Protocol):
├── Connection established first (3-way handshake)
├── Every packet acknowledged
├── Lost packets retransmitted
├── Guaranteed order
└── Higher latency (50-200ms overhead)

UDP (User Datagram Protocol):
├── No connection setup
├── Fire and forget
├── Lost packets = lost forever
├── No ordering guarantee
└── Ultra-low latency (~1ms overhead)
```

---

## 2. Real-World Analogy

| Protocol | Analogy |
|---|---|
| **TCP** | Phone call — you confirm "hello?" before talking, both sides listen |
| **UDP** | Live TV broadcast — channel sends signal, doesn't check if you're watching |
| **WebSocket (over TCP)** | Walkie-talkie — persistent connection, both can talk anytime |
| **WebRTC (uses UDP)** | Face-to-face conversation — instant, no delay, occasional missed words are OK |

---

## 3. Technical Working (Step-by-Step)

### TCP vs UDP for Different Realtime Use Cases

| Use Case | Protocol | Why |
|---|---|---|
| **Chat messaging** | TCP (WebSocket) | Every message must arrive, order matters |
| **Video calling** | UDP (WebRTC) | Low latency crucial, losing a frame is OK |
| **Live streaming** | UDP (RTP/RTMP) | Smooth playback > perfect frames |
| **Online gaming** | UDP (custom) | Position updates need to be instant |
| **Stock tickers** | TCP (WebSocket) | Every price update must be accurate |
| **Voice call** | UDP (WebRTC/RTP) | 150ms delay = conversation feels broken |
| **IoT sensors** | UDP (MQTT/CoAP) | Lightweight, battery-saving |
| **Notifications** | TCP (SSE/WebSocket) | Must be delivered reliably |

### How TCP Hurts Realtime

```
TCP Problem: Head-of-Line Blocking

Packets sent: [1] [2] [3] [4] [5]

Scenario: Packet 3 is lost

TCP behavior:
  Received: [1] [2] _ [4] [5]
  
  TCP: "Stop! Can't deliver 4,5 until 3 arrives"
  
  Retransmit [3] → wait → receive → now deliver [3][4][5]
  
  Total delay: ~200-500ms for packets 4 and 5
  
  In a video call: 500ms freeze is VERY noticeable

UDP behavior:
  Received: [1] [2] [4] [5]
  
  UDP: "3 is lost? Move on. Show 4 and 5."
  
  In a video call: one frame dropped, barely noticeable
```

### Protocol Stack for Realtime

```
┌──────────────────────────────────────────────────────────┐
│         REALTIME PROTOCOL STACK                           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Application Layer:                                      │
│  ├── WebSocket (chat, notifications, live data)          │
│  ├── WebRTC (video/audio calling, screen share)          │
│  ├── RTMP (live streaming to server)                     │
│  ├── HLS/DASH (live streaming to viewers)                │
│  └── gRPC streaming (service-to-service)                 │
│                                                          │
│  Transport Layer:                                        │
│  ├── TCP → WebSocket, RTMP, HLS, gRPC                   │
│  ├── UDP → WebRTC (SRTP), RTP, QUIC                     │
│  └── QUIC → HTTP/3 (UDP with reliability built-in)       │
│                                                          │
│  Key insight:                                            │
│  WebRTC uses UDP for media but TCP for signaling         │
│  Many protocols use BOTH based on data type              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### QUIC — Best of Both Worlds

```
QUIC (used by HTTP/3):
├── Built on UDP
├── Has reliability (like TCP) but per-stream
├── No head-of-line blocking between streams
├── 0-RTT connection setup (vs TCP's 3-RTT + TLS)
└── Used by Google, Facebook, Cloudflare

TCP + TLS handshake:           QUIC handshake:
Client → SYN                   Client → Hello + Data
Server → SYN-ACK               Server → Hello + Data
Client → ACK                   (1 round trip = connected + encrypted)
Client → TLS Hello
Server → TLS Hello
Client → TLS Finished
(3 round trips before data)
```

---

## 4. Where Used in Real Systems?

| System | TCP/UDP/Both | Details |
|---|---|---|
| **Google Meet** | Both | Signaling: TCP, Media: UDP (WebRTC) |
| **Discord** | Both | Chat: WebSocket (TCP), Voice: UDP |
| **Fortnite** | UDP | Game state sync (custom UDP protocol) |
| **YouTube Live** | TCP | HLS/DASH over HTTP/TCP (buffered streaming) |
| **Zoom** | Both | Prefers UDP, falls back to TCP if UDP blocked |
| **WhatsApp** | TCP | Messages: TCP (reliability). Calls: UDP (WebRTC) |

---

## 5. Practical Example

### WebSocket Server (TCP — Chat)
```javascript
const WebSocket = require('ws');
const http = require('http');

const server = http.createServer();
const wss = new WebSocket.Server({ server });

// Chat rooms
const rooms = new Map(); // roomId → Set<WebSocket>

wss.on('connection', (ws, req) => {
  ws.isAlive = true;
  
  ws.on('message', (raw) => {
    const msg = JSON.parse(raw);
    
    switch (msg.type) {
      case 'join':
        if (!rooms.has(msg.room)) rooms.set(msg.room, new Set());
        rooms.get(msg.room).add(ws);
        ws.room = msg.room;
        ws.userId = msg.userId;
        broadcast(msg.room, {
          type: 'system',
          text: `${msg.userId} joined`,
        }, ws);
        break;
        
      case 'message':
        // TCP guarantees every message is delivered in order
        broadcast(ws.room, {
          type: 'message',
          userId: ws.userId,
          text: msg.text,
          timestamp: Date.now(),
        });
        break;
    }
  });
  
  ws.on('close', () => {
    if (ws.room && rooms.has(ws.room)) {
      rooms.get(ws.room).delete(ws);
    }
  });
  
  // Heartbeat
  ws.on('pong', () => { ws.isAlive = true; });
});

function broadcast(room, message, exclude = null) {
  const clients = rooms.get(room) || new Set();
  const data = JSON.stringify(message);
  for (const client of clients) {
    if (client !== exclude && client.readyState === WebSocket.OPEN) {
      client.send(data);
    }
  }
}

// Heartbeat check every 30 seconds
setInterval(() => {
  wss.clients.forEach((ws) => {
    if (!ws.isAlive) return ws.terminate();
    ws.isAlive = false;
    ws.ping();
  });
}, 30000);

server.listen(3000);
```

### UDP Server (Game State / Sensor Data)
```javascript
const dgram = require('dgram');
const server = dgram.createSocket('udp4');

// Track player positions (game server)
const players = new Map();

server.on('message', (msg, rinfo) => {
  const data = JSON.parse(msg.toString());
  const playerId = `${rinfo.address}:${rinfo.port}`;
  
  if (data.type === 'position') {
    // Update player position
    players.set(playerId, {
      x: data.x,
      y: data.y,
      z: data.z,
      timestamp: Date.now(),
    });
    
    // Broadcast to all other players (UDP — fast, fire-and-forget)
    const state = JSON.stringify({
      type: 'world_state',
      players: Object.fromEntries(players),
    });
    
    for (const [id, _] of players) {
      if (id !== playerId) {
        const [address, port] = id.split(':');
        server.send(state, parseInt(port), address);
        // No confirmation! If packet is lost, next update will
        // correct the position. This is why games "rubber-band"
      }
    }
  }
});

server.on('error', (err) => console.error('UDP error:', err));
server.bind(41234);
console.log('UDP game server on port 41234');

// Client-side: send position 60 times per second
/*
const client = dgram.createSocket('udp4');
setInterval(() => {
  const position = JSON.stringify({
    type: 'position',
    x: player.x,
    y: player.y,
    z: player.z,
  });
  client.send(position, 41234, 'game-server.example.com');
}, 16); // ~60fps
*/
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using TCP for real-time voice/video | Use UDP (WebRTC) — retransmission causes unacceptable delay |
| Using UDP for chat messages | Use TCP (WebSocket) — every message must be delivered |
| Implementing reliability on top of UDP for everything | Only add selective reliability (e.g., reliable game events + unreliable position) |
| Ignoring firewalls blocking UDP | Always implement TCP fallback (TURN server for WebRTC) |
| Not using QUIC/HTTP3 where available | QUIC gives UDP speed with TCP reliability per-stream |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│          TCP vs UDP FOR REALTIME                      │
├──────────────────────────────────────────────────────┤
│                                                      │
│  TCP: Reliable, ordered, connection-based            │
│  → Chat, notifications, financial data               │
│  → WebSocket, gRPC, SSE                              │
│                                                      │
│  UDP: Fast, unreliable, connectionless               │
│  → Video/audio calls, gaming, live streaming         │
│  → WebRTC, RTP, custom game protocols                │
│                                                      │
│  QUIC: UDP + reliability + encryption                │
│  → HTTP/3, future of the web                         │
│                                                      │
│  Rule of thumb:                                      │
│  "Must arrive?" → TCP                                │
│  "Must be fast?" → UDP                               │
│  "Must be both?" → QUIC or selective reliability     │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why does Discord use TCP for chat but UDP for voice?**
2. **What is head-of-line blocking and how does QUIC solve it?**
3. **A multiplayer game sends 60 position updates/second. TCP or UDP? What about critical events like "player died"?**
4. **How does WebRTC handle packet loss for video without TCP retransmission?**
5. **Design the protocol choices for a live auction platform.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Chat: TCP (WebSocket) because every message must arrive and in correct order. Missing a message like "sold!" in a trade is unacceptable. TCP's overhead (a few ms) doesn't matter for text. Voice: UDP because human hearing tolerates small gaps — a lost audio packet (20ms of audio) is imperceptible, but a 200ms delay from TCP retransmission makes conversation awkward. Discord uses Opus codec which has built-in packet loss concealment (PLC) — it interpolates missing audio. If UDP is blocked (corporate firewalls), Discord falls back to TCP with degraded quality.

**2.** Head-of-line blocking: In TCP, if packet 3 of 10 is lost, packets 4-10 are held in buffer until 3 is retransmitted and received. Even though 4-10 are fine, they can't be delivered. HTTP/2 multiplexes multiple streams over one TCP connection — if one stream's packet is lost, ALL streams are blocked. QUIC solves this by running over UDP with per-stream reliability. Stream A's lost packet only blocks Stream A. Streams B, C, D continue normally. This is why HTTP/3 (QUIC) is faster than HTTP/2 (TCP) on lossy networks.

**3.** Position updates: UDP. At 60 updates/sec, each update supersedes the previous one. If update #45 is lost, update #46 corrects the position anyway. TCP retransmission would cause jitter and "rubber-banding." Critical events (player died, item picked up, score changed): need reliability. Solutions: (1) Implement a small reliable layer on top of UDP — assign sequence numbers, require ACK for critical events, retransmit if no ACK within 50ms. (2) Use two channels: UDP for frequent state + TCP for critical events. (3) Repeat critical events 3x in consecutive UDP packets (redundancy instead of retransmission).

**4.** WebRTC handles video packet loss with: (1) Forward Error Correction (FEC): adds redundant data so receiver can reconstruct lost packets without retransmission, (2) NACK: receiver can request specific packets to be retransmitted if there's time (only within jitter buffer window), (3) Adaptive bitrate: on high packet loss, reduces video quality/resolution to reduce packets, (4) Keyframe requests (PLI/FIR): if too many packets lost, request a full new keyframe, (5) Jitter buffer: holds packets for 20-100ms to reorder and fill gaps. The result: minor artifacts on loss, but no freezing or delay.

**5.** Live auction protocol choices: Bid submission: TCP (WebSocket) — every bid MUST arrive, order is critical (first bid wins), need confirmation. Live video feed (auctioneer): UDP (WebRTC or HLS low-latency) — smooth video > perfect frames. Countdown timer: TCP (WebSocket) — must be synchronized across all clients. Notification "You've been outbid": TCP (WebSocket) with delivery confirmation — losing this notification = terrible UX. Activity feed (who bid): TCP (WebSocket) — should be reliable but can tolerate slight delay. Architecture: WebSocket server for all bid/notification traffic. WebRTC or low-latency HLS for auctioneer video. Server-side timestamp for bid ordering (not client timestamp). Idempotent bid IDs to prevent double-bids on reconnection.

</details>

---

*Next: [02-webrtc-fundamentals.md](./02-webrtc-fundamentals.md)*
