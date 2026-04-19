# 🌐 REST API Design

---

## 1. Simple Explanation

REST (Representational State Transfer) is the most common API architecture style. It models your system as **resources** (nouns) that clients interact with using standard **HTTP methods** (verbs). A well-designed REST API is intuitive, consistent, and self-documenting.

```
BAD API:   POST /api/getUserById     ← RPC-style, verb in URL
           POST /api/deleteProduct   ← Everything is POST
           GET  /api/getAll          ← Get all... what?

GOOD API:  GET    /api/v1/users/123       ← Get user 123
           DELETE /api/v1/products/456    ← Delete product 456
           GET    /api/v1/orders?status=pending  ← Filter orders
```

---

## 2. Real-World Analogy

REST APIs are like a library system:

| Library | REST API |
|---|---|
| Books, members, loans | **Resources**: /books, /members, /loans |
| Browse catalog | **GET** /books |
| Check out a book | **POST** /loans { bookId, memberId } |
| Return a book | **PATCH** /loans/123 { returned: true } |
| Remove a damaged book | **DELETE** /books/456 |
| Library card number | **Authentication header** |

---

## 3. Technical Deep Dive

### Resource Naming Conventions

```
RULES:
  1. Use nouns, NOT verbs:
     ✅ /users    ❌ /getUsers
     ✅ /orders   ❌ /createOrder

  2. Use plurals:
     ✅ /users/123     ❌ /user/123
     ✅ /products      ❌ /product

  3. Use hierarchy for relationships:
     ✅ /users/123/orders        (orders belonging to user 123)
     ✅ /orders/456/items        (items in order 456)
     ❌ /getUserOrders?userId=123

  4. Use kebab-case:
     ✅ /order-items   ❌ /orderItems   ❌ /order_items

  5. Max 3 levels deep:
     ✅ /users/123/orders/456
     ❌ /users/123/orders/456/items/789/reviews  (too deep — flatten)
     ✅ /order-items/789/reviews  (flatten with direct resource access)
```

### HTTP Methods

```
┌────────┬──────────────────┬──────────────┬──────────────────┐
│ Method │ Purpose          │ Idempotent?  │ Safe?            │
├────────┼──────────────────┼──────────────┼──────────────────┤
│ GET    │ Read resource    │ ✅ Yes       │ ✅ Yes (no side  │
│        │                  │              │    effects)      │
│ POST   │ Create resource  │ ❌ No        │ ❌ No            │
│ PUT    │ Replace resource │ ✅ Yes       │ ❌ No            │
│ PATCH  │ Partial update   │ ❌ Usually no│ ❌ No            │
│ DELETE │ Remove resource  │ ✅ Yes       │ ❌ No            │
└────────┴──────────────────┴──────────────┴──────────────────┘

Idempotent = calling 5 times has same effect as calling once
  PUT /users/123 { name: "Alice" }  ← Always sets name to Alice
  DELETE /users/123                  ← First deletes, rest are no-ops
  POST /orders { ... }              ← Creates NEW order each time!
```

### HTTP Status Codes

```
2xx — SUCCESS:
  200 OK             ← GET, PUT, PATCH success
  201 Created        ← POST success (include Location header!)
  204 No Content     ← DELETE success (nothing to return)

3xx — REDIRECTION:
  301 Moved Permanently  ← Resource URL changed forever
  304 Not Modified       ← Cache is still valid (ETag match)

4xx — CLIENT ERROR:
  400 Bad Request    ← Invalid input (validation errors)
  401 Unauthorized   ← Not authenticated (who are you?)
  403 Forbidden      ← Authenticated but not authorized (you can't do this)
  404 Not Found      ← Resource doesn't exist
  409 Conflict       ← Conflicts with current state (duplicate, version conflict)
  422 Unprocessable  ← Valid syntax but semantic error
  429 Too Many Reqs  ← Rate limited

5xx — SERVER ERROR:
  500 Internal Error ← Unhandled server bug
  502 Bad Gateway    ← Upstream server returned invalid response
  503 Unavailable    ← Server is overloaded or in maintenance
  504 Gateway Timeout← Upstream server timed out
```

### Pagination — Cursor vs Offset

