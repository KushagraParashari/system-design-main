# 🎂 Cache at Every Layer

---

## 1. Simple Explanation

Every layer in a modern web stack has its own caching mechanism. Understanding where caching happens — and how to control it — is the difference between a system that handles 1K QPS and one that handles 100K QPS.

```
Full request path with caching at every layer:

Browser Cache → DNS Cache → CDN Edge → Load Balancer
    → API Gateway Cache → Application Cache (L1 in-process)
    → Distributed Cache (Redis) → Database Query Cache
    → Database Buffer Pool (OS page cache)
```

---

## 2. Real-World Analogy

**Shopping trip optimization**: You check your fridge (browser cache) → check your pantry (local cache) → check the corner store (CDN) → check the supermarket (distributed cache) → order from the farm (database). Each step is slower but has more variety. Smart shopping means going to the farm as rarely as possible.

---

## 3. Technical Deep Dive

### Layer-by-Layer Breakdown

```
┌─────────────────────────────────────────────────────────────┐
│  1. BROWSER CACHE                                           │
│     Control: Cache-Control, ETag, Last-Modified headers     │
│     What: Static assets (JS, CSS, images), API responses    │
│     TTL: seconds (API) to years (versioned assets)          │
│                                                             │
│     Cache-Control: public, max-age=31536000 (static assets) │
│     Cache-Control: private, max-age=0, must-revalidate (API)│
│     ETag: "abc123" → 304 Not Modified (conditional request) │
├─────────────────────────────────────────────────────────────┤
│  2. DNS CACHE                                               │
│     Control: DNS TTL records                                │
│     What: Domain → IP resolution                            │
│     TTL: 60s-3600s (trade-off: fast failover vs fewer DNS   │
│          queries)                                           │
│     Layers: Browser → OS → ISP → Recursive resolver         │
├─────────────────────────────────────────────────────────────┤
│  3. CDN EDGE CACHE (CloudFront, Cloudflare, Akamai)         │
│     Control: Cache-Control headers, CDN rules               │
│     What: Static assets, cacheable API responses, images     │
│     TTL: minutes to days                                    │
│     PoPs: 200-300 global locations, <50ms to most users      │
│                                                             │
│     Advanced: Edge compute (Cloudflare Workers, Lambda@Edge) │
│     → Run logic at edge without hitting origin               │
├─────────────────────────────────────────────────────────────┤
│  4. LOAD BALANCER / API GATEWAY CACHE                       │
│     Control: Gateway configuration (Kong, AWS API Gateway)   │
│     What: Frequently requested API responses                 │
│     TTL: seconds to minutes                                 │
│     Benefit: Reduces load on downstream services             │
│                                                             │
│     AWS API Gateway: 300-second max TTL, key by path+params │
├─────────────────────────────────────────────────────────────┤
│  5. APPLICATION IN-PROCESS CACHE (Node-Cache, Caffeine)      │
│     Control: Application code                               │
│     What: Hot data, computed results, config                 │
│     TTL: seconds (to avoid cross-instance staleness)         │
│     Size: MBs (constrained by process memory)                │
│                                                             │
│     ⚠️ Per-instance: 10 servers = 10 separate caches         │
├─────────────────────────────────────────────────────────────┤
│  6. DISTRIBUTED CACHE (Redis, Memcached)                     │
│     Control: Application code + TTL                         │
│     What: Sessions, computed results, serialized objects      │
│     TTL: minutes to hours                                   │
│     Size: GBs to TBs (cluster mode)                          │
│                                                             │
│     Shared across all app instances → single source of truth │
├─────────────────────────────────────────────────────────────┤
│  7. DATABASE QUERY CACHE                                     │
│     Control: Database configuration                         │
│     What: Repeated identical queries                         │
│     Note: MySQL had query cache (deprecated in 8.0)          │
│     Better: Materialized views (PostgreSQL) for precomputed  │
│             aggregations                                     │
├─────────────────────────────────────────────────────────────┤
│  8. DATABASE BUFFER POOL / OS PAGE CACHE                     │
│     Control: Database/OS configuration                      │
│     What: Hot data pages kept in RAM                         │
│     Size: Usually 60-80% of server RAM                       │
│     Effect: Frequently accessed rows never hit disk          │
└─────────────────────────────────────────────────────────────┘
```

### Designing Cache Strategy by Content Type

```
CONTENT TYPE         CACHE LAYERS              TTL
─────────────────────────────────────────────────────────
Static assets        Browser + CDN             1 year (hash-versioned)
(JS, CSS, images)

API: public data     CDN + Gateway + Redis     5-60 min
(product listings)

API: personalized    Redis only (no CDN!)      1-5 min
(user feed, recs)

API: real-time       None or very short        0-5 sec
(stock prices)

Session data         Redis only                30 min
(auth tokens)

Config/feature flags In-process + Redis        10-60 sec
```

### Cache Headers Decision Tree

```
Is the response the same for all users?
  YES → Cache-Control: public
    Is it a static asset with hash in filename?
      YES → max-age=31536000 (1 year)
      NO  → max-age=300, s-maxage=3600 (5min browser, 1hr CDN)
  NO  → Cache-Control: private
    Should it be cached at all?
      YES → max-age=60 (1 min browser only)
      NO  → no-store (never cache, e.g., banking)
```

---

## 4. Real Systems

