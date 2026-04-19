# 🔺 CAP Theorem — Consistency, Availability, Partition Tolerance

---

## 1. Simple Explanation (Beginner Level)

The CAP Theorem states that a distributed system can only guarantee **two out of three** properties at the same time:

- **C**onsistency — Every read receives the most recent write (all nodes have the same data)
- **A**vailability — Every request receives a response (even if it might be stale)
- **P**artition Tolerance — The system continues to operate despite network failures between nodes

```
           THE CAP TRIANGLE
           
              Consistency
                 /\
                /  \
               / CP \       CP = Consistent + Partition Tolerant
              /      \           (sacrifice Availability)
             /________\          Example: MongoDB, HBase
            /\        /\
           /  \  CA  /  \
          /    \    /    \   CA = Consistent + Available
         / AP   \  /      \       (sacrifice Partition Tolerance)
        /________\/________\      Example: PostgreSQL (single node)
     Availability    Partition
                     Tolerance

  ┌─────────────────────────────────────────────────────┐
  │  IN THE REAL WORLD:                                 │
  │  Network partitions WILL happen (cables cut, cloud  │
  │  AZ goes down, DNS fails). So you MUST tolerate     │
  │  partitions. The real choice is: CP or AP?           │
  │                                                     │
  │  CP → Refuse to serve stale data (return errors)    │
  │  AP → Serve potentially stale data (stay available) │
  └─────────────────────────────────────────────────────┘
```

**Why can't you have all three?** Because when a network partition happens (nodes can't communicate), you must choose:
- **Respond with potentially stale data** → You kept Availability but lost Consistency
- **Wait/refuse until nodes sync** → You kept Consistency but lost Availability

---

## 2. Real-World Analogy

### The Two Bank Branches

Imagine a bank with two branches, and the phone line between them goes down (partition).

A customer walks into **Branch A** and deposits $1000. The phone is down, so **Branch B** doesn't know about this deposit.

Now the customer's spouse walks into **Branch B** and asks: "What's our balance?"

**CP choice**: Branch B says "Sorry, I can't give you your balance right now because I can't confirm with Branch A. Please try later." (Consistent, but not available)

**AP choice**: Branch B says "Your balance is $5,000" (the old balance, not the $6,000 it should be). The customer gets an answer immediately, but it's stale. (Available, but not consistent)

| Analogy Component | CAP Property |
|---|---|
| Both branches show exact same balance | **Consistency** |
| Customer always gets an answer | **Availability** |
| System works even if phone line is cut | **Partition Tolerance** |
| Phone line goes down (network split) | **Network Partition** |
| Branch says "come back later" | **CP system** |
| Branch gives old balance | **AP system** |

---

## 3. Technical Working (Step-by-Step)

### What Each Property REALLY Means

#### Consistency (Linearizability)

```
Strong Consistency:
                                                    
  T=0   Client A writes X = 5 to Node 1
  T=1   Node 1 replicates to Node 2 and Node 3
  T=2   Client B reads X from Node 3 → gets 5 ✅
  
  EVERY read, from ANY node, ALWAYS returns the latest write.
  As if there's only one copy of the data.
  
  Implementation: All writes must be acknowledged by ALL (or majority)
  nodes before returning success.
  
  ┌────────┐    Write X=5    ┌────────┐
  │Client A│────────────────►│ Node 1 │──────┐
  └────────┘                 └────────┘      │ Wait for
                                             │ majority ACK
                             ┌────────┐      │
                             │ Node 2 │◄─────┤
                             └───┬────┘      │
                                 │ ACK ──────┤
                             ┌────────┐      │
                             │ Node 3 │◄─────┘
                             └───┬────┘
                                 │ ACK
  Client A gets "success" ONLY after 2/3 nodes confirm
```

#### Availability

```
Available System:
                                                    
  Client sends request → System ALWAYS responds
  (even if some nodes are down)
  
  ┌────────┐    Request     ┌────────┐
  │ Client │───────────────►│ Node 1 │  ← DOWN!
  └────┬───┘                └────────┘
       │                    
       │     Redirect       ┌────────┐
       └───────────────────►│ Node 2 │──► Response! ✅
                            └────────┘
  
  An available system never refuses a request
  (may serve stale data, but always answers)
  
  NOT available:
  ┌────────┐    Request     ┌────────┐
  │ Client │───────────────►│ Node 1 │  ← "I can't serve you
  └────────┘                └────────┘    right now, I'm not
                                          sure if my data is
                                          current" → ERROR 503
```

