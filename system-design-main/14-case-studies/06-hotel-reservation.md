# 🏨 Hotel Reservation System Design

---

## 1. Simple Explanation (Beginner Level)

**Hotel Reservation System** = A platform where users search for hotels, check room availability, book rooms, make payments — all without double-booking.

```
User searches: "Mumbai, Dec 25-27, 2 guests"
         → Shows 50 available hotels with prices
         → User selects Hotel Taj, Deluxe Room
         → System checks: room available for those dates?
         → YES → Hold room for 10 min → User pays
         → Booking confirmed! → Room blocked for those dates
```

The hard part: preventing double-bookings when 1000 users try to book the same room at the same time.

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **Availability check** | Checking a calendar — "Is Dec 25-27 free?" |
| **Double-booking** | Two people writing their name on the same date in a calendar simultaneously |
| **Pessimistic locking** | Taking the calendar into a private room — only you can write until you're done |
| **Optimistic locking** | Both write, but the second person sees "someone already wrote here" and must retry |
| **Inventory management** | Theatre seats — once booked, that specific seat is gone for that show |

---

## 3. Technical Working (Step-by-Step)

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│       HOTEL RESERVATION SYSTEM                            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────┐    ┌────────────┐    ┌──────────────────┐   │
│  │ Mobile │    │    Web     │    │  Channel Manager  │   │
│  │  App   │    │  Frontend  │    │  (OTAs: Booking,  │   │
│  └───┬────┘    └─────┬──────┘    │   Agoda, MMT)    │   │
│      │               │           └────────┬─────────┘   │
│      └───────────┬───┘                    │             │
│                  ▼                        ▼             │
│           ┌──────────────┐                              │
│           │  API Gateway  │ ← Rate limit, Auth, Routing │
│           └──────┬───────┘                              │
│                  │                                       │
│    ┌─────────────┼─────────────┬──────────────┐         │
│    ▼             ▼             ▼              ▼         │
│  ┌──────┐  ┌─────────┐  ┌─────────┐  ┌──────────┐     │
│  │Search│  │Inventory │  │Booking  │  │ Payment  │     │
│  │ Svc  │  │  Svc     │  │  Svc    │  │  Svc     │     │
│  └──┬───┘  └────┬─────┘  └────┬────┘  └────┬────┘     │
│     │           │              │             │          │
│     ▼           ▼              ▼             ▼          │
│  ┌──────┐  ┌─────────┐  ┌─────────┐  ┌──────────┐     │
│  │Elastic│  │PostgreSQL│ │PostgreSQL│  │ Stripe / │     │
│  │Search │  │(Inventory│  │(Bookings│  │ Razorpay │     │
│  └──────┘  │ + Locks) │  │ + Logs) │  └──────────┘     │
│            └─────────┘  └─────────┘                     │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐          │
│  │  Redis   │  │  Kafka   │  │ Notification │           │
│  │ (Cache,  │  │ (Events) │  │ (Email, SMS) │           │
│  │  Locks)  │  │          │  │              │           │
│  └──────────┘  └──────────┘  └──────────────┘          │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Database Schema

