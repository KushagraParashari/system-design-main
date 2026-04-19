# 🔗 URL Shortener Design

---

## 1. Simple Explanation (Beginner Level)

**URL Shortener** = A service that converts long URLs into short, shareable links.

```
Input:  https://www.example.com/articles/2024/backend-mastery-system-design-guide?ref=social
Output: https://short.ly/abc123

User clicks short.ly/abc123 → redirected to original long URL
```

Seems simple, but at scale (billions of URLs, millions of clicks/day), the system design is interesting!

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **URL shortener** | Phone book — short name (Keshav) maps to long phone number |
| **Base62 encoding** | Converting a number into a compact code using A-Z, a-z, 0-9 |
| **Hash collision** | Two people named "Keshav" in the phone book — need to differentiate |
| **301 vs 302 redirect** | "He permanently moved to Delhi" vs "He's visiting Delhi temporarily" |
| **Analytics** | Counting how many times someone looked up "Keshav" in the phone book |

---

## 3. Technical Working (Step-by-Step)

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│       URL SHORTENER ARCHITECTURE                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  User: POST /shorten { url: "https://long-url.com/..." } │
│        │                                                 │
│        ▼                                                 │
│  ┌─────────────┐                                        │
│  │ API Gateway  │ Rate limiting, auth                    │
│  │ / LB         │                                        │
│  └──────┬──────┘                                        │
│         │                                                │
│         ▼                                                │
│  ┌──────────────┐     ┌──────────────┐                  │
│  │ URL Service  │────▶│ ID Generator │                  │
│  │ (Stateless)  │     │ (Snowflake/  │                  │
│  │              │     │  Counter)    │                   │
│  └──────┬──────┘     └──────────────┘                   │
│         │                                                │
│    ┌────┴────┐                                          │
│    ▼         ▼                                           │
│  ┌─────┐  ┌──────────┐                                  │
│  │Redis│  │ Database  │                                  │
│  │Cache│  │ (MySQL /  │                                  │
│  │     │  │ DynamoDB) │                                  │
│  └─────┘  └──────────┘                                  │
│                                                          │
│  User: GET /abc123                                       │
│        │                                                 │
│        ▼                                                 │
│  Check Redis cache → DB → 301/302 Redirect               │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Short URL Generation Strategies

```
┌──────────────────────────────────────────────────────────┐
│       APPROACH 1: Base62 Encoding (Counter-based)         │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Characters: A-Z (26) + a-z (26) + 0-9 (10) = 62        │
│  7 chars → 62^7 = 3.5 TRILLION unique URLs               │
│                                                          │
│  Counter: 1 → encode → "0000001"                         │
│  Counter: 100 → encode → "000001C"                       │
│  Counter: 1000000 → encode → "4c92"                      │
│                                                          │
│  ┌─────────┐    ┌──────────┐    ┌──────────┐            │
│  │ Counter │───▶│ Base62   │───▶│ short.ly │            │
│  │ Service │    │ Encode   │    │ /4c92    │             │
│  └─────────┘    └──────────┘    └──────────┘            │
│                                                          │
│  ✅ No collisions (counter always unique)                │
│  ✅ Short URLs                                           │
│  ❌ Predictable (user can guess next URL)                │
│  ❌ Single point of failure if one counter               │
│                                                          │
│  Solution for distributed counters:                      │
│  ┌──────────────────────────────────┐                    │
│  │ Server 1: 1, 3, 5, 7, 9...      │ (odd numbers)     │
│  │ Server 2: 2, 4, 6, 8, 10...     │ (even numbers)    │
│  │ OR: Server 1: 1-1M, Server 2: 1M-2M (range-based)   │
│  └──────────────────────────────────┘                    │
│                                                          │
├──────────────────────────────────────────────────────────┤
│       APPROACH 2: Hash-based (MD5/SHA256)                 │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  MD5("https://long-url.com") → "d41d8cd98f00b204e..."    │
│  Take first 7 chars → "d41d8cd"                          │
│                                                          │
│  ✅ Deterministic (same URL → same short code)           │
│  ❌ Collision possible (birthday problem)                │
│  ❌ Need collision resolution                            │
│                                                          │
│  Collision handling:                                     │
│  1. Check DB for existing short code                     │
│  2. If collision → append counter → rehash               │
│  3. Or use longer hash (8, 9 chars)                      │
│                                                          │
├──────────────────────────────────────────────────────────┤
│       APPROACH 3: Pre-generated Keys (KGS)                │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Offline: generate all possible 7-char Base62 strings    │
│  Store in key_pool table                                 │
│                                                          │
│  ┌────────────────┐     ┌────────────────┐              │
│  │  unused_keys    │    │   used_keys     │              │
│  │  abc1234        │───▶│   abc1234       │              │
│  │  xyz5678        │    │                 │              │
│  │  ...            │    │                 │              │
│  └────────────────┘     └────────────────┘              │
│                                                          │
│  ✅ No collision, no computation at write time           │
│  ✅ O(1) to get next key                                │
│  ❌ Need to pre-generate and store keys                  │
│  ❌ Concurrency: use SELECT FOR UPDATE or batch assign   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Redirect: 301 vs 302

```
┌──────────────────────────────────────────────────────────┐
│       REDIRECT COMPARISON                                 │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  301 Permanent Redirect:                                 │
│  ├── Browser caches the redirect                         │
│  ├── Next time, goes directly to long URL                │
│  ├── Reduces server load                                 │
│  └── ❌ Cannot track click analytics                     │
│                                                          │
│  302 Temporary Redirect:                                 │
│  ├── Browser does NOT cache                              │
│  ├── Every click goes through our server                 │
│  ├── ✅ Can track every click                            │
│  └── Higher server load                                  │
│                                                          │
│  Most URL shorteners use 302 (analytics matter!)         │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Database Schema