#### Partition Tolerance

```
Network Partition — Nodes can't talk to each other:

  ┌────────────────┐              ┌────────────────┐
  │   Partition A  │     ✗ ✗ ✗   │   Partition B  │
  │                │    NETWORK   │                │
  │  ┌──────────┐  │    BROKEN    │  ┌──────────┐  │
  │  │  Node 1  │  │◄────✗──────►│  │  Node 3  │  │
  │  │  Node 2  │  │              │  │  Node 4  │  │
  │  └──────────┘  │              │  └──────────┘  │
  │                │              │                │
  └────────────────┘              └────────────────┘
  
  Causes of partitions:
  ├── Network cable cut
  ├── Switch/router failure
  ├── Cloud AZ outage
  ├── DNS resolution failure
  ├── Firewall misconfiguration
  └── Software bug (process crash)
  
  A partition-tolerant system continues to function
  even when some nodes can't communicate.
```

### Why You MUST Choose — The Proof

```
SCENARIO: 2 Nodes, Network Partition

  ┌────────┐                    ┌────────┐
  │ Node A │ ────── ✗ ──────── │ Node B │
  │ X = 5  │  (can't talk)     │ X = 5  │
  └────────┘                    └────────┘

Client writes X = 10 to Node A:
  ┌────────┐                    ┌────────┐
  │ Node A │ ────── ✗ ──────── │ Node B │
  │ X = 10 │  (can't replicate) │ X = 5  │
  └────────┘                    └────────┘

NOW: Client reads X from Node B.
     What does Node B return?

OPTION 1 (Consistency — CP):
  Node B says: "I can't answer. I might be stale."
  → CONSISTENT (refused rather than return wrong data)
  → NOT AVAILABLE (client got an error)

OPTION 2 (Availability — AP):
  Node B says: "X = 5"
  → AVAILABLE (client got a response)  
  → NOT CONSISTENT (X is actually 10!)

OPTION 3 (Both C and A):
  Node B says: "X = 10" correctly
  → IMPOSSIBLE! Node B has no way to know about X=10
     because the network is partitioned!

THIS IS WHY YOU CAN'T HAVE ALL THREE.
```

### CP Systems — Consistency + Partition Tolerance

```
CP System Behavior During Partition:

  ┌────────────┐          ┌────────────┐
  │  Primary   │ ── ✗ ──  │  Replica   │
  │  (Node A)  │          │  (Node B)  │
  └─────┬──────┘          └─────┬──────┘
        │                       │
  Write requests → ✅ Accepted  │ Read requests → ❌ REJECTED
  (if majority quorum met)      │ "Service unavailable"
                                │ (can't guarantee consistency)

  Examples of CP systems:
  ├── MongoDB (default config with majority write concern)
  ├── HBase
  ├── Redis Cluster (keys on unreachable master → error)
  ├── ZooKeeper (coordination service, correctness > availability)
  └── etcd (Kubernetes config store — must be consistent)

  When to choose CP:
  ├── Financial transactions (bank transfers)
  ├── Inventory management (can't oversell)
  ├── Leader election / distributed locks
  ├── Configuration management (all nodes must see same config)
  └── Any situation where WRONG data is worse than NO data
```

### AP Systems — Availability + Partition Tolerance

```
AP System Behavior During Partition:

  ┌────────────┐          ┌────────────┐
  │   Node A   │ ── ✗ ──  │   Node B   │
  └─────┬──────┘          └─────┬──────┘
        │                       │
  Write to A → ✅ Accepted       Read from B → ✅ Returns data
  "X = 10"                      "X = 5" (stale, but available!)
        │                       │
        │  After partition heals:
        │  ────── SYNC ──────►  │
        │  Conflict resolution  │
        │  (last-write-wins or  │
        │   vector clocks)      │

  Examples of AP systems:
  ├── Cassandra (tunable, defaults to AP)
  ├── DynamoDB (eventually consistent reads)
  ├── CouchDB (multi-master, conflict resolution)
  ├── Riak (vector clocks for conflict resolution)
  └── DNS (serves cached/stale records during partition)

  When to choose AP:
  ├── Social media feeds (stale post counts are okay)
  ├── Shopping cart (always let user add items)
  ├── Metrics / analytics (approximate counts are fine)
  ├── CDN content (serve stale cached content)
  └── Any situation where STALE data is better than NO data
```

