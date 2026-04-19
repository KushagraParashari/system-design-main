# 🏗️ Multi-Level Caching

---

## 1. Simple Explanation

Multi-level caching places **multiple cache layers** between the client and the database, each progressively closer to the data source. A request checks L1 (fastest, smallest) first, then L2, then L3, and only hits the database on a total cache miss.

```
Request flow:

Client → L1 (In-Process) → L2 (Distributed/Redis) → L3 (CDN/Edge) → Database
         ~0.1ms             ~1-5ms                    ~10-50ms        ~50-200ms

Hit rates compound:
  L1 hit rate: 60%   → 60% of requests served in 0.1ms
  L2 hit rate: 85%   → 34% of requests (40% × 85%) served in 1-5ms
  L3 hit rate: 95%   → 6% of remaining served in 10-50ms
  DB hits:           → only 0.6% of requests reach database!
```

---

## 2. Real-World Analogy

**Library system**: Your brain is L1 cache (instant recall of books you just read). Your desk bookshelf is L2 (quick access to frequently used books). The library downstairs is L3 (takes a walk but has many more books). Interlibrary loan is the database (days to get a rare book from another city).

Each level is slower but has more capacity. You only go to the next level when the current one doesn't have what you need.

---

## 3. Technical Deep Dive

### Cache Layers in a Typical Web Application

```
┌──────────────────────────────────────────────────────────────┐
│  LAYER 1: Browser/Client Cache                               │
│  What: HTTP cache headers (Cache-Control, ETag, Last-Modified)│
│  Size: Per user, limited by device memory/disk               │
│  TTL: Seconds to days                                        │
│  Hit: 0ms (no network request at all)                        │
├──────────────────────────────────────────────────────────────┤
│  LAYER 2: CDN / Edge Cache (CloudFront, Cloudflare)          │
│  What: Static assets, API responses at edge PoPs             │
│  Size: Terabytes across global PoPs                          │
│  TTL: Minutes to hours                                       │
│  Hit: 5-50ms (nearest edge location)                         │
├──────────────────────────────────────────────────────────────┤
│  LAYER 3: API Gateway / Reverse Proxy Cache (Nginx, Varnish) │
│  What: Full HTTP responses cached at gateway level           │
│  Size: GBs on the proxy server                               │
│  TTL: Seconds to minutes                                     │
│  Hit: 1-5ms (in-datacenter)                                  │
├──────────────────────────────────────────────────────────────┤
│  LAYER 4: Application In-Process Cache (Node-Cache, Guava)   │
│  What: Hot objects in application heap memory                 │
│  Size: MBs (limited by process memory)                       │
│  TTL: Seconds to minutes                                     │
│  Hit: ~0.1ms (memory access, no network)                     │
├──────────────────────────────────────────────────────────────┤
│  LAYER 5: Distributed Cache (Redis, Memcached)               │
│  What: Shared cache across all app instances                  │
│  Size: GBs to TBs (cluster mode)                             │
│  TTL: Minutes to hours                                       │
│  Hit: 1-5ms (network call within datacenter)                 │
├──────────────────────────────────────────────────────────────┤
│  LAYER 6: Database Query Cache / Materialized Views          │
│  What: Pre-computed query results stored in DB               │
│  Size: GB-level                                              │
│  TTL: Application-managed                                    │
│  Hit: 5-20ms (avoids complex joins/aggregations)             │
└──────────────────────────────────────────────────────────────┘
                    ↓ MISS all layers ↓
              ┌─────────────────────┐
              │    Database (disk)  │
              │    50-500ms         │
              └─────────────────────┘
```

### Consistency Between Layers

```
CHALLENGE: Object is cached in L1, L2, and L3.
           Source data changes. How do you invalidate all layers?

STRATEGIES:
  1. TTL-based (eventual consistency)
     - Each layer has a TTL. Stale data served until expiry.
     - Simple but may serve stale data for up to TTL duration.
     - Best for: content that can be slightly stale (news, product listings)

  2. Event-driven invalidation
     - Data change → publish event → all cache layers invalidate
     - Complex but consistent.
     - Best for: frequently changing data (inventory, prices)

  3. Write-through cascade
     - Write updates DB + all cache layers atomically
     - Strongest consistency, highest write latency
     - Best for: critical data (user profile, permissions)

GOTCHA: In-process cache (L4) is per-instance.
        With 10 app servers, each has its own L4.
        After invalidation event, all 10 must clear their local cache.
        → Use pub/sub (Redis pub/sub) to broadcast invalidation.
```

---

## 4. Real Systems

| Company | Multi-Level Strategy |
|---------|---------------------|
| **Facebook** | Browser → CDN → TAO (graph cache) → MySQL. TAO is a write-through graph cache serving billions of reads/sec |
| **Netflix** | Client → CDN (Open Connect) → EVCache (distributed) → Cassandra. EVCache serves 30M+ req/sec |
| **Twitter** | CDN → Redis (timeline cache) → Manhattan (KV store) → MySQL |
| **Stack Overflow** | Browser → CDN → IIS output cache → Redis → SQL Server. 95%+ hit rate at Redis layer |