```
┌──────────────────────────────────────────────────────────┐
│       DATABASE DESIGN                                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  urls table:                                             │
│  ┌──────────┬──────────────────────────────────────┐     │
│  │ Column   │ Type                                 │     │
│  ├──────────┼──────────────────────────────────────┤     │
│  │ id       │ BIGINT AUTO_INCREMENT (PK)           │     │
│  │ short_code│ VARCHAR(7) UNIQUE INDEX              │    │
│  │ long_url │ VARCHAR(2048)                        │     │
│  │ user_id  │ BIGINT (nullable, for auth users)    │     │
│  │ created  │ DATETIME                             │     │
│  │ expires  │ DATETIME (nullable)                  │     │
│  └──────────┴──────────────────────────────────────┘     │
│                                                          │
│  clicks table (analytics):                               │
│  ┌──────────┬──────────────────────────────────────┐     │
│  │ id       │ BIGINT AUTO_INCREMENT (PK)           │     │
│  │ short_code│ VARCHAR(7) INDEX                     │    │
│  │ ip       │ VARCHAR(45)                          │     │
│  │ user_agent│ VARCHAR(512)                        │     │
│  │ country  │ VARCHAR(2)                           │     │
│  │ clicked  │ DATETIME                             │     │
│  └──────────┴──────────────────────────────────────┘     │
│                                                          │
│  Read:Write = 100:1 (read-heavy)                         │
│  → Cache-friendly, use Redis for hot URLs                │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Service | How It Works |
|---|---|
| **Bit.ly** | Custom domains, analytics dashboard, API, 600M+ links/month |
| **TinyURL** | Simple, no account needed, one of the first shorteners |
| **t.co** (Twitter/X) | Auto-shortens all links in tweets for analytics |
| **goo.gl** (Google, discontinued) | Was integrated with Firebase Dynamic Links |
| **LinkedIn** | Shortens shared article links for tracking |

---

## 5. Practical Example

### Complete URL Shortener (Node.js + Redis)
```javascript
const express = require('express');
const Redis = require('ioredis');
const crypto = require('crypto');
const app = express();
app.use(express.json());

const redis = new Redis();

// ========== BASE62 ENCODING ==========

const BASE62 = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';

function encodeBase62(num) {
  if (num === 0) return BASE62[0];
  let result = '';
  while (num > 0) {
    result = BASE62[num % 62] + result;
    num = Math.floor(num / 62);
  }
  return result;
}

function decodeBase62(str) {
  let num = 0;
  for (const char of str) {
    num = num * 62 + BASE62.indexOf(char);
  }
  return num;
}

// ========== ID GENERATOR (distributed-safe) ==========

class SnowflakeGenerator {
  constructor(machineId = 1) {
    this.machineId = machineId;
    this.sequence = 0;
    this.lastTimestamp = -1;
    this.epoch = 1700000000000; // Custom epoch
  }

  generate() {
    let timestamp = Date.now() - this.epoch;
    
    if (timestamp === this.lastTimestamp) {
      this.sequence = (this.sequence + 1) & 0xFFF; // 12 bits
      if (this.sequence === 0) {
        // Wait for next millisecond
        while (Date.now() - this.epoch <= this.lastTimestamp) {}
        timestamp = Date.now() - this.epoch;
      }
    } else {
      this.sequence = 0;
    }
    
    this.lastTimestamp = timestamp;
    
    // 41 bits timestamp | 10 bits machine | 12 bits sequence
    const id = (BigInt(timestamp) << 22n) | 
               (BigInt(this.machineId) << 12n) | 
               BigInt(this.sequence);
    return Number(id);
  }
}