### CA Systems — Consistency + Availability (No Partition Tolerance)

```
CA = Works perfectly... until the network has an issue

  ┌────────────┐
  │  Single    │  ← No network to partition!
  │  Node DB   │     
  │ PostgreSQL │  ← Consistent (one copy of data)
  │            │  ← Available (always responds)
  └────────────┘  ← NOT partition tolerant (single machine)

  CA systems exist, but only as single-node systems.
  In a distributed system, partitions WILL happen,
  so CA is not a practical choice at scale.
  
  Examples:
  ├── Single-node PostgreSQL
  ├── Single-node MySQL
  ├── SQLite
  └── Any non-replicated database

  In practice, "CA" means "not distributed."
  Once you replicate, you must choose CP or AP.
```

### Real-World Database Classification

| Database | Default Mode | Consistency Model | Notes |
|---|---|---|---|
| **PostgreSQL** (single) | CA | Strong | Not distributed; single node is CA |
| **PostgreSQL** (replicated) | CP | Strong | Sync replica = CP. Async = eventual |
| **MongoDB** | CP | Strong (majority) | With `w:majority, r:majority` = linearizable |
| **Cassandra** | AP | Eventual | Tunable: `QUORUM` reads/writes = stronger |
| **DynamoDB** | AP | Eventual | `ConsistentRead: true` = strong (single region) |
| **Redis** (single) | CA | Strong | Single node, no partition tolerance |
| **Redis Cluster** | CP | Strong | Fails shard if master unreachable |
| **CockroachDB** | CP | Strong | Serializable by default, sacrifices availability |
| **Riak** | AP | Eventual | Vector clocks for conflict resolution |
| **Google Spanner** | CP | Strong | TrueTime makes global consistency possible |

### The PACELC Theorem — Beyond CAP

CAP only tells you what happens **during a partition**. But what about normal operation?

```
PACELC: If (P)artition → choose (A) or (C)
        Else (normal) → choose (L)atency or (C)onsistency

  ┌─────────────────────────────────────────────────────────┐
  │                    PACELC THEOREM                       │
  │                                                         │
  │  During Partition:          During Normal Operation:     │
  │  ┌─────────────────┐       ┌────────────────────────┐   │
  │  │ Choose A or C   │       │ Choose L or C           │   │
  │  │                 │       │                         │   │
  │  │ A = Available   │       │ L = Low Latency         │   │
  │  │ C = Consistent  │       │ C = Consistent          │   │
  │  └─────────────────┘       └────────────────────────┘   │
  │                                                         │
  │  Examples:                                              │
  │  ├── DynamoDB: PA/EL (Available + Low latency)          │
  │  │   → Prioritizes speed always                         │
  │  │                                                      │
  │  ├── Cassandra: PA/EL (Available + Low latency)         │
  │  │   → Fast everywhere, eventual consistency            │
  │  │                                                      │
  │  ├── MongoDB: PC/EC (Consistent always)                 │
  │  │   → Correctness over speed                           │
  │  │                                                      │
  │  ├── Google Spanner: PC/EC (Consistent, higher latency) │
  │  │   → Global strong consistency, pays latency cost     │
  │  │                                                      │
  │  └── CockroachDB: PC/EC (Consistent always)             │
  │      → Serializable, willing to be slower               │
  │                                                         │
  └─────────────────────────────────────────────────────────┘
```

### Consistency Spectrum — It's Not Binary

```
  Weakest ◄────────────────────────────────────────────► Strongest

  ┌──────────┬──────────────┬───────────────┬──────────────┐
  │ Eventual │   Causal     │   Sequential  │  Linearizable│
  │          │ Consistency  │  Consistency   │ (Strong)     │
  └──────────┴──────────────┴───────────────┴──────────────┘

  Eventual:        "All replicas will EVENTUALLY have the same data"
                   No guarantees on WHEN. Could be milliseconds or minutes.
                   Example: DNS propagation, social media like counts

  Causal:          "If event A caused event B, everyone sees A before B"
                   Example: A reply to a comment always appears after the comment
                   
  Sequential:      "All nodes see operations in the SAME order"
                   Example: All users see chat messages in the same sequence

  Linearizable:    "Acts as if there's only ONE copy of the data"
                   The strictest. Every read returns the most recent write.
                   Example: Bank account balance
```

