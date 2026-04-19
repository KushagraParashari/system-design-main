# 🔄 API Versioning & Evolution

---

## 1. Simple Explanation

APIs evolve. You'll need to add fields, remove endpoints, and change behavior. The challenge: **you can't break existing clients** while improving the API. API versioning is how you manage change without breaking things.

```
The Golden Rule: NEVER break existing clients.
  ├── Adding an optional field? → Safe (non-breaking)
  ├── Removing a required field? → BREAKING
  ├── Changing response format? → BREAKING
  └── New endpoint? → Safe (non-breaking)
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| API version | Edition of a textbook — students using v3 shouldn't suddenly receive v4 content |
| Deprecation | Publisher announces: "v3 will go out of print in 12 months" |
| Breaking change | Renumbering all chapters — every study guide becomes wrong |
| Non-breaking change | Adding an appendix — existing references still work |

---

## 3. Technical Deep Dive

### Versioning Strategies

```
┌──────────────────────────────────────────────────────────┐
│              API VERSIONING STRATEGIES                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. URI PATH (Most Common)                                │
│     GET /api/v1/users                                    │
│     GET /api/v2/users                                    │
│     ✅ Simple, visible, easy to route                     │
│     ❌ Creates "new" URLs for same resource               │
│     Used by: Stripe, Twitter, Google                      │
│                                                          │
│  2. QUERY PARAMETER                                       │
│     GET /api/users?version=2                              │
│     ✅ Single URL, optional versioning                    │
│     ❌ Easy to forget, caching complications              │
│     Used by: AWS, Google (some APIs)                      │
│                                                          │
│  3. HEADER-BASED                                          │
│     GET /api/users                                       │
│     Accept: application/vnd.myapp.v2+json                │
│     ✅ Clean URLs, content negotiation                    │
│     ❌ Not visible in browser, harder to test             │
│     Used by: GitHub (recommended approach)                │
│                                                          │
│  RECOMMENDATION: URI path versioning (v1, v2)             │
│  It's the most practical for 95% of APIs.                │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Breaking vs Non-Breaking Changes

```
NON-BREAKING (safe to deploy anytime):
  ✅ Adding a new optional field to response
  ✅ Adding a new optional query parameter
  ✅ Adding a new endpoint
  ✅ Adding new enum values (if client handles unknown gracefully)
  ✅ Increasing rate limits
  ✅ Relaxing validation (accepting input that was previously rejected)

BREAKING (requires new version):
  ❌ Removing a field from response
  ❌ Renaming a field
  ❌ Changing field type (string → number)
  ❌ Making an optional field required
  ❌ Changing URL structure
  ❌ Changing error response format
  ❌ Changing authentication mechanism
  ❌ Tightening validation (rejecting previously accepted input)
  ❌ Changing default behavior
```

### Deprecation Strategy

```
TIMELINE:
  1. Announce deprecation (18-24 months before removal)
     → Add Deprecation and Sunset headers
     → Update docs with migration guide
     
  2. Add warnings (12 months before)
     → Log which clients still use old version
     → Return Warning header in responses
     
  3. Reduce support (6 months before)
     → Stop fixing bugs in old version
     → Rate limit old version more aggressively
     
  4. Sunset (removal)
     → Return 410 Gone with migration docs link

HEADERS:
  HTTP/1.1 200 OK
  Deprecation: true
  Sunset: Sat, 01 Jan 2026 00:00:00 GMT
  Link: <https://api.myapp.com/docs/migration/v1-to-v2>; rel="successor-version"
  Warning: 299 - "API v1 is deprecated. Migrate to v2 by Jan 2026."
```

---

## 4. Where Used in Real Systems?

| Company | Versioning Strategy |
|---|---|
| **Stripe** | URI path (`/v1/`), rarely creates v2 — uses additive changes. When breaking needed, new resource names |
| **GitHub** | Header-based (Accept header), but also supports `/v3/` path |
| **Google** | URI path, strict deprecation policy (1 year minimum) |
| **Twilio** | Date-based versioning: `/2010-04-01/Accounts/` |

---

## 5. Practical Example

```javascript
const express = require('express');
const app = express();

// Version routing middleware
const v1Router = express.Router();
const v2Router = express.Router();

// V1: Original response format
v1Router.get('/users/:id', async (req, res) => {
  const user = await getUser(req.params.id);
  res.json({
    id: user.id,
    name: user.name,
    email: user.email,         // Flat structure
  });
});

// V2: Enhanced response (added avatar, nested address)
v2Router.get('/users/:id', async (req, res) => {
  const user = await getUser(req.params.id);
  res.json({
    id: user.id,
    name: user.name,
    email: user.email,
    avatar_url: user.avatar,   // New field
    address: {                 // Restructured (breaking!)
      street: user.street,
      city: user.city,
    },
  });
});

// V1 gets deprecation headers
v1Router.use((req, res, next) => {
  res.set('Deprecation', 'true');
  res.set('Sunset', 'Sat, 01 Jan 2026 00:00:00 GMT');
  res.set('Warning', '299 - "API v1 deprecated. Migrate to v2."');
  next();
});

app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Removing response fields without versioning | New version + deprecation period for old |
| Too many versions (v1, v2, v3... v12) | Use additive non-breaking changes. Version only on breaking changes |
| No migration guide | Every version bump needs clear documentation on what changed and how to migrate |
| No sunset timeline | Announce deprecation with specific date, give 12-24 months |
| Versioning every microservice independently | Version the public API. Internal services use contracts/schemas |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Best default: URI path versioning (/api/v1/)    │
│  Prefer additive/non-breaking changes            │
│  Version only when breaking changes required     │
│  Deprecation: 18-24 month sunset window          │
│  Always provide migration guides                 │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **You need to rename `userName` to `display_name` in your API response. How do you handle this without breaking clients?**
2. **Stripe has been on `/v1/` since 2011. How do they evolve without bumping to v2?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Return BOTH fields during transition: `{ userName: "Alice", display_name: "Alice" }`. Mark `userName` as deprecated in docs. After deprecation period, remove `userName` in the next major version. Or better — never rename. Add `display_name` and keep `userName` forever.

**2.** Stripe uses additive changes: add new fields, new endpoints, new resource types. When behavior must change, they use "API version dates" — each request specifies a version date, and Stripe transforms responses to match that version internally. This means the `/v1/` path stays forever, but each account pins to a specific version date.

</details>

---

*Next: [03-grpc-and-protobuf.md](./03-grpc-and-protobuf.md)*
