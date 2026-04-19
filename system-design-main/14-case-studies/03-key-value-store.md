# 🗄️ Key-Value Store Design

---

## 1. Simple Explanation (Beginner Level)

**Key-Value Store** = The simplest database type. You store data as key-value pairs — like a dictionary/hashmap, but distributed and persistent.

```
PUT("user:101", { name: "Keshav", age: 25 })
GET("user:101") → { name: "Keshav", age: 25 }
DELETE("user:101")

That's it! No tables, no columns, no SQL, no joins.
Just: key → value
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **Key-value store** | Locker room — each locker has a number (key) and your stuff inside (value) |
| **Partitioning** | Multiple locker rooms — based on your locker number, you go to Room A, B, or C |
| **Replication** | Your locker contents are copied to 2 other buildings (backup) |
| **Consistency** | All copies of your locker show the same contents at the same time |
| **LSM Tree** | Writing on sticky notes first, then sorting them into a filing cabinet later |
| **Compaction** | Cleaning the filing cabinet — merging sticky notes, removing deleted items |

---

## 3. Technical Working (Step-by-Step)

### Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│       KEY-VALUE STORE ARCHITECTURE                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Client                                                  │
│    │                                                     │
│    ▼                                                     │
│  ┌───────────────────────────────────────┐               │
│  │ Coordinator / Router                  │               │
│  │ Uses consistent hashing to find       │               │
│  │ which partition owns this key         │               │
│  └─────┬──────────┬──────────┬──────────┘               │
│        │          │          │                           │
│        ▼          ▼          ▼                           │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐                   │
│  │ Node 1  │ │ Node 2  │ │ Node 3  │                   │
│  │Partition │ │Partition │ │Partition │                  │
│  │ A, D    │ │ B, E    │ │ C, F    │                    │
│  │         │ │         │ │         │                    │
│  │ ┌─────┐ │ │ ┌─────┐ │ │ ┌─────┐ │                   │
│  │ │ WAL │ │ │ │ WAL │ │ │ │ WAL │ │                   │
│  │ └──┬──┘ │ │ └──┬──┘ │ │ └──┬──┘ │                   │
│  │    ▼    │ │    ▼    │ │    ▼    │                    │
│  │ MemTable│ │ MemTable│ │ MemTable│                    │
│  │    ▼    │ │    ▼    │ │    ▼    │                    │
│  │ SSTables│ │ SSTables│ │ SSTables│                    │
│  │ (disk)  │ │ (disk)  │ │ (disk)  │                    │
│  └─────────┘ └─────────┘ └─────────┘                   │
│                                                          │
│  Each node replicated to 2 other nodes (RF=3)            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Write Path (LSM Tree)

```
┌──────────────────────────────────────────────────────────┐
│       WRITE PATH (LSM Tree)                               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  PUT("user:101", { name: "Keshav" })                     │
│        │                                                 │
│        ▼                                                 │
│  1. Write-Ahead Log (WAL)                                │
│     Append to disk log (sequential write = fast)         │
│     Purpose: crash recovery                              │
│        │                                                 │
│        ▼                                                 │
│  2. MemTable (in-memory sorted tree)                     │
│     Insert into Red-Black tree or Skip list              │
│     Sorted by key for fast lookup                        │
│        │                                                 │
│        ▼ (when MemTable is full, e.g., 64 MB)            │
│  3. Flush to SSTable (Sorted String Table)               │
│     Write sorted key-value pairs to disk                 │
│     Immutable file (never modified)                      │
│        │                                                 │
│        ▼ (background)                                    │
│  4. Compaction                                           │
│     Merge multiple SSTables into one                     │
│     Remove deleted/overwritten keys                      │
│     Reduce disk space and improve read performance       │
│                                                          │
│  Write Complexity: O(1) — just append to WAL + memtable  │
│  Very fast writes! (why Cassandra, LevelDB, RocksDB      │
│  all use LSM trees)                                      │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Read Path