### How Companies Choose — Decision Framework

```
┌──────────────────────────────────────────────────────────────┐
│         CHOOSING CP vs AP — Decision Tree                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  "What happens if a user sees STALE data?"                   │
│                                                              │
│  ├── "Money is lost or safety is compromised"                │
│  │   → CP (Consistency) — Banking, inventory, medical       │
│  │                                                           │
│  ├── "User experience is slightly degraded but acceptable"   │
│  │   → AP (Availability) — Social feeds, analytics, cache   │
│  │                                                           │
│  └── "Depends on the feature"                                │
│      → Use BOTH! Different parts of your system can          │
│        make different choices:                                │
│                                                              │
│        ┌─────────────────────┬──────────────────────┐        │
│        │   CP (Must be right)│   AP (Must be fast)  │        │
│        ├─────────────────────┼──────────────────────┤        │
│        │ Payment processing  │ Product catalog      │        │
│        │ Inventory count     │ User profiles        │        │
│        │ Account balance     │ Search results       │        │
│        │ Order status        │ Recommendations      │        │
│        │ Seat reservations   │ Analytics dashboard  │        │
│        │ Auth/permissions    │ Notification counts  │        │
│        └─────────────────────┴──────────────────────┘        │
│                                                              │
│  MOST real systems use BOTH strategies for different data!   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Company | Choice | Why |
|---|---|---|
| **Amazon (DynamoDB)** | AP | Shopping cart must ALWAYS work. "Never lose a cart item." Stale data is better than failed add-to-cart |
| **Google (Spanner)** | CP | Financial and ad data must be globally consistent. TrueTime achieves this with atomic clocks |
| **Netflix** | AP | Show listings can be slightly stale. Availability = users can always browse and watch |
| **Uber** | Mixed | Ride matching = CP (can't assign one driver to two riders). Map positions = AP (slightly stale is fine) |
| **Slack** | CP for messages | Messages must arrive in order and not be lost. Uses MySQL with strong consistency |
| **Twitter** | AP for timeline | Timeline can show slightly stale follower counts. Availability > perfect accuracy |
| **MongoDB Atlas** | CP (default) | `writeConcern: majority` ensures writes are durable across replicas before ACK |
| **Cassandra at Apple** | AP | 100K+ Cassandra nodes. Availability is critical for iMessage, Siri, Maps |

---

## 5. Practical Example

### Demonstrating CP vs AP Behavior (Node.js)

```javascript
// cap-demo.js — Simulating CAP theorem trade-offs

// ===== Simulated distributed nodes =====
class Node {
  constructor(name) {
    this.name = name;
    this.data = {};
    this.isReachable = true;
    this.peers = [];
  }

  addPeer(peer) {
    this.peers.push(peer);
    peer.peers.push(this);
  }

  // Simulate network partition
  partition() {
    this.isReachable = false;
    console.log(`⚡ ${this.name} is PARTITIONED (can't reach peers)`);
  }

  heal() {
    this.isReachable = true;
    console.log(`✅ ${this.name} partition HEALED`);
  }
}

// ===== CP System: Consistency + Partition Tolerance =====
class CPSystem {
  constructor(nodes) {
    this.nodes = nodes;
    this.quorumSize = Math.floor(nodes.length / 2) + 1; // majority
  }

  async write(key, value) {
    const reachable = this.nodes.filter(n => n.isReachable);

    // CP: Require MAJORITY of nodes to acknowledge
    if (reachable.length < this.quorumSize) {
      throw new Error(
        `WRITE REFUSED: Only ${reachable.length}/${this.nodes.length} nodes reachable. ` +
        `Need ${this.quorumSize} for quorum. System is CONSISTENT but NOT AVAILABLE.`
      );
    }

    // Write to all reachable nodes
    for (const node of reachable) {
      node.data[key] = { value, timestamp: Date.now() };
    }

    console.log(`[CP] WRITE ${key}=${value} — Acknowledged by ${reachable.length} nodes ✅`);
    return { success: true, nodesWritten: reachable.length };
  }

