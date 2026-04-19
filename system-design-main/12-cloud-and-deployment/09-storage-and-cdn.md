# 📦 S3 & CloudFront

---

## 1. Simple Explanation (Beginner Level)

**S3 (Simple Storage Service)** is unlimited file storage in the cloud — images, videos, backups, logs, anything. Files are called "objects" and live in "buckets."

**CloudFront** is AWS's CDN — it caches your S3 files (and API responses) at 400+ edge locations worldwide so users get content from the nearest location.

```
Without CloudFront:
  User (Mumbai) ──→ S3 (us-east-1, Virginia) = 200ms

With CloudFront:
  User (Mumbai) ──→ CloudFront Edge (Mumbai) = 10ms
                    (cached copy of S3 file)
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **S3 Bucket** | Warehouse — unlimited storage, organized by racks (prefixes) |
| **S3 Object** | A box in the warehouse — has a label (key) and contents (data) |
| **CloudFront** | Local shops stocking popular warehouse items in every city |
| **Origin** | The main warehouse that CloudFront shops restock from |
| **Cache Invalidation** | Recalling old products from all shops and sending new ones |

---

## 3. Technical Working (Step-by-Step)

### S3 Storage Classes

```
┌───────────────────────────────────────────────────────────┐
│                S3 STORAGE CLASSES                          │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  S3 Standard              $0.023/GB     Frequently used   │
│  ├── 99.99% availability                                  │
│  └── 11 nines durability (99.999999999%)                  │
│                                                           │
│  S3 Intelligent-Tiering   $0.023/GB     Auto-moves tiers  │
│  └── Monitors access patterns, moves automatically        │
│                                                           │
│  S3 Standard-IA           $0.0125/GB    Infrequent access │
│  └── Lower storage cost, higher retrieval cost            │
│                                                           │
│  S3 Glacier Instant       $0.004/GB     Archive (ms)      │
│  S3 Glacier Flexible      $0.0036/GB    Archive (min-hrs) │
│  S3 Glacier Deep Archive  $0.00099/GB   Archive (12 hrs)  │
│                                                           │
│  Lifecycle Policy:                                        │
│  Day 0 ──→ Standard                                       │
│  Day 30 ──→ Standard-IA                                   │
│  Day 90 ──→ Glacier Flexible                              │
│  Day 365 ──→ Glacier Deep Archive                         │
│  Day 730 ──→ Delete                                       │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### S3 Architecture

```
┌──────────────────────────────────────────────────────┐
│                S3 INTERNALS                           │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Bucket: my-app-uploads                              │
│  │                                                   │
│  ├── users/                                          │
│  │   ├── user_123/avatar.jpg  (object)               │
│  │   └── user_456/avatar.png                         │
│  │                                                   │
│  ├── products/                                       │
│  │   ├── prod_001/main.jpg                           │
│  │   ├── prod_001/thumb.jpg                          │
│  │   └── prod_002/main.jpg                           │
│  │                                                   │
│  └── backups/                                        │
│      ├── 2024-01-01/db-dump.sql.gz                   │
│      └── 2024-01-02/db-dump.sql.gz                   │
│                                                      │
│  Key = "users/user_123/avatar.jpg"                   │
│  Value = binary file data                            │
│  Metadata = Content-Type, Cache-Control, custom      │
│                                                      │
│  S3 is NOT a filesystem (no folders, just prefixes)  │
│  "users/" is a prefix, not a directory               │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### CloudFront Architecture

```
┌──────────────────────────────────────────────────────────┐
│              CLOUDFRONT FLOW                              │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  User (India)                                            │
│    │                                                     │
│    ▼                                                     │
│  DNS (Route 53) ──→ Nearest Edge Location                │
│                         │                                │
│                    Cache Hit?                             │
│                    ┌────┴────┐                            │
│                   YES       NO                           │
│                    │         │                            │
│               Return      Fetch from Origin              │
│               cached      (S3/ALB/Custom)                │
│               content         │                          │
│                          Cache response                   │
│                          Return to user                   │
│                                                          │
│  Edge Locations: 400+ worldwide                          │
│  Regional Edge Caches: 13 (bigger cache, between         │
│                         edge and origin)                  │
│                                                          │
│  Cache Key: URL + headers + query strings (configurable) │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Pre-Signed URLs (Secure Direct Upload)

```
Browser Direct Upload to S3:

1. Browser ──→ Your API: "I want to upload avatar.jpg"
2. Your API ──→ Generate Pre-Signed URL (valid 5 min)
3. Your API ──→ Browser: "Upload to this S3 URL"
4. Browser ──→ S3: PUT file directly (no proxy through your server)
5. S3 ──→ Lambda trigger: resize, validate

Benefits:
- File never touches your server (saves bandwidth + CPU)
- Pre-signed URL expires (secure)
- S3 handles multipart upload for large files
```

---

## 4. Where Used in Real Systems?

