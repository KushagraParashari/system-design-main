# 🗳️ Consensus Protocols

---

## 1. Simple Explanation

Consensus protocols allow **multiple nodes to agree on a single value** even when some nodes fail. This is essential for leader election, replicated state machines, and configuration management in distributed systems.

```
THE PROBLEM:
  5 nodes must agree on who is the leader.
  Node 3 crashes during voting.
  Nodes 1 and 2 can't talk to Nodes 4 and 5 (network partition).
  → How do the remaining nodes agree?

THE SOLUTION: Majority-based voting.
  With 5 nodes, any 3 (majority) can make a decision.
  Even if 2 nodes fail, the other 3 can still agree.
  This is the core of Raft, Paxos, and ZAB.
```

---

## 2. Real-World Analogy

**Jury verdict**: 12 jurors must agree. If 2 get sick, the remaining 10 can still reach a verdict (majority). But if 7 get sick, the remaining 5 can't reach majority of original 12 — mistrial. Consensus protocols are like a jury that can tolerate some members being absent.

---

## 3. Technical Deep Dive

### Raft Consensus Protocol

```
RAFT: Designed for understandability (vs Paxos).
Three roles: Leader, Follower, Candidate

NORMAL OPERATION:
  ┌─────────┐    heartbeats    ┌─────────┐
  │ Leader  │ ──────────────→  │Follower │
  │ (Node1) │ ──────────────→  │ (Node2) │
  │         │ ──────────────→  │ (Node3) │
  └─────────┘                  └─────────┘
  Client writes go to Leader only.
  Leader replicates to followers via AppendEntries RPC.
  Once MAJORITY acknowledges → commit → responds to client.

LEADER ELECTION:
  1. Follower stops receiving heartbeats → times out
  2. Follower becomes Candidate, increments term
  3. Candidate requests votes from all nodes
  4. Nodes vote for FIRST candidate they hear from (per term)
  5. Candidate with majority votes becomes Leader
  6. New Leader sends heartbeats to assert authority

ELECTION TIMELINE:
  T=0:    Leader dies
  T=150ms: Follower timeout (randomized 150-300ms)
  T=151ms: Follower → Candidate, requests votes
  T=160ms: Receives majority votes → becomes Leader
  T=161ms: Sends heartbeats → other nodes recognize new leader
  Total failover: ~200ms
```

### Log Replication

```
LEADER LOG:          [1:SET x=1] [2:SET y=2] [3:SET x=3]
                          ↓ replicate ↓
FOLLOWER A LOG:      [1:SET x=1] [2:SET y=2] [3:SET x=3]  ← up to date
FOLLOWER B LOG:      [1:SET x=1] [2:SET y=2]              ← behind
FOLLOWER C LOG:      [1:SET x=1]                           ← way behind

COMMIT RULE:
  Entry is committed when MAJORITY has it.
  Entry 1: Leader + A + B + C = 4/4 ✓ committed
  Entry 2: Leader + A + B = 3/4 ✓ committed (majority)
  Entry 3: Leader + A = 2/4 ✗ NOT committed (no majority yet)

  Follower B will catch up during next heartbeat.
  Follower C will catch up eventually.
  If C was dead, it catches up when it restarts.
```

### Paxos vs Raft vs ZAB

```
PROTOCOL    USED BY                  COMPLEXITY    NOTES
─────────────────────────────────────────────────────────────
Paxos       Google Chubby, Spanner   Very High     Theoretical, 
                                                   hard to implement
Raft        etcd, Consul, CockroachDB Medium       Designed for 
                                                   understandability
ZAB         ZooKeeper                 Medium       Optimized for 
                                                   primary-backup
PBFT        Blockchain (some)         Very High    Tolerates Byzantine
                                                   faults (f < n/3)

PRACTICAL CHOICE:
  Need coordination service? → Use etcd (Raft) or ZooKeeper (ZAB)
  Don't implement Paxos/Raft yourself. Use an existing library.
```

### Quorums

```
N = total nodes
Q = quorum = floor(N/2) + 1 (majority)

N=3: Q=2 (tolerate 1 failure)
N=5: Q=3 (tolerate 2 failures)
N=7: Q=4 (tolerate 3 failures)

WHY ODD NUMBERS:
  N=4: Q=3, tolerate 1 failure
  N=5: Q=3, tolerate 2 failures
  → N=5 tolerates MORE failures than N=4 with same quorum!
  → Always use odd numbers (3, 5, 7)

WRITE QUORUM + READ QUORUM:
  W + R > N → guaranteed to read latest write
  Example: N=5, W=3, R=3 → at least 1 node has the latest write
```

---

## 4. Real Systems

| System | Protocol | Use Case |
|--------|----------|----------|
| **etcd** (Kubernetes) | Raft | Cluster state, service discovery, config |
| **ZooKeeper** (Kafka) | ZAB | Leader election, distributed locking |
| **CockroachDB** | Raft | Distributed SQL consensus per range |
| **Google Spanner** | Paxos | Global SQL database, cross-continent consensus |
| **Consul** (HashiCorp) | Raft | Service mesh, config, K/V store |

---

## 5. Practical Code

