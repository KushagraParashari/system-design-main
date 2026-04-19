# 🔀 Conflict Resolution

---

## 1. Simple Explanation

When multiple nodes accept writes independently (multi-leader, leaderless replication), they can produce **conflicting versions** of the same data. Conflict resolution determines which version wins — or how to merge them.

```
THE PROBLEM:
  Node A (US):   user.name = "Alice Smith"
  Node B (EU):   user.name = "Alice Jones"   (concurrent update)
  
  Both writes happen at the same time.
  When nodes sync, which version is correct?
  
  → Last-Write-Wins? (lose one update)
  → Merge? (how do you merge names?)
  → Ask the user? (bad UX at scale)
  → CRDTs? (automatic, conflict-free)
```

---

## 2. Real-World Analogy

**Two people editing a Google Doc offline**: Alice changes paragraph 1 on her laptop. Bob changes the same paragraph on his tablet. When both go online, Google Docs must reconcile. Options: keep Alice's version (loses Bob's work), keep Bob's, or intelligently merge both edits. Google Docs uses Operational Transform to merge. This is conflict resolution.

---

## 3. Technical Deep Dive

### Resolution Strategies

```
1. LAST-WRITE-WINS (LWW)
   Each write has a timestamp. Highest timestamp wins.
   ✅ Simple, deterministic
   ❌ Loses data silently (one write is discarded)
   ❌ Depends on clock accuracy (clock skew → wrong winner)
   Used by: Cassandra, DynamoDB (default)

2. APPLICATION-LEVEL RESOLUTION
   Store ALL conflicting versions ("siblings").
   Application code decides how to merge.
   ✅ Most flexible, business-logic-aware
   ❌ Complex application code
   ❌ Users may see "please resolve this conflict" UI
   Used by: Riak (returns siblings to client)

3. OPERATIONAL TRANSFORM (OT)
   Track operations (insert, delete) instead of state.
   Transform concurrent operations to be compatible.
   ✅ Works for collaborative editing
   ❌ Very complex to implement correctly
   ❌ Requires central server for ordering
   Used by: Google Docs

4. CRDTs (Conflict-free Replicated Data Types)
   Data structures that mathematically guarantee convergence.
   Any order of operations produces the same result.
   ✅ Automatic merge, no coordination needed
   ❌ Limited to specific data types
   ❌ Can grow in size (tombstones, metadata)
   Used by: Redis (CRDT-based), Figma, Apple Notes
```

### CRDT Types

```
G-COUNTER (Grow-only Counter):
  Each node maintains its own counter.
  Value = sum of all node counters.
  Never conflicts because you only add.

  Node A: [A:5, B:0, C:0] → total = 5
  Node B: [A:0, B:3, C:0] → total = 3
  
  Merge: [A:5, B:3, C:0] → total = 8 ✓

PN-COUNTER (Positive-Negative Counter):
  Two G-Counters: one for increments, one for decrements.
  Value = sum(increments) - sum(decrements)

G-SET (Grow-only Set):
  Only add elements, never remove.
  Merge = union of all sets.
  
  Node A: {a, b}     Node B: {b, c}
  Merge:  {a, b, c}  ✓  No conflicts!

OR-SET (Observed-Remove Set):
  Add AND remove supported.
  Each add gets a unique tag.
  Remove only removes observed tags.
  Re-add after remove works correctly.

LWW-REGISTER (Last-Writer-Wins Register):
  Each write has a timestamp.
  Merge picks the highest timestamp.
  Simple but loses data.

LWW-MAP:
  Map where each key is an LWW-Register.
  Useful for JSON-like objects.
```

### Version Vectors for Conflict Detection

```
Version vectors (like vector clocks) detect WHEN conflicts exist:

Node A writes key "x": version = [A:1, B:0]
Node B writes key "x": version = [A:0, B:1]

On sync:
  Compare: [A:1, B:0] vs [A:0, B:1]
  A has higher A-component. B has higher B-component.
  → CONCURRENT → CONFLICT DETECTED

  Resolution:
  - LWW: pick higher timestamp → silently lose one
  - Siblings: store both, let app decide
  - CRDT: merge automatically

If [A:2, B:1] vs [A:1, B:1]:
  First dominates in ALL components → no conflict, first wins.
```

---

## 4. Real Systems

| System | Strategy | Details |
|--------|----------|---------|
| **Cassandra** | Last-Write-Wins (LWW) | Timestamp-based, clock skew can cause data loss |
| **DynamoDB** | LWW by default, conditional writes optional | `ConditionExpression` prevents blind overwrites |
| **Riak** | Siblings + application resolution | Returns all conflicting versions to client |
| **Google Docs** | Operational Transform | Server orders operations, transforms for consistency |
| **Figma** | CRDTs | Real-time design collaboration without conflicts |
| **Apple Notes** | CRDTs | Offline editing on multiple devices, auto-merge on sync |
| **Redis** | CRDTs (CRDB for active-active) | G-Counter, OR-Set for cross-datacenter replication |

---

## 5. Practical Code