  async read(key) {
    const reachable = this.nodes.filter(n => n.isReachable);

    // CP: Require MAJORITY for read too (quorum read)
    if (reachable.length < this.quorumSize) {
      throw new Error(
        `READ REFUSED: Cannot guarantee consistency. ` +
        `Only ${reachable.length}/${this.nodes.length} nodes reachable.`
      );
    }

    // Read from all reachable, return latest value
    const values = reachable
      .map(n => n.data[key])
      .filter(Boolean)
      .sort((a, b) => b.timestamp - a.timestamp);

    const result = values[0]?.value ?? null;
    console.log(`[CP] READ ${key} = ${result} (quorum verified) ✅`);
    return result;
  }
}

// ===== AP System: Availability + Partition Tolerance =====
class APSystem {
  constructor(nodes) {
    this.nodes = nodes;
  }

  async write(key, value) {
    // AP: Write to ANY available node — always succeeds
    const reachable = this.nodes.filter(n => n.isReachable);

    if (reachable.length === 0) {
      throw new Error('ALL nodes are down (not a CAP issue, just total failure)');
    }

    // Write to first available node
    const node = reachable[0];
    node.data[key] = { value, timestamp: Date.now() };

    console.log(`[AP] WRITE ${key}=${value} to ${node.name} ✅ (may not reach all nodes)`);

    // Background replication (best effort, may fail during partition)
    for (const peer of node.peers) {
      if (peer.isReachable) {
        peer.data[key] = { value, timestamp: Date.now() };
      } else {
        console.log(`[AP] ⚠️  Could not replicate to ${peer.name} (partitioned)`);
      }
    }

    return { success: true };
  }

  async read(key) {
    // AP: Read from ANY available node — always responds
    const reachable = this.nodes.filter(n => n.isReachable);

    if (reachable.length === 0) {
      throw new Error('ALL nodes are down');
    }

    // Return data from first available node (might be STALE!)
    const node = reachable[0];
    const result = node.data[key]?.value ?? null;

    console.log(`[AP] READ ${key} = ${result} from ${node.name} (may be stale!) ✅`);
    return result;
  }
}

// ===== Demo: CP vs AP behavior during partition =====
async function demo() {
  console.log('='.repeat(60));
  console.log('  CAP Theorem Demo: CP vs AP during Network Partition');
  console.log('='.repeat(60));

  // Setup 3 nodes
  const cpNodes = [new Node('CP-A'), new Node('CP-B'), new Node('CP-C')];
  cpNodes[0].addPeer(cpNodes[1]);
  cpNodes[0].addPeer(cpNodes[2]);
  const cp = new CPSystem(cpNodes);

  const apNodes = [new Node('AP-A'), new Node('AP-B'), new Node('AP-C')];
  apNodes[0].addPeer(apNodes[1]);
  apNodes[0].addPeer(apNodes[2]);
  const ap = new APSystem(apNodes);

  // Normal operation — both work fine
  console.log('\n--- Normal Operation (no partition) ---');
  await cp.write('user:1', 'Alice');
  await cp.read('user:1');
  await ap.write('user:1', 'Alice');
  await ap.read('user:1');

  // Simulate partition — 2 of 3 nodes go down
  console.log('\n--- Network Partition (2 of 3 nodes unreachable) ---');
  cpNodes[1].partition();
  cpNodes[2].partition();
  apNodes[1].partition();
  apNodes[2].partition();

  // CP system REFUSES to serve (consistent but unavailable)
  try {
    await cp.write('user:2', 'Bob');
  } catch (err) {
    console.log(`[CP] ❌ ${err.message}`);
  }

  // AP system SERVES (available but possibly inconsistent)
  await ap.write('user:2', 'Bob');
  await ap.read('user:2');

  // Heal partition
  console.log('\n--- Partition Healed ---');
  cpNodes[1].heal();
  cpNodes[2].heal();
  apNodes[1].heal();
  apNodes[2].heal();

  // After healing, AP system nodes may have different data
  console.log(`\nAP Node data after partition:`);
  apNodes.forEach(n => {
    console.log(`  ${n.name}: user:2 = ${n.data['user:2']?.value ?? 'NOT FOUND'}`);
  });
  // AP-A has "Bob", but AP-B and AP-C don't! → Inconsistency!

  console.log('\n' + '='.repeat(60));
  console.log('  CP: Refused to serve during partition (safe but unavailable)');
  console.log('  AP: Always served but has inconsistent data across nodes');
  console.log('='.repeat(60));
}

