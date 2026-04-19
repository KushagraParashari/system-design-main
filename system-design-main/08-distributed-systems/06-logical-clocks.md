# ⏰ Logical Clocks & Ordering

---

## 1. Simple Explanation

In distributed systems, **wall clocks are unreliable** — different machines have different times, and clocks drift. Logical clocks provide a way to establish **causal ordering** of events without relying on synchronized physical clocks.

```
Physical clocks:                    Logical clocks:
  Server A: 12:00:00.000              Event A: counter = 1
  Server B: 12:00:00.200              Event B: counter = 2
  (200ms clock skew!)                 (B definitely happened after A)
  
  Who was first? Unclear.             Who was first? A → B (causal)
```

---

## 2. Real-World Analogy

**Email thread**: You can't tell from timestamps alone which email came first (the sender's clock might be wrong). But you CAN tell from the "Re:" chain — Reply B quotes Email A, so A definitely came before B. Logical clocks work like a "Re:" chain — they track causal relationships, not wall-clock time.

---

## 3. Technical Deep Dive

### Lamport Clocks

```
RULE 1: Before each event, increment your counter: C = C + 1
RULE 2: When sending a message, include your counter.
RULE 3: When receiving a message with counter M:
         C = max(C, M) + 1

EXAMPLE:
Node A:        [C=1]────send(C=1)────[C=2]────────────[C=5]
                              │                          ↑
Node B:    [C=1]──[C=2]──────receive──[C=3]──send(C=3)──│
                              (max(2,1)+1=3)     │       │
Node C:          [C=1]──────────────────────────receive──[C=5]
                                                 (max(1,3)+1=5)

PROPERTY:
  If A → B (A causally before B), then C(A) < C(B)  ✓
  But if C(A) < C(B), we CANNOT conclude A → B      ✗
  (They might be concurrent!)

LIMITATION: Lamport clocks give you a partial order.
  They can prove causality but not disprove it.
```

### Vector Clocks

```
Each node maintains a vector of counters [one per node].

Node A's clock: [A:_, B:_, C:_]
Node B's clock: [A:_, B:_, C:_]

RULES:
  Before each event on node X: increment X's entry
  When sending: include your full vector
  When receiving vector V: merge = max component-wise, then increment self

EXAMPLE (3 nodes):
Node A: [1,0,0] → [2,0,0] ──send──→ [3,0,0]
                                │
Node B: [0,1,0] ────────── receive ─→ [2,2,0] → [2,3,0] ──send──→ [2,4,0]
                          (max([2,0,0],[0,1,0])+B)    │
Node C: [0,0,1] → [0,0,2] ──────────────────── receive ─→ [2,4,3]
                                              (max([0,0,2],[2,4,0])+C)

COMPARING VECTOR CLOCKS:
  V1 ≤ V2 if ALL components of V1 ≤ corresponding components of V2
  V1 < V2 if V1 ≤ V2 AND V1 ≠ V2 → V1 happened before V2
  
  Neither V1 ≤ V2 nor V2 ≤ V1 → CONCURRENT (conflict!)

  [2,3,0] vs [0,0,3]:
  2>0 but 0<3 → CONCURRENT → need conflict resolution!

  [2,3,0] vs [3,4,1]:
  2<3, 3<4, 0<1 → [2,3,0] happened before [3,4,1] ✓
```

### Hybrid Logical Clocks (HLC)

```
Combines physical time + logical counter.
Used by CockroachDB, MongoDB, YugabyteDB.

HLC = (physical_time, logical_counter)

ADVANTAGES:
  - Preserves real-time ordering (when clocks are close)
  - Detects causality like logical clocks
  - Can be used as timestamps (human-readable)
  
COMPARISON:
  Lamport: simple, no conflict detection
  Vector: detects conflicts, size grows with nodes
  HLC: practical balance, bounded size, real-time ordering
```

---

## 4. Real Systems

| System | Clock Type | Why |
|--------|-----------|-----|
| **Amazon DynamoDB** | Vector clocks (original design) | Detect conflicting writes in multi-leader setup |
| **CockroachDB** | Hybrid Logical Clocks | Distributed SQL needs ordering + human-readable timestamps |
| **Google Spanner** | TrueTime (physical + uncertainty) | GPS/atomic clocks ensure bounded clock skew |
| **Riak** | Vector clocks → dotted version vectors | KV store with multi-writer conflict detection |
| **Cassandra** | Lamport timestamps (LWW) | Last-write-wins resolution, simple but lossy |

---

## 5. Practical Code

