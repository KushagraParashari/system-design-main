# 🏛️ Monolith Architecture

---

## 1. Simple Explanation

A monolith is an application where **all functionality lives in a single deployable unit**. One codebase, one process, one deployment artifact. Despite the microservices hype, monoliths are the right choice for most teams and most stages of a product.

```
Monolith: ONE application handles everything
  ├── User management
  ├── Orders
  ├── Payments
  ├── Notifications
  └── All in ONE process, ONE database, ONE deploy

Monolith ≠ Messy. A MODULAR monolith is clean and maintainable.
```

---

## 2. Real-World Analogy

| Architecture | Analogy |
|---|---|
| Monolith | A restaurant where one kitchen handles all food — appetizers, mains, desserts. Simple, efficient for small-medium scale |
| Microservices | A food court with separate stands — each specializes, but coordinating a multi-course meal is complex |
| Modular monolith | A restaurant with separate stations (grill, pastry, sushi) in ONE kitchen — organized but unified |

---

## 3. Technical Deep Dive

### Why Monoliths Often Win

```
ADVANTAGES:
  ✅ Simple development — one codebase to understand
  ✅ Simple deployment — build and deploy one artifact
  ✅ Simple debugging — one process, stack traces make sense
  ✅ No network calls between components — function calls instead
  ✅ No distributed transactions — one database, ACID works
  ✅ No infrastructure complexity — no service mesh, no container orchestration
  ✅ Smaller team can move fast

WHEN MONOLITH IS RIGHT:
  ├── Team < 20 engineers
  ├── Product is not yet proven (startup phase)
  ├── Domain boundaries are unclear
  ├── Speed of iteration > scale
  └── "If you can't build a well-structured monolith, what makes 
       you think microservices will be better?" — Simon Brown
```

### Modular Monolith Pattern

```
Messy monolith (big ball of mud):
  ├── Any module calls any other module
  ├── Shared database tables everywhere
  ├── Circular dependencies
  └── Can't reason about any part in isolation

Modular monolith (clean architecture):
  ┌─────────────────────────────────────────────────┐
  │  ONE deployable application                      │
  │                                                  │
  │  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
  │  │  Users   │  │  Orders  │  │ Payments │      │
  │  │  Module  │  │  Module  │  │  Module  │      │
  │  │          │  │          │  │          │      │
  │  │ ─routes  │  │ ─routes  │  │ ─routes  │      │
  │  │ ─service │  │ ─service │  │ ─service │      │
  │  │ ─repo    │  │ ─repo    │  │ ─repo    │      │
  │  │ ─models  │  │ ─models  │  │ ─models  │      │
  │  └────┬─────┘  └────┬─────┘  └────┬─────┘      │
  │       │              │              │            │
  │  ═════╪══════════════╪══════════════╪════════    │
  │       │    Modules communicate via             │
  │       │    PUBLIC INTERFACES ONLY              │
  │       │    (no reaching into each other's DB)  │
  │       ▼              ▼              ▼            │
  │  ┌───────────────────────────────────────┐      │
  │  │         Shared Database               │      │
  │  │  (but each module "owns" its tables)  │      │
  │  └───────────────────────────────────────┘      │
  └─────────────────────────────────────────────────┘

RULES:
  1. Modules communicate via defined interfaces (service classes)
  2. No direct access to another module's database tables
  3. Each module has clear boundaries (can extract to service later)
  4. Shared code goes in a "common" module (minimal!)
```

### When to Move Beyond a Monolith

```
SIGNALS that you MIGHT need to split:

  ├── Teams (10+) are stepping on each other's code constantly
  ├── Deploy takes hours (build/test everything for a small change)
  ├── One module's scaling needs differ dramatically from another
  │   (e.g., image processing needs GPUs, API needs many small servers)
  ├── Different modules need different tech stacks
  ├── One module's failure crashes everything
  └── Compliance: some modules need strict isolation (payment/PII)

SIGNALS that you should NOT split yet:

  ├── "We might need to scale someday" (YAGNI)
  ├── "Microservices are the industry standard" (not for your size)
  ├── "It would be cool" (complexity is not cool)
  ├── Team < 10 engineers
  └── Domain boundaries are still fuzzy
```

---

## 4. Where Used in Real Systems?

| Company | Approach |
|---|---|
| **Shopify** | Modular monolith (Ruby on Rails) — processes billions in commerce |
| **Basecamp** | "Majestic Monolith" — small team, all in one Rails app |
| **Stack Overflow** | Monolith — serves 1.7B page views/month with ~10 web servers |
| **GitHub** | Started as monolith (Rails), gradually extracting services after ~10 years |

---

## 5. Practical Example

```
# Modular monolith folder structure (Node.js)

src/
├── modules/
│   ├── users/
│   │   ├── user.routes.js      # HTTP endpoints
│   │   ├── user.service.js     # Business logic (PUBLIC interface)
│   │   ├── user.repository.js  # Database access (PRIVATE)
│   │   └── user.model.js       # Schema/types
│   ├── orders/
│   │   ├── order.routes.js
│   │   ├── order.service.js    # Can call userService (NOT userRepository!)
│   │   ├── order.repository.js
│   │   └── order.model.js
│   └── payments/
│       ├── payment.routes.js
│       ├── payment.service.js
│       ├── payment.repository.js
│       └── payment.model.js
├── shared/                     # Minimal shared code
│   ├── middleware/
│   ├── errors.js
│   └── logger.js
└── app.js                      # Wires everything together
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| "Monoliths are bad" | Monoliths are great for most teams and stages |
| No module boundaries (big ball of mud) | Use modular monolith pattern with clear interfaces |
| Premature microservices | Start monolith, extract services when you have clear reasons |
| Putting everything in one file | Monolith ≠ no structure. Use clean modules |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Monolith = single deployable unit               │
│  Right for: most teams, most products, most stages│
│  Modular monolith: clean boundaries in one deploy│
│  Extract services when: org scale demands it      │
│  Not when: "it would be cool" or "we might need" │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Shopify processes billions in revenue with a monolith. Why haven't they moved to microservices?**
2. **You're CTO of a 5-person startup. A new hire wants to use microservices. What do you say?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Shopify uses a modular monolith — clean module boundaries, strong code ownership conventions, and well-defined interfaces between modules. They get the organizational benefits of separation without distributed systems complexity. Their scale challenges are solved by horizontal scaling of the monolith (multiple instances behind a load balancer) and using specialized services only where truly needed (e.g., image processing).

**2.** "Not yet." With 5 people, microservices add complexity (service discovery, distributed tracing, contract testing, deployment orchestration) that will slow us down dramatically. We start with a modular monolith. Each module has clean boundaries and its own database schema. If we succeed and reach 50+ engineers, we can extract modules into services — the clean boundaries make this straightforward. Right now, shipping features fast matters more than architecture elegance.

</details>

---

*Next: [02-microservices-architecture.md](./02-microservices-architecture.md)*
