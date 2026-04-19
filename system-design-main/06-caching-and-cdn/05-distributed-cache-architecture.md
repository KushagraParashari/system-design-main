# 🌐 Distributed Cache Architecture

---

## 1. Simple Explanation

A distributed cache spreads cached data **across multiple server nodes** so that all application instances share the same cache. Unlike in-process caching (local to one server), a distributed cache is a separate service that any server can read/write.

```
WITHOUT distributed cache:        WITH distributed cache:
┌──────┐  ┌──────┐  ┌──────┐    ┌──────┐  ┌──────┐  ┌──────┐
│ App1 │  │ App2 │  │ App3 │    │ App1 │  │ App2 │  │ App3 │
│ [C1] │  │ [C2] │  │ [C3] │    └──┬───┘  └──┬───┘  └──┬───┘
└──────┘  └──────┘  └──────┘       │        │        │
  Each has its own cache            └────────┼────────┘
  (different data, wasted RAM)               │
                                    ┌────────┴────────┐
                                    │  Redis Cluster   │
                                    │  (shared cache)  │
                                    └─────────────────┘
```

---

## 2. Real-World Analogy

**Shared whiteboard vs personal notebooks**: In-process cache = each person takes their own notes (might have different versions). Distributed cache = one shared whiteboard that everyone reads from (single source of truth, but you have to walk over to it).

---

## 3. Technical Deep Dive

### Redis vs Memcached

```
FEATURE              REDIS                    MEMCACHED
─────────────────────────────────────────────────────────
Data structures      Strings, hashes, lists,  Strings only
                     sets, sorted sets,
                     streams, bitmaps
Persistence          RDB snapshots + AOF      None (pure cache)
Replication          Built-in leader-follower  None
Clustering           Redis Cluster (16384     Client-side consistent
                     hash slots)              hashing
Memory efficiency    Higher overhead per key   Lower overhead
Threading            Single-threaded (6.0+    Multi-threaded
                     has I/O threads)
Pub/Sub              Yes                      No
Lua scripting        Yes                      No
Max value size       512MB                    1MB

WHEN TO USE REDIS:
  • Need data structures (sorted sets for leaderboards)
  • Need persistence (cache survives restart)
  • Need pub/sub (cache invalidation broadcasts)
  • Need atomic operations (counters, rate limiters)

WHEN TO USE MEMCACHED:
  • Simple key-value caching at massive scale
  • Need multi-threaded performance
  • Lowest possible memory overhead per key
  • Ephemeral cache only (no persistence needed)
```

### Redis Cluster Architecture

```
┌─────────────────────────────────────────┐
│           Redis Cluster (6 nodes)       │
│                                         │
│  Primary A ──── Replica A'              │
│  [slots 0-5460]                         │
│                                         │
│  Primary B ──── Replica B'              │
│  [slots 5461-10922]                     │
│                                         │
│  Primary C ──── Replica C'              │
│  [slots 10923-16383]                    │
│                                         │
│  Key → CRC16(key) % 16384 = slot       │
│  Slot → determines which primary owns   │
└─────────────────────────────────────────┘

SCALING:
  Add node D → redistribute slots from A, B, C
  Keys in moved slots are migrated live
  No downtime required

FAILOVER:
  Primary A dies → Replica A' promoted to Primary
  Cluster continues serving (automatic)
  When old A comes back, it becomes new replica
```

### Consistent Hashing for Cache Distribution

```
Without consistent hashing:
  hash(key) % N = node
  If N changes (add/remove node): ALL keys rehash → massive cache miss storm

With consistent hashing:
  Hash ring with virtual nodes
  Add/remove node → only K/N keys move (K=total keys, N=nodes)
  
  Example: 1M keys, 10 nodes
  Remove 1 node: only ~100K keys (10%) need to move
  Without: all 1M keys rehash → complete cache invalidation
```

---

## 4. Real Systems

| Company | Distributed Cache | Scale |
|---------|-----------------|-------|
| **Twitter** | Redis clusters | 100TB+ of cache across thousands of nodes |
| **Netflix** | EVCache (Memcached-based) | 30M+ requests/sec, multiple AWS regions |
| **Instagram** | Redis + Memcached | Redis for sessions/counters, Memcached for feed cache |
| **Pinterest** | Redis Cluster | 10,000+ Redis instances for real-time data |
| **GitHub** | Memcached | Caches repository data, issues, pull request metadata |

---

## 5. Practical Code