```javascript
// Lamport Clock implementation
class LamportClock {
  constructor() {
    this.counter = 0;
  }

  tick() {
    this.counter++;
    return this.counter;
  }

  send() {
    this.tick();
    return this.counter; // Include in message
  }

  receive(messageTimestamp) {
    this.counter = Math.max(this.counter, messageTimestamp) + 1;
    return this.counter;
  }
}

// Vector Clock implementation
class VectorClock {
  constructor(nodeId, allNodes) {
    this.nodeId = nodeId;
    this.clock = {};
    allNodes.forEach(n => this.clock[n] = 0);
  }

  tick() {
    this.clock[this.nodeId]++;
    return { ...this.clock };
  }

  send() {
    return this.tick();
  }

  receive(otherClock) {
    // Merge: take max of each component
    for (const node of Object.keys(this.clock)) {
      this.clock[node] = Math.max(this.clock[node], otherClock[node] || 0);
    }
    this.clock[this.nodeId]++;  // Increment self
    return { ...this.clock };
  }

  // Compare two vector clocks
  static compare(vc1, vc2) {
    let less = false, greater = false;

    const allKeys = new Set([...Object.keys(vc1), ...Object.keys(vc2)]);
    for (const key of allKeys) {
      const v1 = vc1[key] || 0;
      const v2 = vc2[key] || 0;
      if (v1 < v2) less = true;
      if (v1 > v2) greater = true;
    }

    if (less && !greater) return 'BEFORE';     // vc1 < vc2
    if (greater && !less) return 'AFTER';      // vc1 > vc2
    if (!less && !greater) return 'EQUAL';     // vc1 == vc2
    return 'CONCURRENT';                        // conflict!
  }
}

// Usage example: detecting concurrent writes
const nodeA = new VectorClock('A', ['A', 'B']);
const nodeB = new VectorClock('B', ['A', 'B']);

const v1 = nodeA.tick();  // A: {A:1, B:0}
const v2 = nodeB.tick();  // B: {A:0, B:1}

console.log(VectorClock.compare(v1, v2));
// → 'CONCURRENT' — both wrote without seeing each other's write!

// Now A receives B's write
nodeA.receive(v2);        // A: {A:2, B:1}
const v3 = nodeA.tick();  // A: {A:3, B:1}

console.log(VectorClock.compare(v2, v3));
// → 'BEFORE' — v2 happened before v3 (causal)
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Using physical timestamps for ordering | Clock skew → wrong order | Use logical or hybrid logical clocks |
| Lamport clocks for conflict detection | Lamport: if C(A) < C(B), doesn't mean A→B | Use vector clocks to detect concurrent writes |
| Vector clocks with too many nodes | Vector size = O(N nodes) → too large | Use dotted version vectors or limit to active writers |
| Last-write-wins without understanding data loss | LWW silently discards one concurrent write | Use CRDTs or application-level conflict resolution |
| Assuming causality when there is none | Two events with ordered timestamps aren't necessarily causal | Only message passing establishes causality |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Wall clocks: unreliable for ordering across machines  │
│  Lamport: simple counter, proves A→B but can't detect  │
│           concurrent events                             │
│  Vector: array of counters, detects concurrent writes!  │
│  HLC: physical time + logical counter (practical)       │
│  Compare vectors: all ≤ = before, mixed = CONCURRENT   │
│  Use for: conflict detection, causal ordering           │
│  Don't use for: human-readable timestamps (use HLC)     │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Node A has vector clock [3, 1, 0] and Node B has [1, 4, 2]. Are these events concurrent, or did one happen before the other?

2. Why can't Lamport clocks detect concurrent events? Give a concrete example.

3. Google Spanner uses GPS + atomic clocks instead of logical clocks. What advantage does this give? What's the trade-off?

4. In a 1000-node cluster, why are standard vector clocks impractical? What alternatives exist?

---

## 9. Answer Key

1. **Concurrent**: A=[3,1,0] vs B=[1,4,2]. A has component 3>1 (A's entry), but B has components 4>1 and 2>0. Neither is ≤ the other in ALL components → CONCURRENT. These writes conflict and need resolution (LWW, CRDT, or manual merge).

2. **Lamport limitation**: Node A: counter=5, Node B: counter=6. Does B happen after A? NOT NECESSARILY. B might have incremented independently without ever seeing A's message. Lamport guarantee: if A→B (causally) then C(A) < C(B). But C(A) < C(B) does NOT imply A→B. Vector clocks solve this: if [3,0] vs [0,4] → concurrent (no causal link).

3. **Spanner's TrueTime**: Returns an interval [earliest, latest] for current time. Spanner waits for the uncertainty interval to pass before committing → guarantees external consistency (if commit A returns before commit B starts, then A's timestamp < B's). **Advantage**: real-time ordering, linearizability. **Trade-off**: requires expensive GPS/atomic clock hardware in every data center, commit latency includes uncertainty wait (typically 7ms).

4. **Vector clocks at 1000 nodes**: each clock is a 1000-element array. Every message carries a 1000-element vector. Storage and bandwidth overhead is O(N) per event. **Alternatives**: (a) Dotted version vectors (only track active writers, not all nodes). (b) Interval tree clocks (dynamic, grows/shrinks as needed). (c) Hybrid logical clocks (fixed 2-tuple regardless of node count). (d) Limit vector clock to the N servers responsible for that key (not all 1000).