```
OFFSET-BASED (simple but fragile):
  GET /api/posts?page=3&limit=20

  Implementation:  SELECT * FROM posts ORDER BY id LIMIT 20 OFFSET 40
  
  ✅ Simple to implement, easy to jump to page N
  ❌ SLOW on large datasets (DB scans skipped rows)
  ❌ Inconsistent: if new item inserted, pages shift
      Page 1: [1,2,3]  → New item "0" inserted →  
      Page 2: [4,5,6]  → Item 3 appears on page 2 AND was on page 1!

CURSOR-BASED (production-grade):
  GET /api/posts?limit=20&cursor=eyJpZCI6MTAwfQ==

  Response: {
    "data": [...20 posts...],
    "pagination": {
      "next_cursor": "eyJpZCI6MTIwfQ==",   // base64 encoded { id: 120 }
      "has_more": true
    }
  }

  Implementation: SELECT * FROM posts WHERE id > 120 ORDER BY id LIMIT 20
  
  ✅ Consistent even with insertions/deletions
  ✅ Fast (uses index, no OFFSET scan)
  ✅ Works at any scale
  ❌ Can't jump to page N (must paginate sequentially)
  ❌ Slightly more complex implementation

WHICH TO USE:
  Offset: Admin dashboards, small datasets (<10K rows)
  Cursor: User-facing feeds, large datasets, real-time data
```

### Filtering, Sorting, Field Selection

```
FILTERING:
  GET /api/products?category=electronics&min_price=100&max_price=500
  GET /api/orders?status=pending&created_after=2024-01-01

SORTING:
  GET /api/products?sort=price         (ascending by default)
  GET /api/products?sort=-price        (descending = minus prefix)
  GET /api/products?sort=-created_at,name   (multi-field)

FIELD SELECTION (partial response):
  GET /api/users/123?fields=id,name,email
  
  Reduces payload size — especially important for mobile clients.
  Google/Facebook APIs use this extensively.

SEARCH:
  GET /api/products?q=wireless+headphones
  GET /api/products?search=wireless+headphones&category=electronics
```

### Error Response Format

```json
// Consistent error format across ALL endpoints
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address",
        "value": "not-an-email"
      },
      {
        "field": "age",
        "message": "Must be between 18 and 120",
        "value": -5
      }
    ],
    "request_id": "req_abc123xyz",
    "documentation_url": "https://api.myapp.com/docs/errors/VALIDATION_ERROR"
  }
}
```

---

## 4. Where Used in Real Systems?

| Company | API Design Choice |
|---|---|
| **Stripe** | Gold standard REST API — consistent naming, idempotency keys, excellent errors |
| **GitHub** | REST (v3) + GraphQL (v4) — cursor pagination, link headers |
| **Twilio** | REST — resource-oriented, excellent documentation |
| **Twitter** | REST — cursor-based pagination for timelines |
| **Shopify** | REST + GraphQL — field selection, webhook events |

---

## 5. Practical Example

