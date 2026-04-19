# ⚡ Realtime Databases

---

## 1. Simple Explanation (Beginner Level)

A **realtime database** automatically pushes data changes to all connected clients the instant they happen — no polling, no refreshing. When User A updates something, User B sees it immediately.

```
Traditional DB:                     Realtime DB:
                                    
Client ──→ Request ──→ Server       Client ←──── Live Connection ────→ Server
Client ←── Response ←── Server            (WebSocket / SSE / Streaming)
                                    
Client has to ask                   Server pushes changes
every time it wants data            automatically to all clients
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| Traditional database | Checking mailbox every hour — you visit to check |
| Realtime database | WhatsApp notifications — messages arrive instantly |
| Subscription | Following someone on Instagram — their posts appear in your feed automatically |
| Offline sync | Writing notes on airplane — they sync when you land |

---

## 3. Technical Working (Step-by-Step)

### How Realtime Databases Work

```
┌──────────────────────────────────────────────────────────────┐
│                REALTIME DATABASE ARCHITECTURE                 │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Client A           Server              Client B             │
│    │                  │                    │                  │
│    │── Subscribe ───→ │                    │                  │
│    │   /chat/room1    │ ←── Subscribe ─────│                  │
│    │                  │     /chat/room1     │                  │
│    │                  │                    │                  │
│    │── Write ───────→ │                    │                  │
│    │   "Hello!"       │── Push ──────────→ │                  │
│    │                  │   "Hello!"         │                  │
│    │                  │                    │                  │
│    │                  │ ←── Write ─────────│                  │
│    │ ←── Push ────────│     "Hi back!"     │                  │
│    │     "Hi back!"   │                    │                  │
│                                                              │
│  Key: Clients don't poll. Server pushes on change.           │
└──────────────────────────────────────────────────────────────┘
```

### Types of Realtime Databases

```
┌────────────────────────────────────────────────────────┐
│              REALTIME DATABASE TYPES                    │
├────────────────────────────────────────────────────────┤
│                                                        │
│  1. Firebase Realtime Database                         │
│     └── JSON tree, WebSocket, optimistic writes        │
│                                                        │
│  2. Firestore (Cloud Firestore)                        │
│     └── Document/collection, richer queries, offline   │
│                                                        │
│  3. Supabase Realtime                                  │
│     └── PostgreSQL + WebSocket (pg_notify/replication) │
│                                                        │
│  4. RethinkDB                                          │
│     └── Push architecture, changefeeds, self-hosted    │
│                                                        │
│  5. CouchDB / PouchDB                                 │
│     └── Offline-first, sync protocol, CRDTs            │
│                                                        │
│  6. Custom (PostgreSQL + LISTEN/NOTIFY + WebSocket)    │
│     └── Build your own with existing DB                │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### Comparison Table

| Feature | Firebase RTDB | Firestore | Supabase | RethinkDB |
|---|---|---|---|---|
| **Data model** | JSON tree | Document/collection | Relational (SQL) | Document (ReQL) |
| **Queries** | Limited (no JOINs, no inequality on multiple fields) | Better (composite indexes) | Full SQL | ReQL (powerful) |
| **Offline support** | ✅ | ✅ (better) | ❌ (limited) | ❌ |
| **Pricing** | Pay per connection + bandwidth | Pay per read/write ops | Free tier + usage | Self-hosted (free) |
| **Scaling** | Auto (Google) | Auto (Google) | Manual / managed | Manual |
| **Open source** | ❌ | ❌ | ✅ | ✅ |
| **Self-hostable** | ❌ | ❌ | ✅ | ✅ |

### Conflict Resolution & CRDTs