```
┌──────────────────────────────────────────────────────────┐
│       READ PATH                                           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  GET("user:101")                                         │
│        │                                                 │
│        ▼                                                 │
│  1. Check MemTable (in-memory)                           │
│     Found? → return ✅                                   │
│        │ Not found                                       │
│        ▼                                                 │
│  2. Check Bloom Filter                                   │
│     "Is user:101 POSSIBLY in SSTable-5?"                 │
│     → NO → skip this SSTable (saves disk read)           │
│     → MAYBE → check SSTable                             │
│        │                                                 │
│        ▼                                                 │
│  3. Search SSTables (newest first)                       │
│     Binary search within SSTable (sorted by key)         │
│     Found? → return ✅                                   │
│        │ Check next SSTable                              │
│        ▼                                                 │
│  4. Not found in any SSTable                             │
│     → Return NULL / NOT_FOUND                            │
│                                                          │
│  Bloom Filter: probabilistic data structure              │
│  ├── "Definitely NOT here" → 100% accurate               │
│  ├── "Might be here" → check SSTable                     │
│  └── Saves 90%+ unnecessary disk reads                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Replication and Consistency

```
┌──────────────────────────────────────────────────────────┐
│       REPLICATION STRATEGIES                              │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Replication Factor (RF) = 3                             │
│  Data written to 3 nodes                                 │
│                                                          │
│  Consistency Levels:                                     │
│                                                          │
│  Write: W=1     Write: W=2       Write: W=3             │
│  ┌───┐          ┌───┐            ┌───┐                   │
│  │ A │ ✅ ACK   │ A │ ✅ ACK     │ A │ ✅ ACK           │
│  │ B │ (async)  │ B │ ✅ ACK     │ B │ ✅ ACK           │
│  │ C │ (async)  │ C │ (async)    │ C │ ✅ ACK           │
│  └───┘          └───┘            └───┘                   │
│  Fast, risky    Balanced         Slow, safe              │
│                                                          │
│  Strong Consistency: W + R > N                           │
│  W=2, R=2, N=3: 2+2=4 > 3 → guaranteed to read latest  │
│                                                          │
│  Eventual Consistency: W=1, R=1                          │
│  Fast but might read stale data                          │
│                                                          │
│  Conflict Resolution (concurrent writes):                │
│  ├── Last-Write-Wins (LWW): timestamp decides (Cassandra)│
│  ├── Vector Clocks: track causality (DynamoDB)           │
│  └── CRDTs: merge automatically (Riak)                   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| KV Store | Used By |
|---|---|
| **Redis** | Session store, caching, leaderboards (in-memory) |
| **DynamoDB** | Amazon, serverless apps (managed, auto-scaling) |
| **Cassandra** | Netflix, Discord, Apple (wide-column, massive scale) |
| **etcd** | Kubernetes (configuration, service discovery) |
| **RocksDB** | Facebook (embedded, LSM-tree based) |

---

## 5. Practical Example