demo();
```

### Tunable Consistency in Practice (Cassandra-style)

```javascript
// tunable-consistency.js — Like Cassandra's consistency levels
class TunableConsistencyDB {
  constructor(nodes) {
    this.nodes = nodes;
    this.replicationFactor = nodes.length;
  }

  /**
   * Tunable consistency:
   * - ONE: Write/Read from 1 node (fastest, least consistent)
   * - QUORUM: Write/Read from majority (balanced)
   * - ALL: Write/Read from all nodes (slowest, most consistent)
   * 
   * Rule: R + W > N guarantees strong consistency
   * R = read replicas, W = write replicas, N = total replicas
   */
  async write(key, value, consistencyLevel = 'QUORUM') {
    const reachable = this.nodes.filter(n => n.isReachable);
    const required = this.getRequired(consistencyLevel);

    if (reachable.length < required) {
      throw new Error(`Need ${required} nodes, only ${reachable.length} reachable`);
    }

    const writeNodes = reachable.slice(0, required);
    const timestamp = Date.now();

    for (const node of writeNodes) {
      node.data[key] = { value, timestamp };
    }

    console.log(`WRITE ${key}=${value} [${consistencyLevel}] → ${writeNodes.length} nodes`);
    return { success: true, nodesWritten: writeNodes.length };
  }

  async read(key, consistencyLevel = 'QUORUM') {
    const reachable = this.nodes.filter(n => n.isReachable);
    const required = this.getRequired(consistencyLevel);

    if (reachable.length < required) {
      throw new Error(`Need ${required} nodes, only ${reachable.length} reachable`);
    }

    const readNodes = reachable.slice(0, required);
    const values = readNodes
      .map(n => n.data[key])
      .filter(Boolean)
      .sort((a, b) => b.timestamp - a.timestamp);

    const result = values[0]?.value ?? null;
    console.log(`READ ${key}=${result} [${consistencyLevel}] ← ${readNodes.length} nodes`);
    return result;
  }

  getRequired(level) {
    const N = this.replicationFactor;
    switch (level) {
      case 'ONE':     return 1;
      case 'QUORUM':  return Math.floor(N / 2) + 1;
      case 'ALL':     return N;
      default:        return Math.floor(N / 2) + 1;
    }
  }
}

// Usage:
// Write with QUORUM, Read with QUORUM → Strong consistency (R + W > N)
// Write with ONE, Read with ONE → Eventually consistent (fast!)
// Write with ALL, Read with ONE → Strong consistency (but slow writes)
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| "CAP says I can only pick 2 of 3" | In practice, partitions WILL happen, so you choose between CP and AP. CA only applies to single-node systems |
| "MongoDB is CP so reads are always consistent" | Only with `readConcern: majority` AND `writeConcern: majority`. Default config can return stale reads |
| "Our app doesn't need to worry about CAP" | If you use any replication or distributed database, CAP applies to you |
| "We chose AP so our data will be wrong forever" | AP = EVENTUALLY consistent. Data syncs after partition heals. It's not permanent inconsistency |
| "Strong consistency means slow" | Google Spanner achieves global strong consistency with <10ms latency using atomic clocks |
| Applying one consistency model to entire system | Different data has different requirements. Bank balance = CP. Like counts = AP |
| "CAP tells me everything about my database" | CAP is simplified. PACELC adds latency trade-offs during normal operation |
| "Eventual consistency means data might never sync" | "Eventually" means "given enough time with no new writes, all replicas converge." It WILL sync |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────────┐
│                  CAP THEOREM CHEAT SHEET                     │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  C = Consistency:  All reads return the latest write         │
│  A = Availability: Every request gets a response             │
│  P = Partition Tolerance: System works despite network       │
│                           splits                             │
│                                                              │
│  YOU MUST CHOOSE (partitions are inevitable):                │
│  ├── CP: Consistent + Partition Tolerant                     │
│  │   "I'd rather return an ERROR than WRONG data"            │
│  │   Examples: MongoDB, HBase, ZooKeeper, etcd               │
│  │                                                           │
│  ├── AP: Available + Partition Tolerant                      │
│  │   "I'd rather return STALE data than NO data"             │
│  │   Examples: Cassandra, DynamoDB, CouchDB, DNS             │
│  │                                                           │
│  └── CA: Only single-node (PostgreSQL, MySQL standalone)     │
│                                                              │
│  PACELC extends CAP:                                         │
│  "During Partition → A or C, Else → Latency or Consistency" │
│                                                              │
│  REAL SYSTEMS use both CP and AP for different data!         │
│  Payment = CP | Social feed = AP | Auth = CP | Search = AP  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Amazon's shopping cart uses DynamoDB (AP). A customer adds an item, but due to a partition, it doesn't replicate. After the partition heals, they see the item AND a duplicate. How does DynamoDB resolve this?**
2. **Your system uses MongoDB with default settings. During a network partition, a read goes to a secondary that hasn't received the latest write. Is your system behaving as CP or AP at this moment? How do you make it truly CP?**
3. **Why is "CA" (Consistency + Availability) considered impractical for distributed systems? Give a concrete scenario.**
4. **Explain the PACELC theorem. How does Cassandra's behavior differ during a partition vs normal operation?**
5. **You're designing a ride-sharing app. For the "driver location" feature and the "payment processing" feature, would you choose CP or AP for each? Justify your choices.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** DynamoDB uses **vector clocks** (logical timestamps) and **last-write-wins (LWW)** to resolve conflicts:
- When the partition heals, DynamoDB detects two conflicting versions of the cart.
- With LWW: the version with the most recent timestamp wins. This might lose the item added during the partition.
- Amazon's actual approach: **"Always add, never lose"** — they merge conflicting carts using semantic reconciliation. If cart-A has {item1, item2} and cart-B has {item1, item3}, the merged cart is {item1, item2, item3}. Duplicates are possible but preferred over losing items.
- This is a deliberate AP trade-off: occasionally showing a duplicate item is better than losing a sale.