```
Problem: Two users edit the same data offline

User A (offline):  name = "Alice"
User B (offline):  name = "Bob"

Both come online — CONFLICT!

Solutions:
┌───────────────────────────────────────────────────────┐
│                                                       │
│  1. Last Write Wins (LWW)                             │
│     Latest timestamp wins. Simple but loses data.     │
│                                                       │
│  2. Operational Transform (OT)                        │
│     Transform operations to merge. Google Docs uses   │
│     this. Complex but accurate.                       │
│                                                       │
│  3. CRDTs (Conflict-free Replicated Data Types)       │
│     Data structures that merge automatically.         │
│     No conflicts by design. Used by Figma.            │
│                                                       │
│  CRDT Example — G-Counter (grow-only counter):        │
│                                                       │
│  Node A: {A: 3, B: 0}  ──┐                           │
│  Node B: {A: 0, B: 5}  ──┤──→ Merge: {A:3, B:5} = 8 │
│                           │    (take max of each key) │
│  No conflict! Math guarantees convergence.            │
└───────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| App / Feature | Realtime Tech | Why |
|---|---|---|
| **Google Docs** | Operational Transform | Collaborative editing in real-time |
| **Figma** | CRDTs + WebSocket | Multiplayer design — conflict-free merging |
| **Notion** | Custom (PostgreSQL + WebSocket) | Page collaboration, presence indicators |
| **Firebase Chat Apps** | Firebase RTDB / Firestore | Instant messaging with offline support |
| **Trello** | WebSocket + server push | Card movements visible to all board members |
| **Stock Tickers** | WebSocket + in-memory cache | Sub-second price updates |

---

## 5. Practical Example

### Building Realtime with Supabase (PostgreSQL)
```javascript
// Supabase: PostgreSQL + Realtime subscriptions
const { createClient } = require('@supabase/supabase-js');

const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_KEY
);

// Subscribe to new messages in a chat room
const channel = supabase
  .channel('room-1')
  .on(
    'postgres_changes',
    {
      event: 'INSERT',
      schema: 'public',
      table: 'messages',
      filter: 'room_id=eq.1',
    },
    (payload) => {
      console.log('New message:', payload.new);
      // { id: 42, room_id: 1, user_id: 5, text: "Hello!", created_at: "..." }
    }
  )
  .subscribe();

// Send a message (triggers realtime for all subscribers)
async function sendMessage(roomId, userId, text) {
  const { data, error } = await supabase
    .from('messages')
    .insert({ room_id: roomId, user_id: userId, text });
  
  if (error) throw error;
  return data;
}
```

### Building Custom Realtime with PostgreSQL + WebSocket
```javascript
const { Pool } = require('pg');
const WebSocket = require('ws');
const http = require('http');

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
const server = http.createServer();
const wss = new WebSocket.Server({ server });

// Track subscriptions: { channel: Set<WebSocket> }
const subscriptions = new Map();

// PostgreSQL LISTEN for changes
async function setupPgListener() {
  const client = await pool.connect();
  
  await client.query('LISTEN data_changes');
  
  client.on('notification', (msg) => {
    const payload = JSON.parse(msg.payload);
    const channel = payload.channel;
    
    // Push to all WebSocket clients subscribed to this channel
    const subs = subscriptions.get(channel) || new Set();
    for (const ws of subs) {
      if (ws.readyState === WebSocket.OPEN) {
        ws.send(JSON.stringify(payload));
      }
    }
  });
}

// WebSocket connection handling
wss.on('connection', (ws) => {
  ws.subscribedChannels = new Set();
  
  ws.on('message', async (raw) => {
    const msg = JSON.parse(raw);
    
    if (msg.type === 'subscribe') {
      // Subscribe to a channel
      if (!subscriptions.has(msg.channel)) {
        subscriptions.set(msg.channel, new Set());
      }
      subscriptions.get(msg.channel).add(ws);
      ws.subscribedChannels.add(msg.channel);
      
      ws.send(JSON.stringify({ type: 'subscribed', channel: msg.channel }));
    }
    
    if (msg.type === 'write') {
      // Write to DB — trigger will NOTIFY
      await pool.query(
        'INSERT INTO documents (channel, data) VALUES ($1, $2)',
        [msg.channel, JSON.stringify(msg.data)]
      );
    }
  });
  
  ws.on('close', () => {
    // Clean up subscriptions
    for (const channel of ws.subscribedChannels) {
      const subs = subscriptions.get(channel);
      if (subs) {
        subs.delete(ws);
        if (subs.size === 0) subscriptions.delete(channel);
      }
    }
  });
});

