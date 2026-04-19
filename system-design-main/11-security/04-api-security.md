# 🛡️ API Security

---

## 1. Simple Explanation

API security protects your application from attacks targeting your endpoints. The OWASP API Security Top 10 covers the most common vulnerabilities — from injection attacks to broken authentication to excessive data exposure.

---

## 2. Real-World Analogy

**Bank teller**: Validates your ID (authentication), checks if you can access this account (authorization), only gives you what you asked for (data minimization), has security cameras (logging), and has a silent alarm for suspicious behavior (anomaly detection).

---

## 3. Technical Deep Dive

### OWASP Top API Vulnerabilities

```
1. BROKEN OBJECT LEVEL AUTHORIZATION (BOLA)
   GET /api/users/123/orders → attacker changes to /api/users/456/orders
   Fix: Always check if requesting user owns the resource

2. BROKEN AUTHENTICATION
   Weak passwords, no MFA, tokens that don't expire
   Fix: Strong auth, rate limit login, short-lived tokens

3. EXCESSIVE DATA EXPOSURE
   API returns full user object including password hash, SSN
   Fix: Return only needed fields, use DTOs/serializers

4. INJECTION (SQL, NoSQL, Command)
   User input: "'; DROP TABLE users;--"
   Fix: Parameterized queries, NEVER string concatenation

5. MASS ASSIGNMENT
   POST /api/users body: {"name": "Bob", "role": "admin"}
   Fix: Whitelist allowed fields, never bind directly

6. RATE LIMITING ABSENT
   Attacker sends 100K requests/sec
   Fix: Rate limiting per IP, per user, per endpoint
```

### Security Headers

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self'
X-XSS-Protection: 0  (CSP is better)
Referrer-Policy: strict-origin-when-cross-origin
```

### Input Validation

```
VALIDATE EVERYTHING:
  ✓ Type checking (string, number, boolean)
  ✓ Length limits (name: max 100 chars)
  ✓ Range checking (age: 0-150)
  ✓ Format validation (email regex, UUID format)
  ✓ Allowlist over denylist (accept known-good, reject everything else)
```

---

## 4. Real Systems

| Company | Approach |
|---------|----------|
| **Stripe** | Idempotency keys on all mutations, extensive input validation, versioned API |
| **GitHub** | Rate limiting (5000 req/hr authenticated), OAuth scopes for fine-grained access |
| **Cloudflare** | WAF (Web Application Firewall), bot detection, DDoS protection at edge |

---

## 5. Practical Code

```javascript
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
const { body, validationResult } = require('express-validator');

// Security headers
app.use(helmet());

// Rate limiting
app.use('/api/', rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }));
app.use('/api/auth/login', rateLimit({ windowMs: 15 * 60 * 1000, max: 5 }));

// Input validation + sanitization
app.post('/api/users',
  body('email').isEmail().normalizeEmail(),
  body('name').isLength({ min: 1, max: 100 }).trim().escape(),
  body('age').isInt({ min: 0, max: 150 }),
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
    // Safe to use req.body now
  }
);

// BOLA prevention: always check ownership
app.get('/api/orders/:id', authenticate, async (req, res) => {
  const order = await db.query('SELECT * FROM orders WHERE id = $1', [req.params.id]);
  if (order.userId !== req.user.id) return res.status(403).json({ error: 'Forbidden' });
  // Return ONLY needed fields (prevent excessive data exposure)
  res.json({ id: order.id, total: order.total, status: order.status });
});

// SQL injection prevention: parameterized queries
const userId = req.params.id;
// BAD:  db.query(`SELECT * FROM users WHERE id = '${userId}'`)
// GOOD: db.query('SELECT * FROM users WHERE id = $1', [userId])
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| String concatenation in SQL | SQL injection → full database compromise | Parameterized queries / prepared statements always |
| No rate limiting on auth endpoints | Brute force attack on passwords | 5 attempts per 15 minutes on login |
| Returning full DB objects | Leaks sensitive fields (password hash, SSN) | Use DTOs, return only necessary fields |
| CORS: `Access-Control-Allow-Origin: *` | Any site can make API calls as the user | Whitelist specific allowed origins |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  BOLA: always verify resource ownership                 │
│  Injection: parameterized queries, never concatenate    │
│  Rate limit: per IP, per user, stricter on auth         │
│  Security headers: helmet.js handles the basics         │
│  Input validation: type, length, format on ALL inputs   │
│  Data minimization: return only needed fields           │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. What is BOLA and why is it the #1 API vulnerability? Give an example and how to prevent it.
2. Why is `SELECT * FROM users WHERE id = '${userId}'` dangerous? What's the fix?
3. Your API returns the full user object including `passwordHash` and `ssn`. What vulnerability is this? How do you fix it?

---

## 9. Answer Key

1. **BOLA (Broken Object Level Authorization)**: Attacker changes resource ID in URL (e.g., `/api/users/123/orders` → `/api/users/456/orders`) to access another user's data. #1 because it's extremely common and easy to exploit. **Prevention**: on every endpoint that accesses a resource, verify that `req.user.id` matches the resource owner. Never trust the ID in the URL alone.

2. **SQL injection**: if userId = `"'; DROP TABLE users;--"`, the query becomes `SELECT * FROM users WHERE id = ''; DROP TABLE users;--'` → deletes the entire users table. **Fix**: parameterized queries: `db.query('SELECT * FROM users WHERE id = $1', [userId])` — the database treats userId as a VALUE, not as SQL code.

3. **Excessive Data Exposure (OWASP #3)**: API returns more data than the client needs, including sensitive fields. **Fix**: use a DTO/serializer that explicitly lists returned fields: `{ id, name, email }`. Never return database entities directly. Also: remove sensitive fields at the ORM/query level with `.select('id', 'name', 'email')`.
