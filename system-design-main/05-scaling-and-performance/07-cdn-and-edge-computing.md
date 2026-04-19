# 🌍 CDN & Edge Computing

---

## 1. Simple Explanation

A CDN (Content Delivery Network) caches your content at servers distributed globally, so users get data from a nearby edge location instead of your distant origin server. This reduces latency, offloads traffic from your servers, and improves availability.

```
Without CDN:
  User in Tokyo → Origin server in Virginia (200ms RTT) 💀

With CDN:
  User in Tokyo → CDN edge in Tokyo (5ms RTT) ✅
  CDN cache miss? → Edge fetches from origin, caches for next request
```

---

## 3. Technical Deep Dive

### CDN Architecture

```
┌────────────────────────────────────────────────────────────┐
│  User in London → CDN Edge (London) ──cache hit?──→ Respond│
│                                      │                     │
│                                      └── cache miss        │
│                                          │                 │
│                                          ▼                 │
│                          CDN Edge fetches from → Origin     │
│                          Caches response, serves user       │
│                          Future London requests → cached ✅  │
└────────────────────────────────────────────────────────────┘

WHAT CDNs CACHE:
  ├── Static assets (JS, CSS, images, fonts, videos)
  ├── API responses (with proper Cache-Control headers)
  ├── HTML pages (if static or semi-static)
  └── DNS resolution (CDN also acts as DNS resolver)

PUSH vs PULL CDN:
  Push: You upload content to CDN proactively
  Pull: CDN fetches from origin on first request, then caches
  Most CDNs: Pull (simpler, no manual upload needed)
```

### Cache-Control Headers

```
Cache-Control: public, max-age=31536000, immutable
  public:        CDN and browsers can cache
  max-age:       Cache for 1 year (31536000 seconds)
  immutable:     Don't even revalidate (for versioned assets)

Cache-Control: private, no-cache
  private:       Only browser can cache (not CDN)
  no-cache:      Must revalidate with origin before using cached copy

Cache-Control: no-store
  Never cache. Used for sensitive data (bank balances, personal info).

STRATEGY:
  Static assets (main.abc123.js):  max-age=1yr, immutable
  HTML pages:                      no-cache (revalidate every time)
  API responses:                   varies (s-maxage for CDN, max-age for browser)
  User-specific data:              private, no-store
```

### Edge Computing

```
CDN = cache content at the edge
Edge Compute = run CODE at the edge

  Traditional:   User → CDN (static) → Origin (dynamic)
  Edge Compute:  User → Edge (static + dynamic) → Origin (minimal)

Use cases for edge compute:
  ├── A/B testing (decide variant at the edge)
  ├── Authentication/authorization checks
  ├── URL rewrites and redirects
  ├── Personalization (inject user-specific headers)
  ├── Bot detection and blocking
  └── Image transformation (resize on-the-fly)

Products:
  ├── Cloudflare Workers (V8 isolates, 0ms cold start)
  ├── AWS Lambda@Edge / CloudFront Functions
  ├── Vercel Edge Functions
  └── Deno Deploy
```

---

## 4. Where Used?

| Company | CDN/Edge |
|---|---|
| **Netflix** | Open Connect (own CDN) — serves 15% of internet traffic |
| **Cloudflare** | 300+ edge locations, Workers for edge compute |
| **Vercel** | Edge Functions for Next.js (ISR, middleware) |
| **Shopify** | Cloudflare for storefronts, edge caching for product pages |

---

## 6. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  CDN: cache static + dynamic content at the edge │
│  Reduces latency: 200ms → 5ms for cached content │
│  Cache-Control: immutable for versioned assets   │
│  Edge Compute: run code at CDN edge locations    │
│  Cache invalidation: most complex part (use      │
│  versioned filenames to avoid stale content)      │
└──────────────────────────────────────────────────┘
```

---

*You've completed Phase 5! Next: [Phase 6: Caching →](../06-caching-and-cdn/01-caching-strategies.md)*