```
┌──────────────────────────────────────────────────────────┐
│       DATABASE SCHEMA                                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  hotels                                                  │
│  ┌──────────────┬────────────────────────────┐           │
│  │ id           │ UUID (PK)                  │           │
│  │ name         │ VARCHAR(255)               │           │
│  │ city         │ VARCHAR(100)               │           │
│  │ address      │ TEXT                       │           │
│  │ stars        │ INT (1-5)                  │           │
│  │ amenities    │ JSONB                      │           │
│  │ lat, lng     │ DECIMAL                    │           │
│  └──────────────┴────────────────────────────┘           │
│                                                          │
│  room_types                                              │
│  ┌──────────────┬────────────────────────────┐           │
│  │ id           │ UUID (PK)                  │           │
│  │ hotel_id     │ UUID (FK → hotels)         │           │
│  │ name         │ VARCHAR (Deluxe, Suite...) │           │
│  │ total_rooms  │ INT (e.g., 50)             │           │
│  │ base_price   │ DECIMAL                    │           │
│  │ max_guests   │ INT                        │           │
│  └──────────────┴────────────────────────────┘           │
│                                                          │
│  room_inventory (KEY TABLE — per date availability)      │
│  ┌──────────────┬────────────────────────────┐           │
│  │ id           │ UUID (PK)                  │           │
│  │ room_type_id │ UUID (FK → room_types)     │           │
│  │ date         │ DATE                       │           │
│  │ total_rooms  │ INT (50)                   │           │
│  │ booked_rooms │ INT (default 0)            │           │
│  │ price        │ DECIMAL (dynamic pricing)  │           │
│  │ version      │ INT (optimistic locking)   │           │
│  └──────────────┴────────────────────────────┘           │
│  UNIQUE INDEX: (room_type_id, date)                      │
│  CHECK: booked_rooms <= total_rooms                      │
│                                                          │
│  bookings                                                │
│  ┌──────────────┬────────────────────────────┐           │
│  │ id           │ UUID (PK)                  │           │
│  │ user_id      │ UUID (FK → users)          │           │
│  │ room_type_id │ UUID (FK → room_types)     │           │
│  │ check_in     │ DATE                       │           │
│  │ check_out    │ DATE                       │           │
│  │ num_rooms    │ INT                        │           │
│  │ total_price  │ DECIMAL                    │           │
│  │ status       │ ENUM(pending, confirmed,   │           │
│  │              │  cancelled, completed)     │           │
│  │ created_at   │ TIMESTAMP                  │           │
│  └──────────────┴────────────────────────────┘           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Preventing Double-Booking

```
┌──────────────────────────────────────────────────────────┐
│       DOUBLE-BOOKING PREVENTION                           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Scenario: Hotel has 1 Deluxe room left for Dec 25.      │
│  User A and User B both click "Book Now" at same time.   │
│                                                          │
│  ─────────── APPROACH 1: Pessimistic Locking ──────────  │
│                                                          │
│  User A:                  User B:                        │
│  BEGIN;                   BEGIN;                          │
│  SELECT * FROM            SELECT * FROM                  │
│  room_inventory           room_inventory                 │
│  WHERE ... FOR UPDATE; ✅ WHERE ... FOR UPDATE; ⏳ WAIT  │
│  -- booked=49, total=50                                  │
│  UPDATE SET booked=50;    -- blocked until A commits     │
│  COMMIT; ✅               -- now reads booked=50         │
│                           -- 50 >= 50 → REJECTED ❌      │
│                           ROLLBACK;                      │
│                                                          │
│  ✅ 100% safe, no double booking                         │
│  ❌ Slower — locks rows, blocks concurrent requests      │
│                                                          │
│  ─────────── APPROACH 2: Optimistic Locking ───────────  │
│                                                          │
│  User A reads: version=5, booked=49                      │
│  User B reads: version=5, booked=49                      │
│                                                          │
│  User A:                                                 │
│  UPDATE room_inventory SET booked=50, version=6          │
│  WHERE id=X AND version=5;                               │
│  → rows_affected=1 → SUCCESS ✅                          │
│                                                          │
│  User B:                                                 │
│  UPDATE room_inventory SET booked=50, version=6          │
│  WHERE id=X AND version=5;                               │
│  → rows_affected=0 → version mismatch → RETRY 🔄        │
│  (re-reads: booked=50 → no rooms left → REJECTED ❌)    │
│                                                          │
│  ✅ No locks, better throughput                           │
│  ❌ Needs retry logic, fails under extreme contention    │
│                                                          │
│  ─────────── APPROACH 3: Database Constraint ──────────  │
│                                                          │
│  ALTER TABLE room_inventory                              │
│  ADD CONSTRAINT check_availability                       │
│  CHECK (booked_rooms <= total_rooms);                    │
│                                                          │
│  UPDATE room_inventory SET booked_rooms = booked_rooms+1 │
│  WHERE room_type_id=X AND date='2024-12-25';             │
│                                                          │
│  If booked_rooms would exceed total_rooms →              │
│  DB throws constraint violation error → catch → reject   │
│                                                          │
│  ✅ Simplest, DB guarantees correctness                   │
│  ✅ Works with concurrent updates (atomic increment)     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Booking Flow