```javascript
// G-Counter CRDT implementation
class GCounter {
  constructor(nodeId) {
    this.nodeId = nodeId;
    this.counts = {};
  }

  increment(amount = 1) {
    this.counts[this.nodeId] = (this.counts[this.nodeId] || 0) + amount;
  }

  value() {
    return Object.values(this.counts).reduce((sum, v) => sum + v, 0);
  }

  merge(other) {
    const merged = new GCounter(this.nodeId);
    const allNodes = new Set([...Object.keys(this.counts), ...Object.keys(other.counts)]);
    for (const node of allNodes) {
      merged.counts[node] = Math.max(this.counts[node] || 0, other.counts[node] || 0);
    }
    return merged;
  }
}

// Usage: distributed page view counter
const counterA = new GCounter('server-us');
const counterB = new GCounter('server-eu');

counterA.increment();  // US visitor
counterA.increment();  // US visitor
counterB.increment();  // EU visitor

console.log(counterA.value()); // 2
console.log(counterB.value()); // 1

// Sync — merge produces correct total
const merged = counterA.merge(counterB);
console.log(merged.value()); // 3 ✓ (no data lost!)


// OR-Set CRDT (add + remove support)
class ORSet {
  constructor() {
    this.elements = new Map(); // value → Set of unique tags
    this.tombstones = new Set(); // removed tags
    this.tagCounter = 0;
  }

  add(value) {
    const tag = `${Date.now()}-${++this.tagCounter}`;
    if (!this.elements.has(value)) {
      this.elements.set(value, new Set());
    }
    this.elements.get(value).add(tag);
  }

  remove(value) {
    const tags = this.elements.get(value);
    if (tags) {
      for (const tag of tags) {
        this.tombstones.add(tag);
      }
      this.elements.delete(value);
    }
  }

  has(value) {
    const tags = this.elements.get(value);
    if (!tags) return false;
    // Value exists if it has any non-tombstoned tags
    for (const tag of tags) {
      if (!this.tombstones.has(tag)) return true;
    }
    return false;
  }

  values() {
    const result = [];
    for (const [value, tags] of this.elements) {
      for (const tag of tags) {
        if (!this.tombstones.has(tag)) {
          result.push(value);
          break;
        }
      }
    }
    return result;
  }
}

// LWW-Register for simple value resolution
class LWWRegister {
  constructor() {
    this.value = null;
    this.timestamp = 0;
  }

  set(value, timestamp = Date.now()) {
    if (timestamp > this.timestamp) {
      this.value = value;
      this.timestamp = timestamp;
    }
  }

  merge(other) {
    if (other.timestamp > this.timestamp) {
      this.value = other.value;
      this.timestamp = other.timestamp;
    }
  }
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Using LWW without considering data loss | Silently discards one concurrent write | Use CRDTs or application-level merge for important data |
| Relying on wall clock for LWW | Clock skew → "wrong" write wins | Use logical timestamps or HLC for ordering |
| Not handling tombstones in CRDTs | Deleted items reappear after sync | Track tombstones (remove markers) with GC lifecycle |
| CRDTs for complex business logic | CRDTs work for counters/sets, not for "transfer $100" | Use saga pattern or coordination for complex operations |
| Ignoring the conflict window | "Conflicts are rare" → until they're not | Design for conflicts from day one in multi-writer systems |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  LWW: simple, loses data (Cassandra, DynamoDB)          │
│  Siblings: keep all versions, app resolves (Riak)       │
│  OT: operation transforms for collab editing (GDocs)    │
│  CRDTs: math-guaranteed convergence, no coordination    │
│  G-Counter: grow-only, merge = max per node             │
│  OR-Set: add+remove, uses unique tags                   │
│  Version vectors detect conflicts                        │
│  Choose based on: data importance vs simplicity          │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Cassandra uses Last-Write-Wins. Explain a scenario where this causes data loss. How would you prevent it for a banking application?

2. Implement a distributed "likes" counter using a G-Counter CRDT. Why is a simple integer counter insufficient?

3. Node A adds item "X" to a set. Concurrently, Node B removes item "X". After sync, should "X" be in the set? How do different CRDTs handle this?

4. Why does Google Docs use Operational Transform instead of CRDTs? What are the trade-offs?

---

## 9. Answer Key

1. **LWW data loss**: User on phone (clock: 12:00:00) updates email to "new@mail.com". User on laptop (clock: 11:59:58, 2 seconds behind) updates phone number. LWW keeps the PHONE update (higher timestamp) and silently loses the LAPTOP update — phone number change is gone. **Banking fix**: never use LWW for financial data. Use conditional writes (compare-and-swap), optimistic locking with version numbers, or transactions. DynamoDB: use `ConditionExpression` to reject stale writes.

2. **Why simple counter fails**: Server A: counter=100, increment → 101. Server B: counter=100, increment → 101. Sync: both say 101. Actual should be 102 — lost 1 increment! **G-Counter fix**: A tracks its own increments [A:1]. B tracks [B:1]. Merge: [A:1, B:1] = total 2. No data loss regardless of sync order.

3. **Add-remove conflict**: This is the "add wins vs remove wins" dilemma. **G-Set** (no remove): X stays forever. **LWW-Set**: depends on timestamps — whichever happened "later" wins. **OR-Set (add-wins)**: the add has a new unique tag that wasn't observed by the remove → X stays in the set. This is the most intuitive behavior for users ("I just added it, why is it gone?"). Different CRDTs make different choices; OR-Set's "add-wins" is most common.

4. **Google Docs uses OT** because: (a) OT was invented first (1989, CRDTs came later ~2011). (b) OT produces smaller operational payloads (insert char at position 5 vs CRDT metadata per character). (c) Google Docs has a central server for ordering operations — OT's main weakness (needs central ordering) is not a problem. **CRDTs would work** (Figma uses them) but require more metadata storage. **Trade-off**: OT = smaller messages but needs central server; CRDTs = larger metadata but fully decentralized (works offline better).
