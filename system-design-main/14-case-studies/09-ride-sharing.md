# 🚗 Ride-Sharing Platform Design

---

## 1. Problem Statement

Design a ride-sharing platform like Uber/Lyft. Riders request rides, nearby drivers are matched, real-time tracking during the trip, and automatic fare calculation. Target: 20M rides/day, 5M concurrent drivers.

---

## 2. Requirements

```
FUNCTIONAL:                         NON-FUNCTIONAL:
✓ Rider requests a ride              ✓ Match driver < 10 seconds
✓ Match nearest available driver     ✓ Location update every 3 seconds
✓ Real-time driver tracking          ✓ 99.99% availability
✓ Dynamic pricing (surge)            ✓ ETA accuracy within 2 minutes
✓ Fare calculation and payment       ✓ Support 5M concurrent drivers
✓ Trip history and receipts          ✓ Multi-city/country
```

---

## 3. High-Level Design

```
┌────────┐         ┌──────────┐    ┌──────────────┐
│ Rider  │ ──────→ │ API      │───→│ Trip Service │
│ App    │ ←WebSkt │ Gateway  │    └──────┬───────┘
└────────┘         └────┬─────┘           │
                        │           ┌─────▼──────┐
┌────────┐              │           │ Matching   │
│ Driver │ ←WebSocket───┤           │ Service    │
│ App    │──location──→ │           └─────┬──────┘
└────────┘              │                 │ nearby query
                   ┌────▼─────┐    ┌─────▼──────────┐
                   │ Location │    │ Geospatial     │
                   │ Service  │    │ Index (Redis   │
                   │          │───→│ + Geohash/S2)  │
                   └──────────┘    └────────────────┘
```

---

## 4. Key Design Decisions

### Geospatial Matching

```
5M drivers sending location every 3 seconds = 1.67M updates/sec

GEOHASH approach:
  Divide world into grid cells (e.g., geohash precision 6 ≈ 1.2km × 0.6km)
  Store: geohash → Set of driver_ids
  
  Rider requests ride at location (37.7749, -122.4194)
  → Compute geohash: "9q8yyk"
  → Query drivers in "9q8yyk" + 8 neighboring cells
  → Rank by distance, filter available
  → Match nearest driver

REDIS GEO:
  GEOADD drivers:sf 37.7749 -122.4194 driver_123
  GEORADIUS drivers:sf 37.7749 -122.4194 5 km COUNT 10 ASC
  → Returns 10 nearest drivers within 5km
```

### Matching Algorithm

```
1. Rider requests ride (pickup, destination)
2. Query geospatial index: drivers within 5km radius
3. Filter: only available drivers, matching vehicle type
4. Rank by:
   - Distance to pickup (primary)
   - ETA (traffic-adjusted)
   - Driver rating
   - Supply/demand balance
5. Send ride offer to top driver
6. Driver has 15 seconds to accept
7. No accept → offer next driver in ranking
8. Match confirmed → create trip, notify rider
```

### Dynamic Pricing (Surge)

```
demand_supply_ratio = ride_requests / available_drivers (per zone, per 5 min)

ratio < 1.0:  no surge (1.0x)
ratio 1.0-2.0: mild surge (1.2-1.5x)
ratio 2.0-4.0: moderate surge (1.5-2.5x)
ratio > 4.0:   heavy surge (2.5-4.0x)

Surge is per-zone (geohash area), recalculated every 2 minutes.
Displayed to rider before they confirm the ride.
```

---

## 5. Scale Estimates

```
20M rides/day, 5M concurrent drivers
Location updates: 5M × 1/3sec = 1.67M updates/sec
Trip state updates: 20M / 86400 ≈ 230 new trips/sec
Peak (rush hour): 3x average = 700 trips/sec
Storage: 20M trips × 5KB = 100GB/day new trip data
```

---

## 6. Deep Dive: Real-Time Tracking

```
During a trip, both rider and driver see each other on the map.

Driver app → sends GPS every 3 seconds
  → Location Service → update Redis GEO + write to trip stream
  → Push update to rider via WebSocket

EFFICIENCY: 
  Don't push every 3-second update to rider.
  Instead: push every 5 seconds + client-side interpolation
  (smooth animation between known points)

ETA CALCULATION:
  Graph-based routing (like Google Maps):
  - Road network as weighted graph
  - Weights = real-time traffic data
  - Dijkstra/A* for shortest path
  - Update ETA every 30 seconds
```

---

## 7. Trade-offs

| Decision | Trade-off |
|----------|-----------|
| Geohash over quadtree | Simpler, Redis-native, but less precise at cell boundaries |
| Sequential driver matching | Fairer than batch matching, but slower (15 sec per attempt) |
| Dynamic pricing | Increases supply but creates PR/regulatory concerns |
| WebSocket for tracking | Persistent connections, more memory, but real-time updates |

---

## 8. Quiz Questions

1. Driver location updates arrive at 1.67M/sec. How do you handle this write throughput?
2. A rider is near the boundary of two geohash cells. How do you ensure you find the nearest driver?
3. How would you design surge pricing to be resistant to manipulation?

---

## 9. Answer Key

1. **High-throughput writes**: (a) Redis GEO — single Redis cluster handles 1M+ writes/sec. (b) Shard by city/region — NYC, SF, London each have their own Redis instance. (c) Batch updates — aggregate 3-second updates into 5-second writes. (d) Write-behind to persistent storage — Redis updates are real-time, Kafka streams to Cassandra for history.

2. **Cell boundary problem**: Always query the target cell AND its 8 neighboring cells. Geohash guarantees that neighboring cells share a common prefix, making this efficient. For Redis GEO, use GEORADIUS which inherently handles this by searching circular radius, not cells.

3. **Surge manipulation prevention**: (a) Don't reveal exact surge zones on driver app (prevents drivers from waiting at boundaries). (b) Cooldown period — surge can't change more than once per 2 minutes. (c) Cap surge multiplier (e.g., 4x max). (d) Use 5-minute rolling average, not instant demand (smooths spikes from event crowds).