```
┌──────────────────────────────────────────────────────────┐
│       COMPLETE BOOKING FLOW                               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Step 1: Search                                          │
│  User → "Mumbai, Dec 25-27, 2 guests"                   │
│  → ElasticSearch (city, dates, amenities, price range)   │
│  → Returns list of hotels with availability + prices     │
│                                                          │
│  Step 2: Check Availability                              │
│  User selects Hotel Taj, Deluxe Room                     │
│  → Check room_inventory for ALL dates in range:          │
│    Dec 25: booked=45, total=50 → 5 available ✅          │
│    Dec 26: booked=49, total=50 → 1 available ✅          │
│    Dec 27: checkout day, no room needed                  │
│  → Available = MIN(5, 1) = 1 room available             │
│                                                          │
│  Step 3: Reserve (Temporary Hold)                        │
│  → Create booking with status='pending'                  │
│  → Increment booked_rooms for Dec 25 and Dec 26          │
│  → Set 10-minute timer (TTL)                             │
│  → If payment not received in 10 min → auto-release     │
│                                                          │
│  Step 4: Payment                                         │
│  → Redirect to payment gateway (Stripe/Razorpay)         │
│  → Payment success → status='confirmed'                  │
│  → Payment failure → release hold, status='cancelled'    │
│                                                          │
│  Step 5: Confirmation                                    │
│  → Send email + SMS                                      │
│  → Publish event: BookingConfirmed → Kafka               │
│  → Channel Manager notifies OTAs (reduce availability)   │
│                                                          │
│  ┌──────────────────────────────────────────┐            │
│  │  Timeline:                               │            │
│  │  0:00 - Search                           │            │
│  │  0:05 - Select room                      │            │
│  │  0:10 - Reserve (hold 10 min)            │            │
│  │  0:12 - Enter payment details            │            │
│  │  0:15 - Payment confirmed                │            │
│  │  0:16 - Booking confirmed, email sent    │            │
│  │                                          │            │
│  │  If 10 min passes without payment:       │            │
│  │  0:20 - Auto-release, room available     │            │
│  └──────────────────────────────────────────┘            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Dynamic Pricing

```
┌──────────────────────────────────────────────────────────┐
│       DYNAMIC PRICING                                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Factors:                                                │
│  ├── Demand: high demand → higher price                  │
│  ├── Occupancy: 90%+ booked → surge pricing              │
│  ├── Day of week: weekends costlier                      │
│  ├── Season: Diwali, New Year → peak pricing             │
│  ├── Lead time: last-minute booking → higher price       │
│  └── Competition: nearby hotel prices                    │
│                                                          │
│  Price calculation:                                      │
│  base_price × demand_multiplier × season_multiplier      │
│             × occupancy_multiplier                       │
│                                                          │
│  Example:                                                │
│  Base: ₹5000                                             │
│  Demand (high): 1.3x                                    │
│  Season (Diwali): 1.5x                                  │
│  Occupancy (85%): 1.2x                                  │
│  Final: ₹5000 × 1.3 × 1.5 × 1.2 = ₹11,700              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Platform | Key Design Decision |
|---|---|
| **Booking.com** | Optimistic locking, dynamic pricing, 1M+ properties |
| **Airbnb** | Calendar-based availability, instant book vs request-to-book |
| **MakeMyTrip** | Multi-OTA aggregation, fare calendar, payment gateway integration |
| **OYO** | Inventory management across 100K+ rooms, real-time pricing |
| **Marriott** | Central reservation system (CRS), loyalty points, channel management |

---

## 5. Practical Example

