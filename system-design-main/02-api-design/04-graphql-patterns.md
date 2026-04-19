# 📊 GraphQL Patterns

---

## 1. Simple Explanation

GraphQL is a query language for APIs that lets **clients specify exactly what data they need**. Unlike REST where the server dictates the response shape, GraphQL puts the client in control — solving over-fetching and under-fetching problems.

```
REST:  GET /api/users/123         → Returns ALL 20 fields (you needed 3)
       GET /api/users/123/orders  → Second request for orders  
       GET /api/orders/456/items  → Third request for items

GraphQL (single request):
  query {
    user(id: "123") {
      name
      email
      orders(last: 5) {
        total
        items { name, price }
      }
    }
  }
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| REST | Fixed menu — you get a set meal even if you only want the salad |
| GraphQL | À la carte — you order exactly what you want |
| Over-fetching | Full meal when you wanted just soup — wasted food (bandwidth) |
| Under-fetching | Ordering appetizer, then entree, then dessert separately — 3 trips to kitchen |
| Schema | The full menu — everything available to order |

---

## 3. Technical Deep Dive

### When to Use GraphQL vs REST

```
USE GraphQL WHEN:
  ├── Multiple client types need different data shapes (mobile vs web)
  ├── Deeply nested, related data (social graphs, catalogs)
  ├── Rapidly evolving frontend requirements
  ├── You want one endpoint instead of many
  └── Example: Shopify storefront, GitHub API v4, Facebook

USE REST WHEN:
  ├── Simple CRUD with predictable access patterns
  ├── File uploads/downloads
  ├── Public APIs with many consumers (simpler to learn)
  ├── Caching is critical (HTTP caching works naturally)
  └── Example: Stripe payments, Twilio messaging

NEVER USE GraphQL FOR:
  ❌ Simple key-value CRUD (overkill)
  ❌ Service-to-service calls (gRPC is better)
  ❌ File transfer (not designed for binary data)
```

### The N+1 Problem and DataLoader

```
PROBLEM: Fetching a list of users with their orders:

  query { users { name, orders { total } } }

  Naive resolver:
    1 query to fetch 100 users
    100 queries to fetch each user's orders  ← N+1!
    Total: 101 queries 💀

SOLUTION: DataLoader (batching + caching)
    1 query to fetch 100 users
    1 query to batch-fetch all 100 users' orders  ← Batched!
    Total: 2 queries ✅

  DataLoader collects all IDs requested in a single tick,
  then makes ONE batched query.
```

### Query Cost Analysis (Security)

```
PROBLEM: Malicious queries can DoS your server:

  query {
    users(first: 1000) {
      orders(first: 1000) {
        items(first: 1000) {
          reviews(first: 1000) {
            author { ... }
          }
        }
      }
    }
  }
  → 1000 × 1000 × 1000 × 1000 = 1 TRILLION nodes!

PROTECTIONS:
  1. Query depth limiting (max depth: 5-7 levels)
  2. Query complexity scoring (assign cost per field)
  3. Rate limiting by complexity score
  4. Persist queries (allowlist known queries)
  5. Timeout per query
```

---

## 4. Where Used in Real Systems?

| Company | Usage |
|---|---|
| **GitHub** | Public API v4 — replaced REST for client flexibility |
| **Shopify** | Storefront API — mobile + web with different data needs |
| **Facebook** | Created GraphQL — powers News Feed, internal APIs |
| **Airbnb** | Internal APIs with Relay for complex property/booking data |

---

## 5. Practical Example

```javascript
const { ApolloServer, gql } = require('apollo-server');
const DataLoader = require('dataloader');

const typeDefs = gql`
  type User {
    id: ID!
    name: String!
    email: String!
    orders: [Order!]!
  }
  type Order {
    id: ID!
    total: Float!
    items: [Item!]!
  }
  type Item { id: ID!, name: String!, price: Float! }
  
  type Query {
    user(id: ID!): User
    users(limit: Int = 20, cursor: String): UserConnection!
  }
  type UserConnection {
    edges: [User!]!
    pageInfo: PageInfo!
  }
  type PageInfo { hasNextPage: Boolean!, endCursor: String }
`;

// DataLoader to solve N+1
const createLoaders = () => ({
  orders: new DataLoader(async (userIds) => {
    const orders = await db.query(
      'SELECT * FROM orders WHERE user_id = ANY($1)', [userIds]
    );
    // Group by user_id, return in same order as input
    return userIds.map(id => orders.filter(o => o.user_id === id));
  }),
});

const resolvers = {
  Query: {
    user: (_, { id }) => db.getUser(id),
  },
  User: {
    orders: (user, _, { loaders }) => loaders.orders.load(user.id), // Batched!
  },
};

const server = new ApolloServer({
  typeDefs, resolvers,
  context: () => ({ loaders: createLoaders() }),
  validationRules: [depthLimit(5)], // Max query depth
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using GraphQL for all APIs | Use REST for simple CRUD, gRPC for service-to-service |
| No query depth limits | Set max depth (5-7) and complexity scoring |
| Naive resolvers (N+1) | Always use DataLoader for batching |
| No persisted queries in production | Allowlist queries to prevent arbitrary expensive queries |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  GraphQL: client asks for exactly what it needs  │
│  Solves: over-fetching, under-fetching           │
│  Must handle: N+1 (DataLoader), query DoS        │
│  Best for: mobile apps, complex nested data      │
│  Not for: simple CRUD, service-to-service        │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **A GraphQL query fetches 50 users with their orders and order items. Without DataLoader, how many DB queries? With?**
2. **Why is HTTP caching harder with GraphQL than REST?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Without DataLoader: 1 (users) + 50 (orders per user) + 50×N (items per order) = 1 + 50 + hundreds of queries. With DataLoader: 1 (users) + 1 (batch orders) + 1 (batch items) = 3 queries.

**2.** REST uses URLs as cache keys — `GET /users/123` is naturally cacheable. GraphQL sends all queries as POST to one endpoint (`/graphql`) — HTTP caches can't distinguish queries. Solutions: GET for queries (query as URL param), persisted query hashes as cache keys, or application-level caching (Apollo Server cache).

</details>

---

*Next: [05-idempotency-and-reliability.md](./05-idempotency-and-reliability.md)*
