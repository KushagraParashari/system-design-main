# 🛒 E-Commerce Platform Design

---

## 1. Problem Statement

Design an e-commerce platform like Amazon. Users browse products, add to cart, checkout with payment, and receive order updates. Target: 100M DAU, 10M orders/day, 500M product catalog.

---

## 2. Requirements

```
FUNCTIONAL:                       NON-FUNCTIONAL:
✓ Product catalog + search         ✓ Page load < 200ms
✓ Shopping cart                    ✓ 99.99% checkout availability
✓ Checkout + payment               ✓ Inventory accuracy (no overselling)
✓ Order tracking                   ✓ Handle flash sales (100x traffic spike)
✓ Reviews and ratings              ✓ Multi-region deployment
✓ Recommendations                 ✓ PCI-DSS compliance for payments
```

---

## 3. High-Level Design

```
┌────────┐    CDN     ┌──────────┐    ┌──────────────┐
│ Client │ ←────────→ │ API      │───→│ Product      │
│        │            │ Gateway  │    │ Service      │
└────────┘            └────┬─────┘    └──────────────┘
                           │
            ┌──────────────┼──────────────┐
            ▼              ▼              ▼
     ┌───────────┐  ┌───────────┐  ┌───────────┐
     │ Cart      │  │ Order     │  │ Payment   │
     │ Service   │  │ Service   │  │ Service   │
     └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
           │               │               │
     ┌─────▼─────┐  ┌─────▼─────┐  ┌─────▼─────┐
     │ Redis     │  │ Order DB  │  │ Stripe/   │
     │ (cart)    │  │ (Postgres)│  │ Square    │
     └───────────┘  └───────────┘  └───────────┘
                           │
                     ┌─────▼──────┐
                     │ Inventory  │
                     │ Service    │
                     └────────────┘
```

---

## 4. Key Design Decisions

### Inventory: Preventing Overselling

```
PROBLEM: 5 items in stock. 10 users click "Buy" simultaneously.

NAIVE: Check stock → if > 0 → decrement → place order
  Race condition! All 10 read stock=5, all succeed → oversold by 5

SOLUTION: Optimistic locking with atomic operations

  Step 1: User clicks "Buy"
  Step 2: Reserve inventory (atomic decrement)
    UPDATE inventory SET stock = stock - 1 
    WHERE product_id = 123 AND stock > 0
    → Returns rows_affected: 1 (success) or 0 (sold out)
  
  Step 3: If reservation succeeded → process payment
  Step 4: Payment failed? → release reservation (increment stock)
  Step 5: Reservation expires after 10 minutes if not completed
```

### Shopping Cart: Redis

```
Cart in Redis (fast, ephemeral):
  Key: cart:{user_id}
  Value: Hash of {product_id: quantity}
  TTL: 7 days (abandoned cart)

  HSET cart:user123 product:456 2   (2 units of product 456)
  HGETALL cart:user123              (get entire cart)
  HDEL cart:user123 product:456     (remove item)
```

### Checkout Flow (Saga Pattern)

```
Checkout is a distributed transaction across services:

  1. Validate cart → Cart Service
  2. Reserve inventory → Inventory Service
  3. Calculate total (tax, shipping) → Pricing Service
  4. Charge payment → Payment Service
  5. Create order → Order Service
  6. Send confirmation → Notification Service

  If step 4 fails → compensate:
    Release inventory (step 2 rollback)
    Clear reservation
    Notify user of failure
```

---

## 5. Scale Estimates

```
100M DAU, 10M orders/day
Product pages: 100M × 20 views = 2B page loads/day ≈ 23K QPS
Search queries: 100M × 5 searches = 500M/day ≈ 5.8K QPS
Orders: 10M / 86400 ≈ 115 orders/sec (peak: 500/sec)
Cart operations: 100M × 10 actions = 1B/day ≈ 11.5K QPS
Product catalog: 500M products × 5KB = 2.5TB
```

---

## 6. Deep Dive: Flash Sales

```
PROBLEM: Limited item (1000 units) goes on sale → 1M users click simultaneously

SOLUTION:
  1. PRE-SALE QUEUE: Users get a queue position. Only top N are allowed to purchase.
  2. INVENTORY LOCK: Redis atomic decrement (DECR if > 0), not database.
  3. TRAFFIC SHAPING: CDN serves cached product page. Only "Buy" button hits backend.
  4. SEPARATE INFRA: Flash sale runs on isolated infrastructure (don't affect main site).
  
  Redis script (atomic):
    if redis.call('GET', key) > 0 then
      redis.call('DECR', key)
      return 1  -- reserved
    else
      return 0  -- sold out
    end
```

---

## 7. Trade-offs

| Decision | Trade-off |
|----------|-----------|
| Redis for cart | Fast but volatile — cart lost if Redis crashes (mitigated by persistence) |
| Saga for checkout | Eventual consistency, but no distributed locks needed |
| Optimistic inventory locking | Allows retries, but may show "in stock" briefly before failing |

---

## 8. Quiz Questions

1. How do you prevent overselling during a flash sale with 1M concurrent buyers?
2. Why use the Saga pattern for checkout instead of a 2-phase commit?
3. A user adds items to cart, then the product price changes. What happens at checkout?

---

## 9. Answer Key

1. **Flash sale protection**: Redis atomic DECR (Lua script ensures check+decrement is atomic). Rate limit: max 1 purchase attempt per user per second. Queue system: excess users get "waiting room" page (virtual queue). Pre-allocate inventory in Redis before sale starts. Auto-reject when count reaches 0 — subsequent requests get instant "sold out."

2. **Saga over 2PC**: 2-phase commit locks resources across services → blocks other operations → doesn't scale. Saga uses compensating transactions — if payment fails, release inventory (no locks held). Each service is autonomous. Trade-off: brief inconsistency (inventory reserved but not yet paid) vs 2PC's distributed locking bottleneck.

3. **Price changes at checkout**: Lock the price when user adds to cart (store price in cart). At checkout, re-validate: if price changed, show user the new price and require re-confirmation. Never silently charge more. Some platforms guarantee the cart price for 30 minutes.