### Hotel Reservation API (Node.js + PostgreSQL)
```javascript
const express = require('express');
const { Pool } = require('pg');
const { v4: uuidv4 } = require('uuid');
const Redis = require('ioredis');

const app = express();
app.use(express.json());

const pool = new Pool({ connectionString: 'postgresql://localhost/hotel_db' });
const redis = new Redis();

// ========== SEARCH HOTELS ==========

app.get('/api/hotels/search', async (req, res) => {
  const { city, checkIn, checkOut, guests } = req.query;
  
  const nights = dateDiff(checkIn, checkOut);
  const dates = getDateRange(checkIn, checkOut); // Excludes checkout date
  
  // Find hotels with available rooms for ALL dates in range
  const query = `
    SELECT h.id, h.name, h.stars, h.city,
           rt.id as room_type_id, rt.name as room_name,
           rt.max_guests, rt.base_price,
           MIN(ri.total_rooms - ri.booked_rooms) as available_rooms,
           AVG(ri.price) as avg_price_per_night
    FROM hotels h
    JOIN room_types rt ON rt.hotel_id = h.id
    JOIN room_inventory ri ON ri.room_type_id = rt.id
    WHERE h.city = $1
      AND ri.date = ANY($2::date[])
      AND rt.max_guests >= $3
      AND ri.booked_rooms < ri.total_rooms
    GROUP BY h.id, h.name, h.stars, h.city, 
             rt.id, rt.name, rt.max_guests, rt.base_price
    HAVING COUNT(ri.date) = $4
    ORDER BY avg_price_per_night ASC
  `;
  
  const result = await pool.query(query, [city, dates, guests, dates.length]);
  
  const hotels = result.rows.map(row => ({
    hotelId: row.id,
    hotelName: row.name,
    stars: row.stars,
    roomType: row.room_name,
    roomTypeId: row.room_type_id,
    availableRooms: row.available_rooms,
    pricePerNight: parseFloat(row.avg_price_per_night),
    totalPrice: parseFloat(row.avg_price_per_night) * nights
  }));
  
  res.json({ hotels, nights, checkIn, checkOut });
});

// ========== CHECK AVAILABILITY ==========

app.get('/api/rooms/:roomTypeId/availability', async (req, res) => {
  const { roomTypeId } = req.params;
  const { checkIn, checkOut } = req.query;
  const dates = getDateRange(checkIn, checkOut);
  
  const result = await pool.query(`
    SELECT date, total_rooms, booked_rooms, price,
           (total_rooms - booked_rooms) as available
    FROM room_inventory
    WHERE room_type_id = $1 AND date = ANY($2::date[])
    ORDER BY date
  `, [roomTypeId, dates]);
  
  const allAvailable = result.rows.every(r => r.available > 0);
  const minAvailable = Math.min(...result.rows.map(r => r.available));
  
  res.json({
    available: allAvailable,
    minAvailableRooms: minAvailable,
    dailyBreakdown: result.rows
  });
});

// ========== BOOK ROOM (with double-booking prevention) ==========

app.post('/api/bookings', async (req, res) => {
  const { userId, roomTypeId, checkIn, checkOut, numRooms = 1 } = req.body;
  const dates = getDateRange(checkIn, checkOut);
  const bookingId = uuidv4();
  
  const client = await pool.connect();
  
  try {
    await client.query('BEGIN');
    
    // ===== APPROACH: Pessimistic Locking + DB Constraint =====
    
    // Lock rows for the requested dates (prevents concurrent modifications)
    const inventoryResult = await client.query(`
      SELECT id, date, total_rooms, booked_rooms, price
      FROM room_inventory
      WHERE room_type_id = $1 AND date = ANY($2::date[])
      FOR UPDATE
    `, [roomTypeId, dates]);
    
    // Verify all dates have inventory records
    if (inventoryResult.rows.length !== dates.length) {
      throw new Error('Inventory not available for all requested dates');
    }
    
    // Check availability for each date
    let totalPrice = 0;
    for (const row of inventoryResult.rows) {
      const available = row.total_rooms - row.booked_rooms;
      if (available < numRooms) {
        throw new Error(`Only ${available} rooms available on ${row.date}`);
      }
      totalPrice += parseFloat(row.price) * numRooms;
    }
    
    // Increment booked_rooms for all dates (atomic)
    await client.query(`
      UPDATE room_inventory
      SET booked_rooms = booked_rooms + $1
      WHERE room_type_id = $2 AND date = ANY($3::date[])
    `, [numRooms, roomTypeId, dates]);
    
    // Create booking record
    await client.query(`
      INSERT INTO bookings (id, user_id, room_type_id, check_in, check_out, 
                            num_rooms, total_price, status, created_at)
      VALUES ($1, $2, $3, $4, $5, $6, $7, 'pending', NOW())
    `, [bookingId, userId, roomTypeId, checkIn, checkOut, numRooms, totalPrice]);
    
    await client.query('COMMIT');
    
    // Set payment timer (10 minutes to complete payment)
    await redis.set(`booking:timer:${bookingId}`, 'pending', 'EX', 600);
    
    // Schedule auto-release
    scheduleAutoRelease(bookingId, roomTypeId, dates, numRooms);
    
    res.json({
      bookingId,
      status: 'pending',
      totalPrice,
      paymentDeadline: new Date(Date.now() + 600000).toISOString(),
      message: 'Complete payment within 10 minutes'
    });
    
  } catch (error) {
    await client.query('ROLLBACK');
    res.status(409).json({ error: error.message });
  } finally {
    client.release();
  }
});

// ========== PAYMENT CONFIRMATION ==========

app.post('/api/bookings/:bookingId/pay', async (req, res) => {
  const { bookingId } = req.params;
  const { paymentMethod, paymentToken } = req.body;
  
  // Check if booking timer expired
  const timerExists = await redis.get(`booking:timer:${bookingId}`);
  if (!timerExists) {
    return res.status(410).json({ error: 'Booking expired. Please rebook.' });
  }
  
  const client = await pool.connect();
  
  try {
    await client.query('BEGIN');
    
    // Get booking
    const booking = await client.query(
      `SELECT * FROM bookings WHERE id = $1 AND status = 'pending' FOR UPDATE`,
      [bookingId]
    );
    
    if (booking.rows.length === 0) {
      throw new Error('Booking not found or already processed');
    }
    
    // Process payment (call Stripe/Razorpay)
    const paymentResult = await processPayment({
      amount: booking.rows[0].total_price,
      currency: 'INR',
      token: paymentToken
    });
    
    if (!paymentResult.success) {
      throw new Error('Payment failed: ' + paymentResult.error);
    }
    
    // Update booking status
    await client.query(
      `UPDATE bookings SET status = 'confirmed', payment_id = $1 WHERE id = $2`,
      [paymentResult.paymentId, bookingId]
    );
    
    await client.query('COMMIT');
    
    // Clear timer
    await redis.del(`booking:timer:${bookingId}`);
    
    // Send confirmation (async)
    publishEvent('BookingConfirmed', {
      bookingId,
      userId: booking.rows[0].user_id,
      checkIn: booking.rows[0].check_in,
      checkOut: booking.rows[0].check_out
    });
    
    res.json({
      bookingId,
      status: 'confirmed',
      paymentId: paymentResult.paymentId,
      message: 'Booking confirmed! Check your email.'
    });
    
  } catch (error) {
    await client.query('ROLLBACK');
    res.status(400).json({ error: error.message });
  } finally {
    client.release();
  }
});

// ========== CANCEL BOOKING ==========

app.post('/api/bookings/:bookingId/cancel', async (req, res) => {
  const { bookingId } = req.params;
  
  const client = await pool.connect();
  
  try {
    await client.query('BEGIN');
    
    const booking = await client.query(
      `SELECT * FROM bookings WHERE id = $1 AND status IN ('pending', 'confirmed') FOR UPDATE`,
      [bookingId]
    );
    
    if (booking.rows.length === 0) {
      throw new Error('Booking not found or cannot be cancelled');
    }
    
    const b = booking.rows[0];
    const dates = getDateRange(b.check_in, b.check_out);
    
    // Release inventory
    await client.query(`
      UPDATE room_inventory
      SET booked_rooms = booked_rooms - $1
      WHERE room_type_id = $2 AND date = ANY($3::date[])
    `, [b.num_rooms, b.room_type_id, dates]);
    
    // Calculate refund (based on cancellation policy)
    const daysUntilCheckIn = dateDiff(new Date().toISOString().split('T')[0], b.check_in);
    let refundPercentage = 0;
    if (daysUntilCheckIn > 7) refundPercentage = 100;
    else if (daysUntilCheckIn > 3) refundPercentage = 50;
    else refundPercentage = 0;
    
    const refundAmount = b.total_price * (refundPercentage / 100);
    
    await client.query(
      `UPDATE bookings SET status = 'cancelled', refund_amount = $1 WHERE id = $2`,
      [refundAmount, bookingId]
    );
    
    await client.query('COMMIT');
    
    // Process refund if applicable
    if (refundAmount > 0 && b.payment_id) {
      await processRefund(b.payment_id, refundAmount);
    }
    
    res.json({
      bookingId,
      status: 'cancelled',
      refundPercentage,
      refundAmount,
      message: `Booking cancelled. Refund: ₹${refundAmount}`
    });
    
  } catch (error) {
    await client.query('ROLLBACK');
    res.status(400).json({ error: error.message });
  } finally {
    client.release();
  }
});

// ========== AUTO-RELEASE EXPIRED HOLDS ==========

function scheduleAutoRelease(bookingId, roomTypeId, dates, numRooms) {
  setTimeout(async () => {
    const timerExists = await redis.get(`booking:timer:${bookingId}`);
    if (!timerExists) return; // Already paid or cancelled
    
    const client = await pool.connect();
    try {
      await client.query('BEGIN');
      
      // Check if still pending
      const booking = await client.query(
        `SELECT status FROM bookings WHERE id = $1`,
        [bookingId]
      );
      
      if (booking.rows[0]?.status === 'pending') {
        // Release inventory
        await client.query(`
          UPDATE room_inventory SET booked_rooms = booked_rooms - $1
          WHERE room_type_id = $2 AND date = ANY($3::date[])
        `, [numRooms, roomTypeId, dates]);
        
        // Mark as expired
        await client.query(
          `UPDATE bookings SET status = 'expired' WHERE id = $1`,
          [bookingId]
        );
        
        console.log(`Auto-released booking ${bookingId} (payment timeout)`);
      }
      
      await client.query('COMMIT');
    } catch (err) {
      await client.query('ROLLBACK');
      console.error('Auto-release error:', err);
    } finally {
      client.release();
    }
    
    await redis.del(`booking:timer:${bookingId}`);
  }, 600000); // 10 minutes
}

// ========== HELPER FUNCTIONS ==========

function getDateRange(checkIn, checkOut) {
  const dates = [];
  let current = new Date(checkIn);
  const end = new Date(checkOut);
  while (current < end) {
    dates.push(current.toISOString().split('T')[0]);
    current.setDate(current.getDate() + 1);
  }
  return dates;
}

function dateDiff(date1, date2) {
  return Math.ceil((new Date(date2) - new Date(date1)) / (1000 * 60 * 60 * 24));
}

async function processPayment({ amount, currency, token }) {
  // In production: call Stripe/Razorpay API
  return { success: true, paymentId: `pay_${uuidv4()}` };
}

async function processRefund(paymentId, amount) {
  console.log(`Refunding ₹${amount} for payment ${paymentId}`);
}

function publishEvent(type, data) {
  // In production: publish to Kafka
  console.log(`Event: ${type}`, data);
}

app.listen(3000, () => console.log('Hotel Reservation on port 3000'));
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No locking on inventory check + update | Use pessimistic locking (FOR UPDATE) or optimistic locking (version check) |
| Booking without payment hold | Reserve inventory with TTL — auto-release if no payment |
| Checking availability for check-in date only | Check ALL dates between check-in and check-out (excluding checkout day) |
| Synchronous payment processing | Async with webhooks — payment gateways need time to confirm |
| No cancellation policy logic | Calculate refund based on days-until-checkin policy |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       HOTEL RESERVATION SYSTEM                            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Core Flow:                                              │
│  Search → Check availability → Reserve (hold 10 min)     │
│  → Pay → Confirm → Notify                                │
│                                                          │
│  Double-booking Prevention:                              │
│  ├── Pessimistic lock: SELECT FOR UPDATE                 │
│  ├── Optimistic lock: version column                     │
│  └── DB constraint: CHECK booked <= total                │
│                                                          │
│  Key Design:                                             │
│  ├── room_inventory table: per-date availability         │
│  ├── Temporary hold with TTL (10 min)                    │
│  ├── Atomic increment of booked_rooms                    │
│  └── Event-driven for notifications + channel sync       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Explain the trade-off between pessimistic and optimistic locking for hotel reservations.**
2. **How would you handle the "last room" problem when 1000 users try to book simultaneously?**
3. **Design the cancellation and refund flow with different policies.**
4. **How do you sync inventory across multiple booking channels (Booking.com, Airbnb, direct)?**
5. **Design dynamic pricing for hotel rooms based on demand.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Pessimistic locking (SELECT FOR UPDATE): locks the inventory rows in the database. Other transactions must WAIT. Guarantees: no double booking — first transaction gets the room, second waits then sees updated count. Trade-off: lower throughput — during peak times, all booking requests serialize on the same rows. Good for: low contention (few rooms, occasional bookings). Implementation: PostgreSQL row-level locks, released on COMMIT/ROLLBACK. Optimistic locking (version column): no locks — all transactions read freely. On UPDATE, check version matches. If version changed (another transaction committed first), retry. Trade-off: higher throughput (no blocking), but retries under contention. If 1000 users book same room, 999 get "version mismatch" and must retry. Good for: high throughput, low contention scenarios. Recommendation: for hotel booking (moderate contention), pessimistic locking is safer and simpler. For high-scale inventory (e-commerce flash sales), use database constraints (CHECK booked <= total) with atomic increments — no explicit locking needed, DB handles concurrency.

**2.** Last room problem: 1000 concurrent requests for 1 room. (a) Database level: atomic UPDATE with WHERE clause: `UPDATE room_inventory SET booked = booked + 1 WHERE booked < total AND room_type_id = X AND date = Y`. Only one succeeds (returns rows_affected=1), rest get rows_affected=0. No explicit locking needed — DB handles atomicity. (b) Application level: distributed lock with Redis: `SETNX booking_lock:{room_type}:{date} {userId} EX 30`. Only one request gets the lock → proceeds with booking. Others get "room unavailable" immediately (fail fast). (c) Queue-based: all booking requests go into a queue. Single consumer processes them sequentially. First request wins, rest rejected. Higher latency but guaranteed ordering. (d) Optimistic with retry budget: allow 3 retries with exponential backoff. Most users see "sold out" within 100ms. Show "X people are looking at this room" (social proof + expectation setting).

**3.** Cancellation + refund flow: (a) Cancellation policies (tiered): 7+ days before check-in → 100% refund. 3-7 days → 50% refund. < 3 days → no refund. Same-day / no-show → no refund + penalty. (b) Flow: User requests cancel → verify booking status (must be 'confirmed') → calculate refund based on policy → release inventory (decrement booked_rooms for all dates) → initiate refund via payment gateway (async, 5-7 business days) → update booking status to 'cancelled' → send cancellation email. (c) Edge cases: partial cancellation (reduce rooms from 3 to 2) → release 1 room per date. Modify dates → cancel old dates + book new dates in single transaction. Force majeure (natural disaster) → override policy, full refund. (d) Implementation: refund via payment gateway webhook → when refund processes, update booking with refund_status = 'completed'. Handle gateway failures: retry queue with exponential backoff.

**4.** Multi-channel inventory sync: (a) Channel Manager: central system that distributes availability to all OTAs (Booking.com, Agoda, MakeMyTrip, direct website). When booking happens on any channel → Channel Manager updates all others. (b) Architecture: all channels send booking events to Kafka. Inventory Service is single source of truth. On booking: decrement inventory → publish InventoryUpdated event → Channel Manager pushes updates to all OTAs via their APIs. (c) Allotment model: allocate specific rooms per channel. Booking.com: 20 rooms, Agoda: 15 rooms, Direct: 15 rooms. Remaining as "pool" — any channel can use. (d) Real-time sync: webhooks for instant updates. Fallback: polling every 5 minutes. Reconciliation: nightly batch job to verify all channels match master inventory. (e) Overbooking protection: never allocate more than total across all channels. If mismatch detected (race condition between channels), auto-cancel latest booking + apologize + offer upgrade.

**5.** Dynamic pricing engine: (a) Input signals: occupancy rate (current bookings / total rooms), day of week (weekend premium), season (peak/off-peak calendar), lead time (days until check-in), competitor prices (scrape Booking.com, MakeMyTrip), local events (concerts, conferences → demand spike), historical demand (same period last year). (b) Pricing formula: `final_price = base_price × Π(multipliers)`. Occupancy multiplier: 0-50% → 0.9x, 50-75% → 1.0x, 75-90% → 1.3x, 90%+ → 1.8x. Day multiplier: weekday → 1.0x, weekend → 1.2x, holiday → 1.5x. Lead time: 30+ days → 0.9x (early bird), 7-30 days → 1.0x, 1-7 days → 1.2x, same-day → 1.5x. (c) Implementation: cron job recalculates prices every hour → updates room_inventory.price for future dates. ML model (gradient boosting) trained on historical booking data → predicts optimal price to maximize revenue per available room (RevPAR). (d) Constraints: minimum price floor (don't go below cost), maximum price ceiling (brand reputation), rate parity (same price across all channels — contractual requirement for some OTAs).

</details>

---

*🎉 Congratulations! You have completed the entire System Design learning path!*

*Go back to [README.md](../README.md) to review all topics.*