**2.** With MongoDB's default settings (`readPreference: primary`), reads go to the primary and the system behaves as CP. However, if you set `readPreference: secondary` or `readPreference: nearest`, reads can go to a stale secondary → AP behavior.

To make it truly CP:
- `writeConcern: { w: "majority" }` — Writes must be confirmed by majority of replicas
- `readConcern: "majority"` — Only return data confirmed by majority
- `readPreference: "primary"` — Always read from primary
- For linearizability: `readConcern: "linearizable"` (strongest, slowest)

**3.** CA requires both consistency and availability, but assumes no network partitions. In a distributed system:
- Suppose you have DB nodes in US-East and EU-West.
- A submarine cable cuts the transatlantic link (this has happened multiple times).
- Now US nodes can't talk to EU nodes. This is a partition.
- CA system has no answer: it promised both consistency AND availability, but can't deliver both.
- The system must either: refuse requests (lose A) or serve stale data (lose C).
- CA only works on a single machine (no network between components to partition).

**4.** PACELC adds what happens during NORMAL operation:
- **During Partition**: Choose Availability or Consistency (same as CAP)
- **Else (normal operation)**: Choose Latency or Consistency

Cassandra's behavior:
- **During Partition (PA)**: Cassandra chooses Availability. It serves data from any reachable node, even if potentially stale.
- **Else, normal operation (EL)**: Cassandra chooses Low Latency. Even when all nodes are healthy, the default `consistency: ONE` means it reads from just one node (fastest) rather than checking a quorum (slower but consistent).
- This makes Cassandra PA/EL — it prioritizes speed and availability in ALL scenarios.
- To get stronger consistency, you must explicitly use `QUORUM` or `ALL` consistency levels.

**5.** Ride-sharing app choices:
- **Driver location → AP**: Drivers send GPS updates every few seconds. If one update is slightly stale (shows driver 50 meters behind actual position), it's acceptable — the next update corrects it. If the system refused to show ANY location during a partition, riders couldn't find drivers. Availability is critical. Cassandra or DynamoDB would be ideal.

- **Payment processing → CP**: If a rider is charged twice or a payment is lost, that's a financial and legal problem. During a partition, it's better to say "Payment processing is temporarily unavailable" than to charge twice or not charge at all. Use PostgreSQL with synchronous replication or a CP system like CockroachDB.

Key insight: the same app uses DIFFERENT consistency models for different features. This is normal and recommended.

</details>

---

*Next: [06-caching-101.md](./06-caching-101.md)*
