# 🌐 Edge Computing Fundamentals

---

## 1. Simple Explanation

Edge computing moves computation **closer to where data is generated** — devices, cell towers, regional PoPs — instead of sending everything to a centralized cloud. This reduces latency and bandwidth costs.

```
CLOUD MODEL:        EDGE MODEL:
  Device ──────→     Device ──→ Edge Node ──→ Cloud
  (100ms to cloud)   (5ms to edge, only summaries to cloud)
```

---

## 2. Real-World Analogy

**Local library vs central library**: Instead of driving downtown (cloud) for every book, your neighborhood has a small branch library (edge) with popular books. You only go downtown for rare books. The branch handles 80% of queries locally with much less travel time.

---

## 3. Technical Deep Dive

### Edge Computing Tiers

```
TIER 1: On-device edge
  Where: smartphone, IoT sensor, car
  Compute: device CPU/GPU
  Example: Face detection on phone camera (no cloud needed)

TIER 2: Near edge (fog computing)
  Where: cell tower, local gateway, retail store server
  Compute: small servers at the edge location
  Example: Video surveillance ML at the store, not in cloud

TIER 3: Far edge (CDN/PoP)
  Where: CDN edge servers (Cloudflare Workers, Lambda@Edge)
  Compute: regional data centers (100+ global locations)
  Example: A/B testing logic at CDN edge, personalization

TIER 4: Cloud
  Where: centralized data center (AWS us-east-1)
  Compute: unlimited scale
  Example: ML model training, heavy batch processing
```

### Why Edge?

```
1. LATENCY:
   Cloud round-trip: 50-200ms
   Edge round-trip: 1-10ms
   Critical for: gaming, AR/VR, autonomous vehicles

2. BANDWIDTH:
   Security camera: 1GB/hour of video
   1000 cameras → 1TB/hour to cloud = massive bandwidth cost
   Edge: process locally, send only alerts/summaries

3. PRIVACY:
   Process sensitive data locally, never send to cloud
   GDPR: data stays in the user's country

4. RELIABILITY:
   Works even when cloud/internet is down
   Critical for: factory floors, remote locations, medical devices
```

### Edge + Cloud Hybrid Pattern

```
Common pattern: edge for inference, cloud for training

  Cloud:
    Train ML model (big data, GPUs)
    Push model to edge nodes

  Edge:
    Run inference locally (real-time, low latency)
    Collect new data
    Periodically sync data back to cloud for retraining
  
  Example: self-driving car
    Cloud: train on millions of miles of driving data
    Car (edge): run trained model for real-time decisions
    Can't wait 100ms for cloud response at 60mph!
```

---

## 4. Real Systems

| Company | Edge Use Case |
|---------|--------------|
| **Cloudflare Workers** | Run JavaScript at 300+ edge locations globally |
| **AWS Lambda@Edge** | Execute code at CloudFront CDN edge PoPs |
| **Tesla** | Autonomous driving inference on car's GPU (edge) |
| **Netflix** | Open Connect — cache content at ISP locations (edge CDN) |
| **Apple** | On-device ML (Face ID, Siri) — privacy-first edge computing |

---

## 5. Practical Code

```javascript
// Cloudflare Worker — edge compute example
// Runs at 300+ global PoPs, <5ms latency

addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
  const geo = request.cf; // Cloudflare edge has geolocation data

  // A/B testing at the edge (no round-trip to origin)
  const userId = request.headers.get('x-user-id');
  const variant = hashToVariant(userId, 'experiment-checkout-v2');

  // Geolocation-based routing (at edge, not origin)
  if (geo.country === 'CN') {
    return Response.redirect('https://cn.example.com' + new URL(request.url).pathname);
  }

  // Edge caching with personalization
  const cacheKey = `${request.url}:${variant}`;
  const cached = await caches.default.match(cacheKey);
  if (cached) return cached;

  // Only go to origin if cache miss
  const response = await fetch(request);
  const modified = new Response(response.body, response);
  modified.headers.set('x-experiment-variant', variant);

  // Cache at edge for 60 seconds
  modified.headers.set('Cache-Control', 'public, max-age=60');
  event.waitUntil(caches.default.put(cacheKey, modified.clone()));

  return modified;
}

function hashToVariant(userId, experiment) {
  const hash = simpleHash(userId + experiment);
  return hash % 2 === 0 ? 'control' : 'treatment';
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Edge for everything | Edge has limited compute/storage | Use edge for latency-critical, cloud for heavy compute |
| No fallback when edge fails | Edge node goes down → total failure | Graceful fallback to cloud or alternative edge node |
| Ignoring edge-cloud sync | Edge data diverges from central systems | Eventual consistency with periodic sync to cloud |
| Deploying untested code to all edges | Bad release → global outage | Canary deploy: 1 PoP → 10% → 50% → 100% |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Edge = compute closer to users/data (1-10ms latency)  │
│  Tiers: device → local gateway → CDN PoP → cloud       │
│  Use for: latency, bandwidth savings, privacy, offline  │
│  Pattern: train in cloud, infer at edge                 │
│  Cloudflare Workers: JS at 300+ global edge locations   │
│  Don't put everything at edge — it has limited resources│
│  Always have cloud fallback for edge failures            │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Why can't a self-driving car rely on cloud computing for real-time driving decisions?
2. A retail chain has 5000 stores, each with 20 cameras. Calculate the bandwidth savings of edge vs cloud processing.
3. What is the "train in cloud, infer at edge" pattern? Give 3 examples.

---

## 9. Answer Key

1. **Latency**: At 60mph, a car travels 27 meters in 1 second. A cloud round-trip of 200ms = 5.4 meters of "blind driving." Add network reliability — a dropped connection at highway speed is life-threatening. Edge (on-car GPU) gives <10ms inference time. Also: the car must work in tunnels, rural areas, and dead zones where there's NO connectivity.

2. **Bandwidth savings**: 5000 stores × 20 cameras × 1GB/hour = 100TB/hour to cloud! At $0.09/GB for data transfer = $9,000/HOUR. **Edge processing**: cameras feed to a local edge server, which runs object detection and only sends alerts (text + thumbnail) = 100KB/hour per camera. Total: 10GB/hour vs 100TB/hour = **10,000x reduction**.

3. **Train/infer pattern**: (a) **Siri/Google Assistant**: train speech recognition model on cloud GPUs with petabytes of voice data → deploy model to phone → inference runs on-device for up to 10ms response. (b) **Tesla Autopilot**: train vision model in cloud on millions of driving clips → push to car → car runs inference on FSD chip. (c) **Spam filter**: train classification model on cloud with labeled email data → push to email server → classify each incoming email at the edge in real-time.