const idGen = new SnowflakeGenerator(1);

// ========== SHORTEN URL ==========

app.post('/api/shorten', async (req, res) => {
  const { longUrl, customAlias, expiresIn } = req.body;
  
  if (!longUrl) {
    return res.status(400).json({ error: 'longUrl is required' });
  }
  
  // Validate URL
  try { new URL(longUrl); } catch {
    return res.status(400).json({ error: 'Invalid URL' });
  }
  
  let shortCode;
  
  if (customAlias) {
    // Custom alias requested
    const exists = await redis.get(`url:${customAlias}`);
    if (exists) {
      return res.status(409).json({ error: 'Alias already taken' });
    }
    shortCode = customAlias;
  } else {
    // Generate unique short code
    const id = idGen.generate();
    shortCode = encodeBase62(id).slice(0, 7); // 7-char code
  }
  
  // Store mapping
  const urlData = {
    longUrl,
    shortCode,
    createdAt: new Date().toISOString(),
    clicks: 0
  };
  
  // Store in Redis
  await redis.set(`url:${shortCode}`, JSON.stringify(urlData));
  
  // Set expiry if specified
  if (expiresIn) {
    await redis.expire(`url:${shortCode}`, expiresIn); // seconds
  }
  
  // Reverse mapping (for deduplication — optional)
  const urlHash = crypto.createHash('md5').update(longUrl).digest('hex');
  await redis.set(`hash:${urlHash}`, shortCode, 'NX'); // Only set if not exists
  
  res.json({
    shortUrl: `http://short.ly/${shortCode}`,
    shortCode,
    longUrl,
    expiresIn: expiresIn || 'never'
  });
});

// ========== REDIRECT ==========

app.get('/:shortCode', async (req, res) => {
  const { shortCode } = req.params;
  
  // Lookup from cache/DB
  const data = await redis.get(`url:${shortCode}`);
  
  if (!data) {
    return res.status(404).json({ error: 'Short URL not found' });
  }
  
  const urlData = JSON.parse(data);
  
  // Track analytics (async — don't block redirect)
  trackClick(shortCode, req).catch(console.error);
  
  // 302 redirect (temporary — for analytics)
  res.redirect(302, urlData.longUrl);
});

// ========== ANALYTICS ==========

async function trackClick(shortCode, req) {
  const clickData = {
    shortCode,
    ip: req.ip,
    userAgent: req.headers['user-agent'],
    referer: req.headers['referer'] || 'direct',
    timestamp: Date.now()
  };
  
  // Increment click counter
  const data = await redis.get(`url:${shortCode}`);
  if (data) {
    const urlData = JSON.parse(data);
    urlData.clicks = (urlData.clicks || 0) + 1;
    await redis.set(`url:${shortCode}`, JSON.stringify(urlData));
  }
  
  // Store click event (for detailed analytics)
  await redis.lpush(`clicks:${shortCode}`, JSON.stringify(clickData));
  await redis.ltrim(`clicks:${shortCode}`, 0, 999); // Keep last 1000 clicks
  
  // Daily counter (for time-series analytics)
  const today = new Date().toISOString().split('T')[0];
  await redis.hincrby(`stats:${shortCode}`, today, 1);
}

// ========== ANALYTICS API ==========

app.get('/api/stats/:shortCode', async (req, res) => {
  const { shortCode } = req.params;
  
  const data = await redis.get(`url:${shortCode}`);
  if (!data) return res.status(404).json({ error: 'Not found' });
  
  const urlData = JSON.parse(data);
  const dailyStats = await redis.hgetall(`stats:${shortCode}`);
  const recentClicks = await redis.lrange(`clicks:${shortCode}`, 0, 9);
  
  res.json({
    shortCode,
    longUrl: urlData.longUrl,
    totalClicks: urlData.clicks || 0,
    dailyStats,
    recentClicks: recentClicks.map(c => JSON.parse(c))
  });
});

// ========== BULK SHORTEN ==========

app.post('/api/shorten/bulk', async (req, res) => {
  const { urls } = req.body;
  if (!urls || !Array.isArray(urls)) {
    return res.status(400).json({ error: 'urls array required' });
  }
  
  const results = [];
  const pipeline = redis.pipeline();
  
  for (const longUrl of urls) {
    const id = idGen.generate();
    const shortCode = encodeBase62(id).slice(0, 7);
    const urlData = { longUrl, shortCode, createdAt: new Date().toISOString(), clicks: 0 };
    
    pipeline.set(`url:${shortCode}`, JSON.stringify(urlData));
    results.push({ longUrl, shortUrl: `http://short.ly/${shortCode}` });
  }
  
  await pipeline.exec();
  res.json({ results });
});