```javascript
// Simplified Raft leader election simulation
class RaftNode {
  constructor(id, peers) {
    this.id = id;
    this.peers = peers;
    this.state = 'follower';
    this.term = 0;
    this.votedFor = null;
    this.log = [];
    this.commitIndex = 0;
    this.electionTimeout = 150 + Math.random() * 150; // 150-300ms
  }

  // Called when election timeout fires (no heartbeat received)
  startElection() {
    this.term++;
    this.state = 'candidate';
    this.votedFor = this.id;
    let votesReceived = 1; // Vote for self

    console.log(`Node ${this.id}: starting election for term ${this.term}`);

    for (const peer of this.peers) {
      const vote = peer.requestVote(this.term, this.id, this.log.length);
      if (vote) votesReceived++;
    }

    const majority = Math.floor((this.peers.length + 1) / 2) + 1;

    if (votesReceived >= majority) {
      this.state = 'leader';
      console.log(`Node ${this.id}: WON election for term ${this.term}`);
      this.sendHeartbeats();
    } else {
      this.state = 'follower';
      console.log(`Node ${this.id}: LOST election`);
    }
  }

  requestVote(term, candidateId, lastLogIndex) {
    // Only vote if: candidate's term >= our term AND we haven't voted yet
    if (term > this.term) {
      this.term = term;
      this.votedFor = null; // New term, reset vote
    }

    if (term >= this.term && this.votedFor === null) {
      this.votedFor = candidateId;
      console.log(`Node ${this.id}: voting for ${candidateId} in term ${term}`);
      return true;
    }
    return false;
  }

  // Leader receives write, replicates to followers
  appendEntry(command) {
    if (this.state !== 'leader') throw new Error('Not the leader');

    this.log.push({ term: this.term, command });
    const entry = this.log.length - 1;
    let acks = 1; // Self

    for (const peer of this.peers) {
      const success = peer.replicateLog(this.term, entry, this.log[entry]);
      if (success) acks++;
    }

    const majority = Math.floor((this.peers.length + 1) / 2) + 1;
    if (acks >= majority) {
      this.commitIndex = entry;
      console.log(`Entry ${entry} committed (${acks}/${this.peers.length + 1} acks)`);
      return true;
    }
    return false;
  }

  replicateLog(leaderTerm, index, entry) {
    if (leaderTerm >= this.term) {
      this.log[index] = entry;
      this.state = 'follower'; // Recognize leader
      return true;
    }
    return false;
  }

  sendHeartbeats() {
    for (const peer of this.peers) {
      peer.receiveHeartbeat(this.term, this.id);
    }
  }

  receiveHeartbeat(term, leaderId) {
    if (term >= this.term) {
      this.term = term;
      this.state = 'follower';
      // Reset election timer
    }
  }
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Implementing Raft/Paxos from scratch | Extremely hard to get right, subtle edge cases | Use etcd, ZooKeeper, or a battle-tested library |
| Even number of nodes (4, 6) | N=4 only tolerates 1 failure (same as N=3, wastes resources) | Use odd numbers: 3, 5, 7 |
| Using consensus for everything | Consensus is slow (network round trips) | Only for coordination; use eventual consistency for data |
| Single consensus group for all data | One bottleneck, poor throughput | Shard into multiple consensus groups (like CockroachDB ranges) |
| Ignoring leader failover latency | 200ms election gap → requests fail during transition | Clients need retry logic for the leader election window |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Consensus = multiple nodes agreeing on one value       │
│  Raft: Leader, Follower, Candidate — understandable     │
│  Majority quorum: floor(N/2)+1 — always use odd N       │
│  N=3 tolerates 1 failure, N=5 tolerates 2                │
│  Log replication: committed when majority has the entry  │
│  Don't implement yourself — use etcd or ZooKeeper        │
│  Use consensus for coordination, not data storage        │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. You have a 5-node Raft cluster. The leader crashes. Walk through the step-by-step process of electing a new leader.

2. Why does Raft randomize election timeouts? What happens if all nodes have the same timeout?

3. In a 5-node cluster, two nodes are network-partitioned from the other three. Can the group of two elect a leader? Can the group of three?

4. A Raft leader receives a write, replicates it to 2 of 4 followers (total 3/5 including self), then crashes before sending the commit. What happens to that write?

---

## 9. Answer Key

1. **Step-by-step**: (a) Followers stop receiving heartbeats. (b) One follower's election timeout fires first (randomized). (c) That follower becomes Candidate, increments term, votes for itself. (d) Sends RequestVote to all other nodes. (e) Each node votes for the first candidate it hears from in this term. (f) Candidate gets 3+ votes (majority of 5) → becomes Leader. (g) New Leader sends heartbeats → all followers recognize it. (h) New Leader resumes replicating uncommitted log entries. Total time: ~200-500ms.

2. **Randomization prevents split votes**: If all 4 followers time out simultaneously, they all become Candidates and split votes (each votes for itself) → no majority → election fails → retry with new random timeouts. Randomization (150-300ms) ensures one fires first and wins before others start.

3. **Group of 2**: CANNOT elect a leader. Quorum = 3 (majority of 5). 2 nodes can't reach quorum. They go read-only or error. **Group of 3**: CAN elect a leader. 3 = quorum → one node wins election, cluster continues operating. This is exactly how consensus handles network partitions.

4. **The write is safe**: It was replicated to 3/5 nodes (majority). When a new leader is elected, one of those 3 nodes will become leader (since they have the latest log). The new leader will re-replicate that entry to remaining followers and commit it. If a node WITHOUT the entry becomes leader (impossible if using Raft's voting rules — nodes only vote for candidates whose log is at least as complete as theirs), but in theory: the entry would be lost. Raft's safety guarantee: committed entries are never lost.