```javascript
const express = require('express');
const app = express();
app.use(express.json());

// ─── Resource: Users ───

// GET /api/v1/users — List with cursor pagination and filtering
app.get('/api/v1/users', async (req, res) => {
  const { limit = 20, cursor, role, search } = req.query;
  const parsedLimit = Math.min(parseInt(limit), 100); // Cap at 100
  
  let query = 'SELECT * FROM users WHERE 1=1';
  const params = [];
  
  if (cursor) {
    const decoded = JSON.parse(Buffer.from(cursor, 'base64').toString());
    query += ` AND id > $${params.push(decoded.id)}`;
  }
  if (role) query += ` AND role = $${params.push(role)}`;
  if (search) query += ` AND name ILIKE $${params.push(`%${search}%`)}`;
  
  query += ` ORDER BY id LIMIT $${params.push(parsedLimit + 1)}`; // +1 to check has_more
  
  const { rows } = await pool.query(query, params);
  const hasMore = rows.length > parsedLimit;
  const data = hasMore ? rows.slice(0, -1) : rows;
  
  res.json({
    data,
    pagination: {
      next_cursor: hasMore 
        ? Buffer.from(JSON.stringify({ id: data[data.length - 1].id })).toString('base64')
        : null,
      has_more: hasMore,
    },
  });
});

// POST /api/v1/users — Create
app.post('/api/v1/users', async (req, res) => {
  const { name, email, role } = req.body;
  
  // Validation
  const errors = [];
  if (!name) errors.push({ field: 'name', message: 'Required' });
  if (!email?.includes('@')) errors.push({ field: 'email', message: 'Invalid email' });
  if (errors.length) {
    return res.status(400).json({ error: { code: 'VALIDATION_ERROR', details: errors } });
  }
  
  try {
    const { rows } = await pool.query(
      'INSERT INTO users (name, email, role) VALUES ($1, $2, $3) RETURNING *',
      [name, email, role || 'user']
    );
    res.status(201)
      .header('Location', `/api/v1/users/${rows[0].id}`)
      .json({ data: rows[0] });
  } catch (err) {
    if (err.code === '23505') { // Unique violation
      return res.status(409).json({ 
        error: { code: 'CONFLICT', message: 'Email already exists' } 
      });
    }
    throw err;
  }
});

// GET /api/v1/users/:id — Read one
app.get('/api/v1/users/:id', async (req, res) => {
  const { rows } = await pool.query('SELECT * FROM users WHERE id = $1', [req.params.id]);
  if (!rows.length) {
    return res.status(404).json({ error: { code: 'NOT_FOUND', message: 'User not found' } });
  }
  res.json({ data: rows[0] });
});

// PATCH /api/v1/users/:id — Partial update
app.patch('/api/v1/users/:id', async (req, res) => {
  const allowed = ['name', 'email', 'role'];
  const updates = Object.entries(req.body).filter(([k]) => allowed.includes(k));
  
  if (!updates.length) {
    return res.status(400).json({ error: { code: 'VALIDATION_ERROR', message: 'No valid fields' } });
  }
  
  const sets = updates.map(([k], i) => `${k} = $${i + 1}`).join(', ');
  const values = updates.map(([, v]) => v);
  values.push(req.params.id);
  
  const { rows } = await pool.query(
    `UPDATE users SET ${sets}, updated_at = NOW() WHERE id = $${values.length} RETURNING *`,
    values
  );
  
  if (!rows.length) return res.status(404).json({ error: { code: 'NOT_FOUND' } });
  res.json({ data: rows[0] });
});

// DELETE /api/v1/users/:id
app.delete('/api/v1/users/:id', async (req, res) => {
  const { rowCount } = await pool.query('DELETE FROM users WHERE id = $1', [req.params.id]);
  if (!rowCount) return res.status(404).json({ error: { code: 'NOT_FOUND' } });
  res.status(204).send();
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| `POST /api/createUser` | `POST /api/v1/users` — use nouns, method implies action |
| Returning 200 for everything | Use proper status codes: 201, 204, 400, 404, 409 |
| Offset pagination on large datasets | Use cursor pagination for feeds, timelines, large lists |
| No error format consistency | Standard error envelope: { error: { code, message, details } } |
| Returning DB errors to client | Map internal errors to client-safe messages |
| No pagination limits | Always cap: `Math.min(requestedLimit, 100)` |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Resources = nouns: /users, /orders, /products   │
│  Methods = verbs: GET, POST, PUT, PATCH, DELETE  │
│  Status codes: 2xx success, 4xx client, 5xx svr  │
│  Pagination: cursor for large, offset for small  │
│  Always: versioning, consistent errors, limits   │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Design the REST API endpoints for a blog platform (posts, comments, tags, users).**
2. **Why is cursor pagination better than offset for a Twitter-like timeline?**
3. **A POST request creates a resource. The client retries due to timeout. Now there are duplicates. How do you prevent this?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Blog platform API:
- `GET/POST /api/v1/posts` — List/create posts
- `GET/PATCH/DELETE /api/v1/posts/:id` — Read/update/delete post
- `GET/POST /api/v1/posts/:id/comments` — Comments on a post
- `DELETE /api/v1/comments/:id` — Delete comment (flat for direct access)
- `GET /api/v1/tags` — List tags
- `GET /api/v1/tags/:slug/posts` — Posts by tag
- `POST /api/v1/posts/:id/publish` — Action (exception: verb for non-CRUD)
- `GET /api/v1/users/:id` — User profile
- `GET /api/v1/users/:id/posts` — User's posts

**2.** Twitter feeds are constantly changing. With offset: if someone tweets while you paginate, all pages shift — you'll see duplicate tweets or miss tweets. With cursor: "give me tweets older than tweet-ID-500" — insertions don't affect results.

**3.** Use idempotency keys (covered in detail in upcoming file). Client sends `Idempotency-Key: uuid-123` header. Server caches: if same key seen → return cached response instead of creating duplicate. This is how Stripe prevents double charges.

</details>

---

*Next: [02-api-versioning-evolution.md](./02-api-versioning-evolution.md)*