```javascript
const Redis = require('ioredis');

// Redis Cluster connection
const cluster = new Redis.Cluster([
  { host: 'redis-1', port: 6379 },
  { host: 'redis-2', port: 6379 },
  { host: 'redis-3', port: 6379 },
]);

// Cache-aside with distributed cache
async function getCachedData(key, fetchFn, ttl = 300) {
  // Try cache first
  const cached = await cluster.get(key);
  if (cached) return JSON.parse(cached);

  // Cache miss — fetch from source
  const data = await fetchFn();
  
  // Write to cache with TTL
  await cluster.setex(key, ttl, JSON.stringify(data));
  return data;
}

// Example usage
const user = await getCachedData(
  `user:${userId}`,
  () => db.query('SELECT * FROM users WHERE id = $1', [userId]),
  300  // 5 min TTL
);

// Hash tags for co-locating related keys on same slot
// Redis Cluster only guarantees atomic operations on keys in same slot
// {user:123}:profile and {user:123}:settings → both hash on "user:123"
async function getUserProfile(userId) {
  const pipeline = cluster.pipeline();
  pipeline.get(`{user:${userId}}:profile`);
  pipeline.get(`{user:${userId}}:settings`);
  pipeline.get(`{user:${userId}}:preferences`);
  const results = await pipeline.exec();
  return results.map(([err, val]) => val ? JSON.parse(val) : null);
}

// Connection pooling for high throughput
const redis = new Redis({
  host: 'redis-primary',
  port: 6379,
  maxRetriesPerRequest: 3,
  retryStrategy(times) {
    return Math.min(times * 50, 2000);  // Exponential backoff, cap at 2s
  },
  enableReadyCheck: true,
  lazyConnect: true,
});
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Using cache as primary data store | Cache can be evicted or lost → data loss | Cache is acceleration, DB is source of truth |
| Not handling cache connection failures | App crashes when Redis is down | Fallback to DB on cache failure (degrade gracefully) |
| Storing huge objects (>1MB) | Blocks Redis single thread, increases latency | Compress large values, split into smaller keys |
| No eviction policy configured | Redis fills up → rejects writes or OOM kills | Set maxmemory + eviction policy (allkeys-lru) |
| Not using hash tags in Redis Cluster | Multi-key operations (pipelines, Lua) fail across slots | Use `{prefix}:key` pattern to co-locate related keys |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Redis: rich data structures, persistence, pub/sub     │
│  Memcached: simple, multi-threaded, lower overhead     │
│  Redis Cluster: auto-sharding via 16384 hash slots     │
│  Consistent hashing: only K/N keys move on rebalance   │
│  Use {hash tags} in Redis Cluster for co-location     │
│  Always handle cache failures gracefully (fallback)    │
│  Set maxmemory + eviction policy (allkeys-lru)         │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. You have 6 Redis Cluster nodes (3 primary + 3 replica). Primary A dies. What happens? What if Replica A' also dies 30 seconds later?

2. Why does Instagram use BOTH Redis AND Memcached? What does each handle?

3. You're migrating from a single Redis instance to a 3-node Redis Cluster. What changes are required in your application code?

4. Your Redis Cluster is at 90% memory. You add a 4th primary node. Does this immediately free up memory on the existing nodes? Explain.

---

## 9. Answer Key

1. **Primary A dies**: Replica A' is promoted to Primary within seconds (automatic failover). Cluster continues with A', B, C as primaries. **If A' also dies**: the hash slots owned by A/A' become unavailable. Cluster enters degraded state — keys in slots 0-5460 return errors, rest of cluster works. Recovery: bring up a new node and assign it the orphaned slots.

2. **Redis**: sessions (need data structures/TTL), rate limiting (atomic INCR), pub/sub (cache invalidation). **Memcached**: feed cache (massive key-value volume, simpler, lower per-key memory overhead, multi-threaded for throughput). Each tool for its strength.

3. **Changes needed**: (a) Multi-key commands (MGET, pipelines) only work if keys are on the same slot → add hash tags `{user:123}:*`. (b) Use Redis Cluster client library (not standard Redis client). (c) Lua scripts only work on keys in the same slot. (d) Some commands disabled in cluster mode (SELECT, DBSIZE). (e) Connection handling changes (connecting to multiple nodes).

4. **Not immediately**. Adding node D means Redis Cluster needs to reshard — move some hash slots from A, B, C to D. This is a manual/operator-triggered process (`redis-cli --cluster reshard`). During resharding, keys in migrated slots are moved to D, freeing memory on source nodes. Until resharding, node D is empty and existing nodes stay at 90%.