| Company | S3 / CloudFront Usage |
|---|---|
| **Netflix** | S3 for video master files, CloudFront for streaming delivery |
| **Dropbox** | Started on S3, later built custom storage (Magic Pocket) |
| **Airbnb** | S3 for listing photos, CloudFront for global delivery |
| **Slack** | S3 for file uploads, snippets, message attachments |
| **Instagram** | S3 for photo storage (billions of images) |

---

## 5. Practical Example

### S3 Operations
```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3({ region: 'ap-south-1' });

const BUCKET = 'myapp-uploads';

// Upload file
async function uploadFile(key, buffer, contentType) {
  await s3.putObject({
    Bucket: BUCKET,
    Key: key,
    Body: buffer,
    ContentType: contentType,
    CacheControl: 'public, max-age=31536000', // 1 year cache
    Metadata: { 'uploaded-by': 'api-server' },
  }).promise();
  
  return `https://${BUCKET}.s3.ap-south-1.amazonaws.com/${key}`;
}

// Generate pre-signed upload URL
async function getUploadUrl(key, contentType) {
  const url = await s3.getSignedUrlPromise('putObject', {
    Bucket: BUCKET,
    Key: key,
    ContentType: contentType,
    Expires: 300, // 5 minutes
  });
  
  return url;
}

// Generate pre-signed download URL (for private files)
async function getDownloadUrl(key) {
  return s3.getSignedUrlPromise('getObject', {
    Bucket: BUCKET,
    Key: key,
    Expires: 3600, // 1 hour
  });
}

// List objects with prefix
async function listFiles(prefix) {
  const result = await s3.listObjectsV2({
    Bucket: BUCKET,
    Prefix: prefix,
    MaxKeys: 100,
  }).promise();
  
  return result.Contents.map(obj => ({
    key: obj.Key,
    size: obj.Size,
    lastModified: obj.LastModified,
  }));
}
```

### Pre-Signed Upload API
```javascript
const express = require('express');
const app = express();

// Client requests upload URL
app.post('/api/upload-url', async (req, res) => {
  const { fileName, fileType } = req.body;
  const key = `users/${req.user.id}/${Date.now()}-${fileName}`;
  
  const uploadUrl = await s3.getSignedUrlPromise('putObject', {
    Bucket: BUCKET,
    Key: key,
    ContentType: fileType,
    Expires: 300,
    Conditions: [
      ['content-length-range', 0, 10 * 1024 * 1024], // Max 10MB
    ],
  });
  
  // CloudFront URL for accessing the file later
  const cdnUrl = `https://cdn.myapp.com/${key}`;
  
  res.json({ uploadUrl, cdnUrl, key });
});

// Client-side upload (browser)
/*
const { uploadUrl } = await fetch('/api/upload-url', {
  method: 'POST',
  body: JSON.stringify({ fileName: 'photo.jpg', fileType: 'image/jpeg' }),
}).then(r => r.json());

await fetch(uploadUrl, {
  method: 'PUT',
  body: file,
  headers: { 'Content-Type': file.type },
});
*/
```

### S3 Lifecycle Policy
```json
{
  "Rules": [
    {
      "ID": "archive-old-uploads",
      "Status": "Enabled",
      "Filter": { "Prefix": "uploads/" },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    },
    {
      "ID": "cleanup-temp-files",
      "Status": "Enabled",
      "Filter": { "Prefix": "temp/" },
      "Expiration": {
        "Days": 1
      }
    }
  ]
}
```

### CloudFront Distribution Setup
```javascript
const cloudfront = new AWS.CloudFront();

