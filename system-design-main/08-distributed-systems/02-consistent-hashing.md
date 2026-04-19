# 🔄 Consistent Hashing

---

## 1. Simple Explanation (Beginner Level)

**Consistent Hashing** = A way to distribute data across multiple servers such that when you add or remove a server, only a minimal amount of data needs to move.

```
Normal hashing (modulo):
  server = hash(key) % N_servers
  Problem: If you add 1 server, EVERYTHING remaps! 💥
  
  3 servers → 4 servers:
  hash("user:1") % 3 = 1 → hash("user:1") % 4 = 2  (MOVED!)
  hash("user:2") % 3 = 0 → hash("user:2") % 4 = 1  (MOVED!)
  Almost all keys move → massive cache miss storm

Consistent hashing:
  When you add 1 server, only ~1/N of keys move ✅
  3 → 4 servers: only ~25% of keys move
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **Hash ring** | A circular highway with exits (servers) at fixed points |
| **Key** | A car entering the highway at some point |
| **Routing** | Car drives clockwise to the nearest exit (server) |
| **Add server** | Adding a new exit — only cars between the previous exit and new one change route |
| **Virtual nodes** | Each server has multiple exits for even distribution |
| **Remove server** | Removing an exit — those cars go to the next exit clockwise |

---

## 3. Technical Working (Step-by-Step)

### The Hash Ring

```
┌──────────────────────────────────────────────────────────┐
│       CONSISTENT HASHING RING                             │
├──────────────────────────────────────────────────────────┤
│                                                          │
│               0 / 2^32                                   │
│                 ●                                        │
│            /         \                                   │
│          /             \                                 │
│        ●                 ●                               │
│     Server A          Server B                           │
│       /                   \                              │
│      /                     \                             │
│     ●─── key:user1          ●                            │
│    (hash pos)            Server C                        │
│      \                     /                             │
│       \                   /                              │
│        ●─── key:user2   ●                                │
│       (hash pos)   (hash pos)                            │
│          \         key:user3                              │
│            \       /                                     │
│              ●───●                                       │
│                                                          │
│  Rule: Each key goes to the NEXT server CLOCKWISE        │
│                                                          │
│  key:user1 → clockwise → Server A                        │
│  key:user2 → clockwise → Server C                        │
│  key:user3 → clockwise → Server A                        │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Adding a Server

```
┌──────────────────────────────────────────────────────────┐
│       ADDING SERVER D                                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Before (3 servers):                                     │
│                                                          │
│        A ──── B ──── C ──── (back to A)                  │
│        ├─k1   ├─k4   ├─k7                               │
│        ├─k2   ├─k5   ├─k8                               │
│        └─k3   └─k6   └─k9                               │
│                                                          │
│  After adding D (between B and C):                       │
│                                                          │
│        A ──── B ──── D ──── C ──── (back to A)           │
│        ├─k1   ├─k4   ├─k7   ├─k8                        │
│        ├─k2   ├─k5          └─k9                         │
│        └─k3   └─k6                                       │
│                                                          │
│  Only k7 moved! (from C to D)                            │
│  k1-k6, k8-k9 stay on same server ✅                    │
│                                                          │
│  With N servers, adding 1 server moves ~1/N keys         │
│  3 servers → 4: ~33% keys move (vs 75% with modulo)     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Virtual Nodes (Vnodes)

```
┌──────────────────────────────────────────────────────────┐
│       VIRTUAL NODES                                       │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Problem: With only 3 points on the ring,                │
│  distribution can be very uneven                         │
│                                                          │
│  Without vnodes:                                         │
│  Server A: 15% of keys  ❌ uneven                        │
│  Server B: 65% of keys  ❌                               │
│  Server C: 20% of keys  ❌                               │
│                                                          │
│  Solution: Each server gets multiple positions           │
│  (virtual nodes / replicas) on the ring                  │
│                                                          │
│  With vnodes (150 per server = 450 total points):        │
│                                                          │
│       A0    B0     A1      C0     B1     C1              │
│        ●─────●──────●───────●──────●──────●──→           │
│      A2  C2  B2   A3  C3   B3  A4   ...                  │
│        ●──●───●────●───●────●───●───...                  │
│                                                          │
│  Server A: ~33.2% of keys  ✅ nearly even                │
│  Server B: ~33.5% of keys  ✅                            │
│  Server C: ~33.3% of keys  ✅                            │
│                                                          │
│  More vnodes = better distribution                       │
│  Typical: 100-200 vnodes per physical server             │
│                                                          │
│  Bonus: Powerful server → more vnodes                    │
│  Server with 2x RAM → 2x vnodes → handles 2x data       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Comparison: Modulo vs Consistent Hashing