### Simple Key-Value Store (Node.js, LSM-tree inspired)
```javascript
const fs = require('fs');
const path = require('path');
const crypto = require('crypto');

class SimpleKVStore {
  constructor(dataDir = './kv-data') {
    this.dataDir = dataDir;
    this.memTable = new Map();           // In-memory sorted store
    this.memTableSize = 0;
    this.maxMemTableSize = 1024 * 1024;  // 1MB before flush
    this.sstableIndex = [];              // List of SSTable files
    this.wal = null;                     // Write-ahead log
    this.bloomFilters = new Map();       // Bloom filter per SSTable
    
    if (!fs.existsSync(dataDir)) fs.mkdirSync(dataDir, { recursive: true });
    this._initWAL();
    this._loadSSTables();
  }

  _initWAL() {
    this.walPath = path.join(this.dataDir, 'wal.log');
    this.wal = fs.createWriteStream(this.walPath, { flags: 'a' });
  }

  // ========== WRITE ==========
  
  async put(key, value) {
    const entry = { key, value, timestamp: Date.now(), deleted: false };
    
    // 1. Write to WAL (crash recovery)
    this.wal.write(JSON.stringify(entry) + '\n');
    
    // 2. Write to MemTable
    this.memTable.set(key, entry);
    this.memTableSize += JSON.stringify(entry).length;
    
    // 3. Flush if MemTable is full
    if (this.memTableSize >= this.maxMemTableSize) {
      await this._flushMemTable();
    }
  }

  async delete(key) {
    // Tombstone — mark as deleted (don't actually remove)
    const entry = { key, value: null, timestamp: Date.now(), deleted: true };
    this.wal.write(JSON.stringify(entry) + '\n');
    this.memTable.set(key, entry);
  }

  // ========== READ ==========
  
  async get(key) {
    // 1. Check MemTable first (newest data)
    if (this.memTable.has(key)) {
      const entry = this.memTable.get(key);
      if (entry.deleted) return null; // Tombstone
      return entry.value;
    }
    
    // 2. Check SSTables (newest first)
    for (let i = this.sstableIndex.length - 1; i >= 0; i--) {
      const sstable = this.sstableIndex[i];
      
      // Check bloom filter first
      if (this.bloomFilters.has(sstable) && !this._bloomCheck(sstable, key)) {
        continue; // Definitely not in this SSTable
      }
      
      const entry = await this._searchSSTable(sstable, key);
      if (entry) {
        if (entry.deleted) return null;
        return entry.value;
      }
    }
    
    return null; // Key not found
  }

  // ========== FLUSH MEMTABLE → SSTABLE ==========
  
  async _flushMemTable() {
    if (this.memTable.size === 0) return;
    
    // Sort entries by key
    const sorted = Array.from(this.memTable.entries())
      .sort(([a], [b]) => a.localeCompare(b));
    
    // Write SSTable file
    const filename = `sstable_${Date.now()}.json`;
    const filepath = path.join(this.dataDir, filename);
    
    const data = sorted.map(([key, entry]) => entry);
    fs.writeFileSync(filepath, JSON.stringify(data));
    
    // Build bloom filter for this SSTable
    this._buildBloomFilter(filename, sorted.map(([key]) => key));
    
    // Add to index
    this.sstableIndex.push(filename);
    
    // Clear MemTable
    this.memTable.clear();
    this.memTableSize = 0;
    
    // Clear WAL
    this.wal.end();
    fs.writeFileSync(this.walPath, '');
    this._initWAL();
    
    console.log(`Flushed MemTable → ${filename} (${data.length} entries)`);
    
    // Trigger compaction if too many SSTables
    if (this.sstableIndex.length > 4) {
      await this._compact();
    }
  }

  // ========== BLOOM FILTER (simplified) ==========
  
  _buildBloomFilter(sstable, keys) {
    const bits = new Set();
    keys.forEach(key => {
      // Multiple hash functions
      bits.add(this._simpleHash(key, 1) % 1000);
      bits.add(this._simpleHash(key, 2) % 1000);
      bits.add(this._simpleHash(key, 3) % 1000);
    });
    this.bloomFilters.set(sstable, bits);
  }

  _bloomCheck(sstable, key) {
    const bits = this.bloomFilters.get(sstable);
    if (!bits) return true; // No filter, assume might exist
    return bits.has(this._simpleHash(key, 1) % 1000) &&
           bits.has(this._simpleHash(key, 2) % 1000) &&
           bits.has(this._simpleHash(key, 3) % 1000);
  }

  _simpleHash(str, seed) {
    return parseInt(crypto.createHash('md5').update(`${seed}:${str}`).digest('hex').slice(0, 8), 16);
  }

  // ========== SEARCH SSTABLE ==========
  
  async _searchSSTable(filename, key) {
    const filepath = path.join(this.dataDir, filename);
    if (!fs.existsSync(filepath)) return null;
    
    const data = JSON.parse(fs.readFileSync(filepath, 'utf8'));
    
    // Binary search (SSTable is sorted)
    let low = 0, high = data.length - 1;
    while (low <= high) {
      const mid = Math.floor((low + high) / 2);
      if (data[mid].key === key) return data[mid];
      if (data[mid].key < key) low = mid + 1;
      else high = mid - 1;
    }
    
    return null;
  }

  // ========== COMPACTION ==========
  
  async _compact() {
    if (this.sstableIndex.length < 2) return;
    
    console.log('Starting compaction...');
    
    // Merge all SSTables
    const merged = new Map();
    
    for (const filename of this.sstableIndex) {
      const filepath = path.join(this.dataDir, filename);
      if (!fs.existsSync(filepath)) continue;
      
      const data = JSON.parse(fs.readFileSync(filepath, 'utf8'));
      
      for (const entry of data) {
        const existing = merged.get(entry.key);
        // Keep newer entry
        if (!existing || entry.timestamp > existing.timestamp) {
          merged.set(entry.key, entry);
        }
      }
    }
    
    // Remove deleted entries
    for (const [key, entry] of merged) {
      if (entry.deleted) merged.delete(key);
    }
    
    // Write new compacted SSTable
    const sorted = Array.from(merged.values())
      .sort((a, b) => a.key.localeCompare(b.key));
    
    const newFilename = `sstable_compacted_${Date.now()}.json`;
    const newFilepath = path.join(this.dataDir, newFilename);
    fs.writeFileSync(newFilepath, JSON.stringify(sorted));
    
    // Delete old SSTables
    for (const filename of this.sstableIndex) {
      const filepath = path.join(this.dataDir, filename);
      if (fs.existsSync(filepath)) fs.unlinkSync(filepath);
    }
    
    // Update index
    this.sstableIndex = [newFilename];
    this._buildBloomFilter(newFilename, sorted.map(e => e.key));
    
    console.log(`Compaction complete: merged into ${newFilename} (${sorted.length} entries)`);
  }

  // ========== LOAD EXISTING SSTABLES ==========
  
  _loadSSTables() {
    const files = fs.readdirSync(this.dataDir)
      .filter(f => f.startsWith('sstable_'))
      .sort();
    this.sstableIndex = files;
    
    // Rebuild bloom filters
    files.forEach(f => {
      const data = JSON.parse(fs.readFileSync(path.join(this.dataDir, f), 'utf8'));
      this._buildBloomFilter(f, data.map(e => e.key));
    });
    
    // Replay WAL
    if (fs.existsSync(this.walPath)) {
      const wal = fs.readFileSync(this.walPath, 'utf8').trim();
      if (wal) {
        wal.split('\n').forEach(line => {
          const entry = JSON.parse(line);
          this.memTable.set(entry.key, entry);
        });
      }
    }
  }
}

// ========== USAGE ==========
async function demo() {
  const kv = new SimpleKVStore('./kv-data');
  
  await kv.put('user:1', { name: 'Keshav', age: 25 });
  await kv.put('user:2', { name: 'Priya', age: 23 });
  await kv.put('user:3', { name: 'Raj', age: 28 });
  
  console.log(await kv.get('user:1')); // { name: 'Keshav', age: 25 }
  console.log(await kv.get('user:4')); // null
  
  await kv.delete('user:2');
  console.log(await kv.get('user:2')); // null (tombstoned)
}

// demo();
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No WAL — data lost on crash | Always write to WAL before MemTable |
| Linear search through SSTables | Binary search (sorted) + Bloom filters |
| Never compacting SSTables | Compact periodically to reduce disk usage and read latency |
| Deleting by removing the key | Use tombstones — mark as deleted (needed for replication) |
| Choosing W=1, R=1 for critical data | Use W=2, R=2, N=3 for strong consistency |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       KEY-VALUE STORE                                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Write: WAL → MemTable → SSTable (flush) → Compact      │
│  Read:  MemTable → Bloom Filter → SSTables (newest first)│
│                                                          │
│  Key Components:                                         │
│  ├── WAL: crash recovery (sequential disk write)         │
│  ├── MemTable: in-memory sorted tree (fast reads)        │
│  ├── SSTable: sorted on-disk files (immutable)           │
│  ├── Bloom Filter: skip unnecessary SSTable reads        │
│  └── Compaction: merge SSTables, remove tombstones       │
│                                                          │
│  Distribution:                                           │
│  ├── Consistent hashing for partitioning                 │
│  ├── Replication factor (RF=3 typical)                   │
│  └── W + R > N for strong consistency                    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why does the LSM tree write path use a WAL + MemTable instead of writing directly to disk?**
2. **How do Bloom filters help read performance in a KV store?**
3. **Design a distributed key-value store that handles 1M writes/sec.**
4. **Explain the trade-off between compaction strategies (leveled vs size-tiered).**
5. **How do you handle conflicting writes in a multi-master KV store?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Direct disk writes (random I/O) are slow (~10ms per write to HDD). LSM tree optimizes this: (1) WAL is sequential append — the fastest disk operation (~0.05ms). Provides durability: if crash happens, replay WAL to recover MemTable. (2) MemTable is in-memory — O(log n) insert into sorted tree. Very fast. (3) When MemTable fills up, flush as one sorted SSTable file — sequential write. Result: all disk writes are sequential, converting random writes to sequential writes. This gives 10-100x write throughput compared to B-tree (used by PostgreSQL). Trade-off: reads might need to check multiple SSTables → Bloom filters + compaction mitigate this.

**2.** Bloom filters: probabilistic data structure that answers "Is key X in set S?" with: "Definitely NO" (100% accurate) or "Possibly YES" (small false positive rate). In KV store: without Bloom filter, GET for a non-existent key must check ALL SSTables — expensive. With Bloom filter: check filter first. If "NO" → skip that SSTable entirely (saved a disk read). If "MAYBE" → read SSTable. False positive rate: typically 1% with ~10 bits per key. For 10 SSTables, a miss query: without Bloom → 10 disk reads. With Bloom → 0-1 disk reads (99% of the time, filter says NO). Memory: 1 billion keys × 10 bits = 1.25 GB. Very cost-effective.

**3.** 1M writes/sec KV store: (1) Partitioning: consistent hash ring, 100 partitions across 50 nodes (2 partitions/node). Each node: 20K writes/sec — achievable with LSM tree + SSD. (2) Replication: RF=3, W=2 (quorum). Total writes across cluster: 1M × 3 = 3M including replicas. (3) Storage engine: RocksDB (LSM tree, optimized for write-heavy). MemTable: 64MB per partition, flush when full. Compaction: leveled (better read performance) or size-tiered (better write throughput). (4) Networking: each write = ~1KB → 1M × 1KB = 1 GB/sec throughput → 10 Gbps network per node. (5) Hardware per node: 32-core CPU, 128GB RAM (MemTables + bloom filters + OS cache), NVMe SSDs (1M+ IOPS), 25Gbps NIC. (6) Coordination: gossip protocol for cluster membership, consistent hashing for routing.

**4.** Size-tiered compaction: Merge SSTables of similar sizes together. Pros: lower write amplification (each key written fewer times). Cons: higher space amplification (more temporary disk space), worse read performance (more SSTables to check). Best for: write-heavy workloads. Leveled compaction: Organize SSTables into levels (L0, L1, L2...). Each level is 10x the size of the previous. Merge L0 into L1, L1 into L2, etc. Pros: lower space amplification, better read performance (fewer SSTables per level). Cons: higher write amplification (key rewritten at each level merge). Best for: read-heavy workloads with predictable latency. RocksDB default: leveled. Cassandra: size-tiered by default, leveled optional.

**5.** Conflicting writes in multi-master: Scenario: User writes "name=Keshav" to Node A, and "name=Kumar" to Node B simultaneously. (1) Last-Write-Wins (LWW): Attach timestamp to each write. Higher timestamp wins. Simple but can lose data (if clocks are slightly off). Used by: Cassandra. (2) Vector clocks: Track causality — each node maintains a counter per node. [A:1, B:0] vs [A:0, B:1] = concurrent → conflict detected. Require application-level resolution (show both values to user). Used by: original DynamoDB. (3) CRDTs (Conflict-free Replicated Data Types): Data structures designed to merge automatically. Counter: merge = max of each node's count. Set: merge = union. No conflicts by design. Used by: Riak, Redis CRDT module. (4) Application-level: return all versions, let application decide (e.g., shopping cart = merge items).

</details>

---

*Next: [06-url-shortener.md](./06-url-shortener.md)*