---

## 5. Practical Code

```javascript
const NodeCache = require('node-cache');
const Redis = require('ioredis');

// L1: In-process cache (per instance)
const l1Cache = new NodeCache({ stdTTL: 30, maxKeys: 10000 });

// L2: Distributed cache (shared)
const redis = new Redis({ host: 'redis-cluster', port: 6379 });

async function getUser(userId) {
  const key = `user:${userId}`;

  // L1: Check in-process cache first (~0.1ms)
  const l1 = l1Cache.get(key);
  if (l1) {
    console.log('L1 HIT');
    return l1;
  }

  // L2: Check Redis (~1-5ms)
  const l2 = await redis.get(key);
  if (l2) {
    console.log('L2 HIT');
    const parsed = JSON.parse(l2);
    l1Cache.set(key, parsed);  // Backfill L1
    return parsed;
  }

  // L3: Database (~50-200ms)
  console.log('CACHE MISS → DB');
  const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);

  // Backfill both cache layers
  l1Cache.set(key, user);
  await redis.setex(key, 300, JSON.stringify(user));  // 5 min TTL

  return user;
}

// Invalidation: clear all layers on write
async function updateUser(userId, data) {
  await db.query('UPDATE users SET name=$1 WHERE id=$2', [data.name, userId]);

  const key = `user:${userId}`;
  l1Cache.del(key);              // Clear L1 (this instance only!)
  await redis.del(key);          // Clear L2

  // Broadcast invalidation to all instances via pub/sub
  await redis.publish('cache:invalidate', JSON.stringify({ key }));
}

// Subscribe to invalidation events (on app startup)
const subscriber = new Redis();
subscriber.subscribe('cache:invalidate');
subscriber.on('message', (channel, message) => {
  const { key } = JSON.parse(message);
  l1Cache.del(key);  // Clear local L1 cache
});
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Same TTL on all layers | L1 should be shorter than L2 (it's per-instance, no shared invalidation) | L1: 30s, L2: 5min, CDN: 1hr |
| Forgetting L1 is per-instance | 10 servers = 10 different L1 caches, potential inconsistency | Use pub/sub for L1 invalidation broadcasts |
| Caching everything in all layers | Wastes memory, increases invalidation complexity | Cache hot data in L1, warm data in L2, static in CDN |
| Not monitoring hit rates per layer | Can't tell which layer is effective | Track hit/miss rates for each layer separately |
| Invalidating one layer, forgetting others | User sees stale data from un-invalidated layer | Invalidation must cascade through ALL layers |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  L1 (in-process): ~0.1ms, small, per-instance          │
│  L2 (Redis): ~1-5ms, shared, medium capacity            │
│  L3 (CDN): ~10-50ms, global, huge capacity              │
│  Compounding: 60% L1 + 85% L2 = 94% before DB          │
│  Invalidation must cascade through ALL layers           │
│  Use pub/sub for L1 cross-instance invalidation         │
│  Shorter TTLs for closer layers (L1 < L2 < CDN)        │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your system has L1 (60% hit rate, 0.1ms) and L2 (90% hit rate, 3ms). What's the average latency for a cache hit? What happens to average latency if L1 hit rate drops to 30%?

2. You have 20 app server instances, each with an in-process L1 cache. A user updates their profile. How do you ensure all 20 instances serve the updated data?

3. Why should L1 TTL be shorter than L2 TTL?

4. Design a multi-level caching strategy for a news website serving 10M page views/day. Which content goes in which layer?

---

## 9. Answer Key

1. **Average hit latency**: 60% × 0.1ms + 40% × 90% × 3ms = 0.06 + 1.08 = **1.14ms average**. If L1 drops to 30%: 30% × 0.1ms + 70% × 90% × 3ms = 0.03 + 1.89 = **1.92ms** (68% slower). This shows L1 hit rate matters enormously.

2. **Options**: (a) Redis pub/sub: publish `invalidate:user:123` → all instances subscribe and clear their L1. (b) Short L1 TTL (15-30s): accept brief staleness, L1 auto-expires. (c) Versioned caching: cache key includes version number, increment version on update. Most production systems use pub/sub + short TTL as belt-and-suspenders.

3. **L1 is per-instance**: no way to externally invalidate it quickly. Short TTL (30s) limits maximum staleness. L2 (Redis) can be explicitly invalidated via DELETE, so longer TTL (5 min) is safe because invalidation is immediate when triggered.

4. **News site**: Homepage (CDN: 5min TTL, very high traffic), article content (CDN: 1hr, rarely changes after publish), user session data (L2 Redis: no CDN, private), trending/breaking (L1: 15s TTL, L2: 1min, changes frequently), ads (no cache — personalized, needs fresh tracking), static assets (CDN: 1 year with cache-busting hashes).