```
┌──────────────────┬───────────────────┬───────────────────┐
│ Aspect           │ Modulo Hashing    │ Consistent Hash   │
├──────────────────┼───────────────────┼───────────────────┤
│ Formula          │ hash(k) % N       │ hash ring + next  │
│                  │                   │ clockwise server   │
├──────────────────┼───────────────────┼───────────────────┤
│ Add server       │ ~100% keys move   │ ~1/N keys move    │
│ (3→4)            │ (75%)             │ (~25%)            │
├──────────────────┼───────────────────┼───────────────────┤
│ Remove server    │ ~100% keys move   │ ~1/N keys move    │
│ (4→3)            │ (75%)             │ (~25%)            │
├──────────────────┼───────────────────┼───────────────────┤
│ Distribution     │ Even (if N fixed) │ Needs vnodes      │
├──────────────────┼───────────────────┼───────────────────┤
│ Complexity       │ O(1)              │ O(log N) lookup   │
├──────────────────┼───────────────────┼───────────────────┤
│ Use case         │ Fixed server count│ Dynamic clusters   │
└──────────────────┴───────────────────┴───────────────────┘
```

---

## 4. Where Used in Real Systems?

| System | How Consistent Hashing is Used |
|---|---|
| **Amazon DynamoDB** | Partition data across storage nodes |
| **Apache Cassandra** | Assign data to nodes using token ring |
| **Memcached** | Distribute cache keys across servers |
| **Redis Cluster** | Hash slots (16384 slots, similar concept) |
| **Discord** | Route users to gateway servers |
| **Akamai CDN** | Route requests to edge servers |

---

## 5. Practical Example