app.listen(3000, () => console.log('URL Shortener on port 3000'));
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using auto-increment ID directly as short code | Use Base62 encoding of ID (shorter, not sequential) |
| No rate limiting on create API | Rate limit per user/IP (100 URLs/hour) |
| Using 301 redirect when analytics needed | Use 302 redirect (browser won't cache, all clicks tracked) |
| No URL validation | Validate URL format and check for malicious URLs |
| Storing analytics synchronously | Track clicks async (don't block the redirect) |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       URL SHORTENER DESIGN                                │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Core Flow:                                              │
│  POST /shorten → generate ID → Base62 → store mapping    │
│  GET /:code → lookup → 302 redirect → track click        │
│                                                          │
│  Key Generation:                                         │
│  ├── Base62 counter (no collision, predictable)          │
│  ├── Hash + collision check (deterministic)              │
│  └── Pre-generated keys (fast, no computation)           │
│                                                          │
│  Scale Numbers (7 chars, Base62):                        │
│  62^7 = 3.5 TRILLION unique URLs                         │
│                                                          │
│  Read:Write ≈ 100:1 → Cache-heavy (Redis)                │
│  302 redirect for analytics tracking                     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Calculate: how many URLs can a 6-character Base62 short code support?**
2. **Why is 302 redirect preferred over 301 for URL shorteners?**
3. **How would you handle 10,000 URL creation requests per second?**
4. **Design the analytics pipeline for tracking clicks at scale.**
5. **How do you prevent abuse (malicious URLs, spam)?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** 6-character Base62: 62^6 = 56,800,235,584 ≈ 56.8 billion unique URLs. At 1000 new URLs/second → 56.8B / 1000 = 56.8 million seconds ≈ 1.8 years before exhaustion. For long-term, 7 characters: 62^7 = 3.52 trillion → enough for ~111 years at 1000/sec. Most shorteners use 7 chars. If you want shorter codes (6 chars), you can recycle expired URLs.

**2.** 301 (Permanent) → browser caches the redirect locally. Next time user clicks the same short URL, browser goes directly to long URL without hitting our server. Consequence: we lose all subsequent click analytics. 302 (Temporary) → browser does NOT cache. Every click goes through our server. We can: count total clicks, track geographic distribution, measure click-through rates over time, A/B test destinations. Since analytics is a core feature of URL shorteners (Bit.ly's entire business model), 302 is preferred. Trade-off: higher server load, but analytics revenue > server cost.

**3.** 10K URL creations/sec: (1) ID generation: Snowflake IDs — each server generates IDs independently using machine_id + timestamp + sequence. No coordination needed. (2) Database: Write to Redis first (fast), async persist to MySQL/DynamoDB. Redis pipeline: batch multiple writes. (3) Horizontal scaling: 10 stateless API servers behind load balancer. Each handles 1K/sec. (4) Rate limiting: Per-user rate limit (100/hour for free, 10K/hour for paid). Token bucket with Redis. (5) Pre-generation: KGS (Key Generation Service) pre-generates batches of 10K keys. Each server grabs a batch, uses locally. No DB lookup during URL creation. (6) Deduplication: Hash the long URL → check if short code already exists. Return existing code to avoid duplicates.

**4.** Click analytics at scale (100M clicks/day): (1) Ingestion: clicks → Kafka topic (async, don't block redirect). Each click event: {shortCode, timestamp, ip, userAgent, referer, country}. (2) Real-time: Kafka → Flink/Spark Streaming → aggregation (clicks per minute per URL). Store in Redis sorted sets for real-time dashboard. (3) Batch: Kafka → S3 (raw events) → daily Spark job → aggregate by URL, country, device, time. Store in ClickHouse/BigQuery for historical analytics. (4) Dashboard API: /api/stats/:code → Redis for real-time, ClickHouse for historical. Pre-compute top URLs, trending URLs. (5) Privacy: Hash IPs, comply with GDPR, don't store PII. Aggregate data after 30 days.

**5.** Preventing abuse: (1) URL validation: check URL format, resolve DNS (does domain exist?), follow redirects (detect redirect chains). (2) Malware detection: check against Google Safe Browsing API, PhishTank database. Block known malicious domains. (3) Rate limiting: per IP (10 URLs/hour for anonymous), per API key (1000/hour). CAPTCHA for suspicious patterns. (4) Content scanning: fetch the destination page, scan for phishing keywords, check SSL certificate validity. (5) Reporting: abuse report API + email. Manual review queue. Auto-disable URLs with multiple reports. (6) Expiration: default TTL (1 year for anonymous URLs), require account for permanent URLs. Cleanup expired URLs to prevent accumulation.

</details>

---

*Next: [07-youtube-netflix-design.md](./07-youtube-netflix-design.md)*