setupPgListener();
server.listen(3000);
```

### PostgreSQL Trigger for NOTIFY
```sql
-- Trigger function to notify on changes
CREATE OR REPLACE FUNCTION notify_data_change()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM pg_notify(
    'data_changes',
    json_build_object(
      'channel', NEW.channel,
      'operation', TG_OP,
      'data', NEW.data,
      'timestamp', NOW()
    )::text
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Attach trigger to table
CREATE TRIGGER documents_change_trigger
  AFTER INSERT OR UPDATE ON documents
  FOR EACH ROW
  EXECUTE FUNCTION notify_data_change();
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using realtime DB for everything | Use realtime only for features that need it (chat, collab) |
| Not handling offline/reconnection | Implement retry logic, queue offline writes, sync on reconnect |
| Subscribing to too-broad data | Subscribe to specific paths/queries, not entire collections |
| Ignoring security rules (Firebase) | Always set Firestore security rules — default is open! |
| No rate limiting on writes | Rate-limit writes to prevent abuse and cost explosion |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│             REALTIME DATABASES                            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  What: Databases that push changes to clients instantly  │
│                                                          │
│  Firebase RTDB: JSON tree, simple, Google-managed        │
│  Firestore: Document DB, better queries, offline         │
│  Supabase: PostgreSQL + realtime, open-source            │
│  Custom: PostgreSQL LISTEN/NOTIFY + WebSocket            │
│                                                          │
│  Conflict Resolution:                                    │
│  - Last Write Wins (simple, lossy)                       │
│  - Operational Transform (Google Docs)                   │
│  - CRDTs (Figma — mathematically conflict-free)          │
│                                                          │
│  Use when: Chat, collaboration, live dashboards,         │
│            multiplayer, notifications                    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **What's the difference between Firebase Realtime Database and Firestore? When would you pick one over the other?**
2. **How does PostgreSQL LISTEN/NOTIFY work for building realtime features?**
3. **What are CRDTs and why are they better than Last Write Wins for collaborative editing?**
4. **Design a realtime collaborative whiteboard — which databases and protocols would you use?**
5. **Supabase uses PostgreSQL for realtime. What are the limitations compared to Firebase?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Firebase RTDB: Single JSON tree, data stored as one big nested object. Limited queries — no compound queries, no inequality on multiple fields. Better for small, simple real-time apps (chat rooms, presence). Firestore: Document/collection model, richer queries (composite indexes, array-contains, pagination), better offline support with local persistence, auto-scaling. Pick RTDB for: simple real-time sync (100s of users), low-latency presence. Pick Firestore for: complex queries, larger apps, mobile apps needing offline, when you need better data organization.

**2.** PostgreSQL LISTEN/NOTIFY is a pub/sub mechanism built into the database. A trigger fires on INSERT/UPDATE/DELETE and calls `pg_notify('channel', payload)`. A long-running client connection runs `LISTEN channel` and receives notifications. In practice: your Node.js server maintains a persistent PG connection with LISTEN, receives notifications, and forwards them to WebSocket clients. Limitation: payload is limited to 8000 bytes, and if the listening connection drops, notifications are lost (not queued).

**3.** Last Write Wins (LWW): Uses timestamps to pick the "winner." Problem: if User A writes "Hello World" and User B writes "Hello Earth" at nearly the same time, one edit is completely lost. CRDTs (Conflict-free Replicated Data Types): Data structures mathematically designed to merge without conflicts. Example: G-Counter — each node tracks its own count, merge takes max of each. For text: sequence CRDTs (like Yjs, Automerge) assign unique IDs to each character, allowing insertions and deletions to merge deterministically. No central server needed. Figma uses CRDTs for multiplayer design — every operation is applied locally and synced without conflicts.

**4.** Realtime collaborative whiteboard: Transport: WebSocket (bidirectional, low latency). State management: CRDTs (Yjs library) for conflict-free merging of drawing operations. Persistence: PostgreSQL for user accounts, board metadata. Redis for ephemeral state (cursor positions, presence — "who's online"). Object storage (S3) for exported images/PDFs. Architecture: Client sends drawing ops via WebSocket → server broadcasts to all connected clients via WebSocket → periodically persist CRDT state to DB. Offline: store ops locally, merge on reconnect using CRDT guarantees.

**5.** Supabase realtime limitations vs Firebase: (1) No built-in offline support — Firebase caches data locally and syncs when back online; Supabase doesn't. (2) Connection limits — PostgreSQL has connection limits (though Supabase uses connection pooling). (3) Notification payload size — pg_notify has 8KB payload limit. (4) No client-side optimistic writes — Firebase applies writes optimistically before server confirmation. (5) Scaling — Firebase auto-scales globally; Supabase requires manual scaling or their managed service. (6) However, Supabase advantages: full SQL power, open-source, self-hostable, no vendor lock-in, Row Level Security built on PostgreSQL policies.

</details>

---

*Next: [../06-cloud-native-aws/01-core-aws-services.md](../06-cloud-native-aws/01-core-aws-services.md)*