### Consistent Hash Ring (Node.js)
```javascript
const crypto = require('crypto');

class ConsistentHashRing {
  constructor(vnodeCount = 150) {
    this.vnodeCount = vnodeCount;
    this.ring = new Map();       // hash position → server name
    this.sortedKeys = [];        // sorted hash positions
    this.servers = new Set();    // physical servers
  }

  // Generate hash for a key (returns position on ring)
  _hash(key) {
    return parseInt(
      crypto.createHash('md5').update(key).digest('hex').slice(0, 8),
      16
    );
  }

  // Add a server to the ring
  addServer(server) {
    if (this.servers.has(server)) return;
    this.servers.add(server);

    // Create virtual nodes
    for (let i = 0; i < this.vnodeCount; i++) {
      const vnodeKey = `${server}:vnode${i}`;
      const hash = this._hash(vnodeKey);
      this.ring.set(hash, server);
      this.sortedKeys.push(hash);
    }

    // Keep sorted for binary search
    this.sortedKeys.sort((a, b) => a - b);
    
    console.log(`Added server: ${server} (${this.vnodeCount} vnodes)`);
  }

  // Remove a server from the ring
  removeServer(server) {
    if (!this.servers.has(server)) return;
    this.servers.delete(server);

    for (let i = 0; i < this.vnodeCount; i++) {
      const vnodeKey = `${server}:vnode${i}`;
      const hash = this._hash(vnodeKey);
      this.ring.delete(hash);
    }

    this.sortedKeys = this.sortedKeys.filter(k => this.ring.has(k));
    
    console.log(`Removed server: ${server}`);
  }

  // Find which server a key belongs to
  getServer(key) {
    if (this.sortedKeys.length === 0) return null;

    const hash = this._hash(key);

    // Binary search for the next server clockwise
    let low = 0, high = this.sortedKeys.length - 1;
    
    while (low < high) {
      const mid = Math.floor((low + high) / 2);
      if (this.sortedKeys[mid] < hash) {
        low = mid + 1;
      } else {
        high = mid;
      }
    }

    // If hash is beyond the last key, wrap around to first
    const index = this.sortedKeys[low] >= hash ? low : 0;
    
    return this.ring.get(this.sortedKeys[index]);
  }

  // Get N servers for replication
  getServers(key, replicaCount = 3) {
    if (this.servers.size === 0) return [];
    
    const servers = [];
    const hash = this._hash(key);
    
    // Find starting position
    let startIdx = this.sortedKeys.findIndex(k => k >= hash);
    if (startIdx === -1) startIdx = 0;
    
    // Walk clockwise, collect unique physical servers
    let idx = startIdx;
    while (servers.length < Math.min(replicaCount, this.servers.size)) {
      const server = this.ring.get(this.sortedKeys[idx]);
      if (!servers.includes(server)) {
        servers.push(server);
      }
      idx = (idx + 1) % this.sortedKeys.length;
    }
    
    return servers;
  }

  // Show distribution stats
  getDistribution() {
    const distribution = {};
    this.servers.forEach(s => distribution[s] = 0);
    
    // Sample 10,000 random keys
    for (let i = 0; i < 10000; i++) {
      const key = `sample-key-${i}`;
      const server = this.getServer(key);
      distribution[server]++;
    }
    
    const total = 10000;
    Object.keys(distribution).forEach(s => {
      distribution[s] = `${((distribution[s] / total) * 100).toFixed(1)}%`;
    });
    
    return distribution;
  }
}

// ========== USAGE ==========

const ring = new ConsistentHashRing(150);

// Add servers
ring.addServer('server-1');
ring.addServer('server-2');
ring.addServer('server-3');

// Route keys to servers
console.log('\n--- Key Routing ---');
const keys = ['user:101', 'user:202', 'user:303', 'session:abc', 'cache:xyz'];
keys.forEach(key => {
  console.log(`${key} → ${ring.getServer(key)}`);
});

// Check distribution
console.log('\n--- Distribution (3 servers) ---');
console.log(ring.getDistribution());

// Add a server — see minimal disruption
console.log('\n--- After adding server-4 ---');
ring.addServer('server-4');

const moved = keys.filter(key => {
  const before = ring.getServer(key); // Actually changed, but for demo
  return true;
});

keys.forEach(key => {
  console.log(`${key} → ${ring.getServer(key)}`);
});
console.log(ring.getDistribution());

// Replication
console.log('\n--- Replication (3 replicas) ---');
console.log('user:101 replicated to:', ring.getServers('user:101', 3));

// ========== DISTRIBUTED CACHE USING CONSISTENT HASHING ==========

class DistributedCache {
  constructor(servers) {
    this.ring = new ConsistentHashRing(150);
    this.caches = {};
    
    servers.forEach(server => {
      this.ring.addServer(server);
      this.caches[server] = new Map(); // In reality: Redis connection
    });
  }

  async set(key, value, ttlMs = 60000) {
    const server = this.ring.getServer(key);
    this.caches[server].set(key, { value, expiresAt: Date.now() + ttlMs });
    console.log(`SET ${key} → ${server}`);
  }

  async get(key) {
    const server = this.ring.getServer(key);
    const entry = this.caches[server].get(key);
    
    if (!entry) return null;
    if (Date.now() > entry.expiresAt) {
      this.caches[server].delete(key);
      return null;
    }
    
    console.log(`GET ${key} → ${server} → HIT`);
    return entry.value;
  }

  async addServer(server) {
    this.ring.addServer(server);
    this.caches[server] = new Map();
    // In production: migrate affected keys from neighboring servers
  }

  async removeServer(server) {
    // In production: migrate keys to next server before removing
    this.ring.removeServer(server);
    delete this.caches[server];
  }
}

// Usage
const cache = new DistributedCache(['cache-1', 'cache-2', 'cache-3']);
// cache.set('user:1', { name: 'Keshav' });
// cache.get('user:1');
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using modulo hashing for dynamic clusters | Use consistent hashing when servers change |
| No virtual nodes (uneven distribution) | Use 100-200 vnodes per server |
| Not handling server failure | Replicate data to N servers (walk clockwise) |
| Using a weak hash function (clustering) | Use MD5/SHA-256 for good distribution |
| Ignoring data migration when adding servers | Migrate affected keys from neighbor after adding |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       CONSISTENT HASHING                                  │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Concept: Hash ring where keys go to next server CW      │
│                                                          │
│  Key Property: add/remove server → only 1/N keys move    │
│  vs modulo: add/remove server → almost ALL keys move     │
│                                                          │
│  Virtual nodes: 100-200 per server for even distribution │
│                                                          │
│  Lookup: O(log N) using binary search on sorted ring     │
│                                                          │
│  Replication: walk clockwise, pick next K unique servers │
│                                                          │
│  Used by: DynamoDB, Cassandra, Redis Cluster,            │
│  Memcached, CDNs, Discord                                │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why does modulo hashing fail when servers are added/removed?**
2. **How do virtual nodes solve the uneven distribution problem?**
3. **How does Cassandra use consistent hashing for data distribution?**
4. **Design a distributed cache for 100 servers using consistent hashing.**
5. **What happens when a server goes down — how is data recovered?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Modulo hashing: server = hash(key) % N. When N changes (add/remove server), almost every key gets a different result. Example: key with hash 17. 17 % 3 = 2 (server 2). 17 % 4 = 1 (server 1). Key moves! This happens for ~(N-1)/N keys. For 3→4 servers: 75% of keys move. This causes: massive cache miss storm (all cache invalidated), heavy load on databases (cache misses → DB queries), potential downtime. Consistent hashing: only keys in the arc between the new server and its predecessor move → ~1/N keys = 25%.

**2.** Virtual nodes: Without vnodes, 3 servers get 3 random positions on the ring. Due to randomness, one server might "own" 60% of the ring while another owns 10%. With 150 vnodes each: 450 evenly spread positions. Law of large numbers: each server gets ~33.3% ± 1%. Additional benefit: when a server goes down, its load is spread across ALL other servers (not just one neighbor). Also: heterogeneous hardware — give a powerful server 300 vnodes, a weaker one 100 vnodes → proportional data distribution based on capacity.

**3.** Cassandra consistent hashing: Each node is assigned a "token" (position on the ring, 2^63 range). Each partition key is hashed using Murmur3 → position on ring → assigned to the node that owns that range. Replication: data is copied to N-1 additional nodes clockwise (replication factor, typically 3). When a node joins: it splits an existing node's range and takes half. Existing node streams the relevant data. When a node leaves: its range is taken by the next node clockwise. Cassandra uses virtual nodes (vnodes) by default (256 per node) for better distribution and faster rebalancing.

**4.** Distributed cache with 100 servers: (1) Consistent hash ring with 150 vnodes per server = 15,000 points on ring. (2) Client library: hash key → binary search ring → route to server. (3) Replication: write to primary + 2 replicas (next 2 unique servers clockwise). Read from primary, fallback to replicas. (4) Server failure: detect via health checks (every 5s). Temporarily route to next server. Replicas serve reads. When server recovers, resync from replicas. (5) Adding servers: new server takes ownership of its ring arc. Migrate keys from predecessor (background streaming). During migration: new server proxies to old for keys not yet migrated. (6) Client-side caching of ring topology — don't query ring on every request. Invalidate on topology change event (pub/sub). (7) Hot keys: detect and replicate to more servers or use local cache.

**5.** Server failure recovery: (1) Immediate: ring detects failure (health check timeout). Keys that were on failed server → automatically routed to next server clockwise. If replicas exist, reads succeed from replicas. (2) If no replicas: cache miss → fallback to database. Load increases temporarily. (3) Recovery: when server comes back, it reclaims its ring positions. Fetch stale keys from neighbor (or database). Use "hinted handoff" (Cassandra pattern): neighbor server stores hints about writes that should've gone to the failed server. On recovery, replay hints. (4) Permanent removal: explicitly remove from ring. Redistribute its vnodes among remaining servers. Migrate data from replicas. (5) Best practice: always replicate critical data to 2-3 servers. Use anti-entropy repair (periodic background sync between replicas).

</details>

---

*Next: [05-key-value-store-design.md](./05-key-value-store-design.md)*