async function createDistribution() {
  const result = await cloudfront.createDistribution({
    DistributionConfig: {
      CallerReference: Date.now().toString(),
      Origins: {
        Quantity: 2,
        Items: [
          {
            Id: 's3-static',
            DomainName: 'myapp-static.s3.ap-south-1.amazonaws.com',
            S3OriginConfig: {
              OriginAccessIdentity: 'origin-access-identity/cloudfront/EXAMPLE',
            },
          },
          {
            Id: 'alb-api',
            DomainName: 'myapp-alb-123.ap-south-1.elb.amazonaws.com',
            CustomOriginConfig: {
              HTTPPort: 80,
              HTTPSPort: 443,
              OriginProtocolPolicy: 'https-only',
            },
          },
        ],
      },
      DefaultCacheBehavior: {
        TargetOriginId: 's3-static',
        ViewerProtocolPolicy: 'redirect-to-https',
        CachePolicyId: '658327ea-f89d-4fab-a63d-7e88639e58f6', // CachingOptimized
        Compress: true,
        AllowedMethods: { Quantity: 2, Items: ['GET', 'HEAD'] },
      },
      CacheBehaviors: {
        Quantity: 1,
        Items: [
          {
            PathPattern: '/api/*',
            TargetOriginId: 'alb-api',
            ViewerProtocolPolicy: 'https-only',
            CachePolicyId: '4135ea2d-6df8-44a3-9df3-4b5a84be39ad', // CachingDisabled
            AllowedMethods: { Quantity: 7, Items: ['GET', 'HEAD', 'OPTIONS', 'PUT', 'POST', 'PATCH', 'DELETE'] },
          },
        ],
      },
      Enabled: true,
      Comment: 'MyApp CDN',
      PriceClass: 'PriceClass_200', // All edges except South America + Australia
    },
  }).promise();
  
  console.log('CloudFront domain:', result.Distribution.DomainName);
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Making S3 bucket public | Use CloudFront + OAI (Origin Access Identity) to serve files |
| Proxying file uploads through your API server | Use pre-signed URLs for direct browser → S3 upload |
| Not setting Cache-Control headers | Set proper cache headers — CDN won't cache without them |
| Using S3 for frequently changing data | S3 is for static/semi-static content, not a database |
| Not enabling S3 versioning for important data | Enable versioning for accidental delete protection |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│              S3 & CLOUDFRONT                          │
├──────────────────────────────────────────────────────┤
│                                                      │
│  S3: Unlimited object storage                        │
│  ├── 11 nines durability                             │
│  ├── Storage classes (Standard → Glacier)            │
│  ├── Pre-signed URLs for secure access               │
│  ├── Event triggers (Lambda on upload)               │
│  └── Lifecycle policies for cost optimization        │
│                                                      │
│  CloudFront: Global CDN (400+ edge locations)        │
│  ├── Cache S3 files + API responses                  │
│  ├── HTTPS/SSL termination                           │
│  ├── Path-based routing (static → S3, /api → ALB)   │
│  └── Edge functions (CloudFront Functions, Lambda@E) │
│                                                      │
│  Pattern: S3 (origin) → CloudFront (cache) → User   │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **How would you architect image uploads for an app with 1M users?**
2. **S3 has 11 nines durability. What does that actually mean?**
3. **When should you invalidate CloudFront cache vs setting short TTL?**
4. **What is S3 Select and when would you use it over downloading the whole file?**
5. **Design the static asset pipeline for a React app deployed globally.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Architecture: (1) Client requests pre-signed URL from API, (2) Client uploads directly to S3 (bypasses your servers), (3) S3 event triggers Lambda for processing (resize to multiple sizes: thumbnail 100px, medium 400px, large 1200px using Sharp library), (4) Lambda stores resized images back in S3 with proper cache headers (Cache-Control: public, max-age=31536000), (5) CloudFront serves images globally from nearest edge. Additional: use S3 Intelligent-Tiering for cost optimization, enable versioning, set lifecycle policy to archive old images after 90 days.

**2.** 11 nines = 99.999999999% durability. If you store 10,000,000 objects, you can expect to lose 1 object every 10,000 years. S3 achieves this by: automatically replicating data across minimum 3 AZs, checksumming every read/write, continuously verifying integrity. Note: durability ≠ availability. S3 Standard availability is 99.99% (about 53 minutes downtime/year). You can lose access temporarily but your data won't be lost.

**3.** Cache invalidation (explicit): Use when you deploy new app version and need ALL users to see new content immediately. Cost: $0 for first 1,000 paths/month, then $0.005/path. Takes 2-5 minutes to propagate. Short TTL: Use when content changes frequently but slight staleness is OK (e.g., API responses). Set TTL to 60s — users see data at most 60s old. No cost, instant. Best practice: for static assets, use content hashing in filenames (style.abc123.css) + long TTL (1 year) — new filenames automatically bypass cache.

**4.** S3 Select lets you run SQL queries on S3 objects (CSV, JSON, Parquet) without downloading the whole file. Example: 1GB CSV log file, you need rows where status=500. Without S3 Select: download 1GB, parse, filter. With S3 Select: `SELECT * FROM s3object WHERE status = '500'` — S3 filters server-side, returns only matching rows (maybe 1MB). 1000x less data transfer. Use when: (1) Analyzing large log files, (2) Extracting specific columns from Parquet, (3) Simple filtering without a full analytics service. Don't use when: complex JOINs, aggregations — use Athena instead.

**5.** React static asset pipeline: (1) Build: CI/CD pipeline runs `npm run build` → generates /build with hashed filenames (main.a1b2c3.js), (2) Deploy: Upload /build to S3 bucket (sync with --delete), (3) Set headers: JS/CSS files → Cache-Control: public, max-age=31536000 (1 year, safe because hashed names). index.html → Cache-Control: no-cache (always check for new version), (4) CloudFront distribution: origin = S3, default root object = index.html, error page 403/404 → index.html (SPA routing), compress = true (gzip/brotli), (5) Custom domain: Route 53 A record → CloudFront, ACM certificate for HTTPS, (6) Invalidation: After deploy, invalidate /index.html only (other files have new hashes), (7) Edge functions: CloudFront Function to add security headers (CSP, HSTS).

</details>

---

*Next: [06-monitoring-cloudwatch.md](./06-monitoring-cloudwatch.md)*