| Company | Cache-at-Every-Layer Strategy |
|---------|------------------------------|
| **Shopify** | Varnish (reverse proxy cache) → Rails app cache → Redis → MySQL. 80%+ requests served from Varnish without touching Ruby. |
| **Wikipedia** | Varnish CDN (90%+ hit rate) → Memcached → MariaDB. Only 10% of requests reach the database. |
| **Cloudflare** | Edge cache + Argo Smart Routing → origin shield → origin server. Cuts origin traffic by 60-90%. |
| **Amazon** | CloudFront (static) → ElastiCache Redis (sessions, carts) → DynamoDB → Aurora. Different TTLs per content type. |

---

## 5. Practical Code

```javascript
const express = require('express');
const NodeCache = require('node-cache');
const Redis = require('ioredis');

const app = express();
const localCache = new NodeCache({ stdTTL: 15 });  // L1: 15 sec
const redis = new Redis();                           // L2: shared

// Layer 1: HTTP Cache Headers (Browser + CDN)
app.get('/api/products', async (req, res) => {
  // Public data → cacheable by browser and CDN
  res.set('Cache-Control', 'public, max-age=60, s-maxage=300');
  res.set('Vary', 'Accept-Encoding');

  const products = await getProducts();
  res.json(products);
});

app.get('/api/user/feed', async (req, res) => {
  // Private data → only browser cache, not CDN
  res.set('Cache-Control', 'private, max-age=30');

  const feed = await getUserFeed(req.userId);
  res.json(feed);
});

// Layer 2 + 3: Application cache + Redis cache
async function getProducts() {
  const key = 'products:all';

  // L1: In-process (15 sec TTL)
  const l1 = localCache.get(key);
  if (l1) return l1;

  // L2: Redis (5 min TTL)
  const l2 = await redis.get(key);
  if (l2) {
    const parsed = JSON.parse(l2);
    localCache.set(key, parsed);
    return parsed;
  }

  // L3: Database
  const products = await db.query('SELECT * FROM products WHERE active = true');
  localCache.set(key, products);
  await redis.setex(key, 300, JSON.stringify(products));
  return products;
}

// Static assets with immutable caching (1 year + hash)
app.use('/static', express.static('public', {
  maxAge: '365d',
  immutable: true,     // Tell browser: this file will NEVER change
  etag: false,         // Not needed with immutable + hash in filename
  lastModified: false,
}));

// CDN purge on deploy (pseudo-code)
async function onDeploy() {
  await cloudfront.createInvalidation({
    DistributionId: 'E12345',
    InvalidationBatch: {
      Paths: { Quantity: 1, Items: ['/api/products*'] },
      CallerReference: Date.now().toString(),
    },
  });
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Setting `Cache-Control: no-cache` thinking it means "don't cache" | `no-cache` means "validate before using" | Use `no-store` to prevent all caching |
| Caching personalized data in CDN | Other users see someone else's data! | Set `Cache-Control: private` for user-specific responses |
| Missing `Vary` header | CDN serves gzipped to a non-gzip client | Always `Vary: Accept-Encoding` for compressed responses |
| No cache for API Gateway | Every request hits backend services | Even 5-second API Gateway cache dramatically reduces load |
| Static files without hash in filename | Deploy new version → users see old cached files | Use content hash: `app.3f2a1b.js` with max-age=1year |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  8 cache layers: browser → DNS → CDN → gateway →       │
│    in-process → distributed → DB query → buffer pool   │
│  Public data: Cache-Control: public (CDN-safe)          │
│  Private data: Cache-Control: private (no CDN)          │
│  Static: max-age=1year + hash in filename + immutable   │
│  Use s-maxage for CDN-specific TTL (separate from user) │
│  Every additional cache layer compounds hit rate         │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. What's the difference between `Cache-Control: no-cache` and `Cache-Control: no-store`? When would you use each?

2. Your API returns user-specific recommendations. A user reports seeing another user's recommendations. What went wrong? How do you fix it?

3. Design the complete cache strategy (all layers) for an e-commerce product page with: product info, user reviews, price, stock count, and personalized "recommended for you" section.

4. You deploy a new version of your frontend. Users are still seeing the old version. Diagnose and fix.

---

## 9. Answer Key

1. **`no-cache`**: browser CAN cache it but MUST validate with server (via ETag/If-Modified-Since) before using. Saves bandwidth if still fresh. **`no-store`**: browser MUST NOT store the response at all — gone after use. Use `no-store` for sensitive data (banking, PII). Use `no-cache` for data that changes often but you want conditional (304) benefits.

2. **Root cause**: the response was cached in CDN (public cache) without `Cache-Control: private`. CDN served User A's personalized response to User B. **Fix**: Set `Cache-Control: private, no-store` for personalized endpoints. Add `Vary: Cookie` or `Vary: Authorization` if partial CDN caching is needed. Audit all endpoints returning user-specific data.

3. **Product page strategy**: Product info (CDN: 5min, Redis: 30min — changes rarely). Reviews (Redis: 5min — new reviews added frequently). Price (Redis: 1min — can change during sales). Stock count (No cache or 5-second TTL with event-driven invalidation — staleness causes overselling). "Recommended for you" (Redis only, private, 5min — personalized, never in CDN). Static images (CDN: 1 year with hash filenames).

4. **Diagnosis flow**: (a) Are files hash-named? If not, old `app.js` is still cached → fix: add content hash to filenames. (b) If hash-named, is the HTML referencing old hashes? → CDN is caching `index.html` → fix: set `index.html` to `no-cache` (always validate). (c) Service Worker caching old files? → Fix: update SW version, trigger `skipWaiting`. (d) Browser cache? → Fix: hard refresh (Ctrl+Shift+R). Prevention: always use `no-cache` for HTML entry points + content hashing for all other assets.
