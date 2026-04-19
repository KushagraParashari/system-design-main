# 🏗️ Storage Engine Internals

---

## 1. Simple Explanation

A storage engine is the **core component of a database** that handles how data is physically stored on disk and retrieved into memory. Understanding storage engines lets you predict database performance from first principles instead of guessing.

```
Two dominant storage engine designs:

B-Tree (PostgreSQL, MySQL InnoDB):
  Optimized for READS. Update data in-place.
  Like a sorted filing cabinet — find anything fast.

LSM-Tree (Cassandra, RocksDB, LevelDB):
  Optimized for WRITES. Append-only, compact later.
  Like a stack of sticky notes — write fast, sort later.
```

---

## 2. Real-World Analogy

| Storage Engine | Analogy |
|---|---|
| B-Tree | Library bookshelf — books sorted alphabetically, find any book fast. Inserting a new book requires shifting others |
| LSM-Tree | Writing desk covered in sticky notes. Write new note on top (fast). Periodically organize into filing cabinets (compaction) |
| WAL | Backup diary — write every action in diary before doing it. If you crash, replay the diary |

---

## 3. Technical Deep Dive

### B-Tree Storage Engine

```
HOW B-TREES STORE DATA:

  Data is organized in pages (typically 4-16 KB blocks).
  Pages form a balanced tree structure.

              ┌─────────────────┐
              │   [30 | 70]     │  ← Root page
              └──┬─────┬─────┬─┘
                 │     │     │
     ┌───────────┘     │     └───────────┐
     ▼                 ▼                 ▼
  ┌──────┐       ┌──────────┐       ┌──────┐
  │[10|20]│      │[40|50|60]│       │[80|90]│  ← Internal pages
  └┬──┬──┘       └┬──┬──┬──┘       └┬──┬──┘
   │  │            │  │  │           │  │
   ▼  ▼            ▼  ▼  ▼           ▼  ▼
  [data][data]  [data][data][data] [data][data]  ← Leaf pages

FINDING VALUE key=50:
  Root: 30 < 50 < 70 → go middle
  Internal: 40 < 50 ≤ 50 → go to 50's page
  Leaf: Found! Read data.
  
  Disk reads = tree depth ≈ log(N)
  For 1 billion keys: ~4 page reads

INSERTING A NEW KEY:
  1. Navigate tree to find correct leaf page
  2. Insert into leaf page
  3. If page is full → SPLIT page into two
  4. Update parent pointers
  5. Splits can cascade up to root (rare)

UPDATING A KEY:
  1. Find the page containing the key
  2. Modify value IN-PLACE on that page
  3. Write modified page to disk

COST:
  Read:  O(log N) — very fast
  Write: O(log N) — but involves random I/O (seeking to page location)
  Space: ~60-70% utilization (pages not always full after splits)
```

### LSM-Tree Storage Engine

```
HOW LSM-TREES STORE DATA:

  1. Writes go to in-memory buffer (memtable) — sorted tree
  2. When memtable is full → flush to disk as SSTable (sorted file)
  3. Periodically COMPACT SSTables (merge + deduplicate)

  Write path:
  ┌──────────────────────────────────────────────────────┐
  │  Write request: SET key="user:123" value="Alice"     │
  │                                                      │
  │  1. Write to WAL (crash recovery)                    │
  │  2. Insert into memtable (in-memory sorted tree)     │
  │  3. When memtable full → flush to SSTable on disk    │
  │                                                      │
  │  Memtable (RAM)        SSTables (Disk)               │
  │  ┌─────────────┐       ┌─────────┐                   │
  │  │ key1: val   │       │Level 0  │ (newest)          │
  │  │ key2: val   │       │SSTable 1│                   │
  │  │ key3: val   │       ├─────────┤                   │
  │  └─────────────┘       │Level 1  │ (compacted)       │
  │                        │SSTable 2│                   │
  │                        ├─────────┤                   │
  │                        │Level 2  │ (more compacted)  │
  │                        │SSTable 3│                   │
  │                        └─────────┘                   │
  └──────────────────────────────────────────────────────┘

  Read path:
  1. Check memtable → found? return
  2. Check bloom filter for each SSTable (is key POSSIBLY here?)
  3. Check SSTables newest-to-oldest → found? return
  4. Key doesn't exist

  Compaction:
  ├── Merges overlapping SSTables
  ├── Removes deleted keys (tombstones)
  ├── Removes old versions of updated keys
  └── Creates larger, sorted SSTables

COST:
  Write: O(1) amortized — just append to memtable! Very fast.
  Read:  O(N) worst case (check multiple SSTables)
         Bloom filters make this practical: ~O(1) with good filters
  Space: Can use less space than B-tree (compaction removes dead data)
```

### Write-Ahead Log (WAL)

```
PROBLEM: Data in memtable (RAM) is lost on crash.

SOLUTION: Write-Ahead Log
  Before modifying data → append operation to log file
  On crash → replay log to recover memtable

  Sequence:
  1. Client: INSERT INTO users VALUES (1, 'Alice')
  2. DB writes to WAL: "INSERT users (1, 'Alice')" → fsync to disk
  3. DB modifies in-memory data structure
  4. DB acknowledges to client

  WAL is sequential, append-only → FAST (no random I/O)
  
  PostgreSQL: WAL files in pg_wal/ directory
  MySQL InnoDB: redo log (same concept)
  SQLite: journal or WAL mode
```

### B-Tree vs LSM-Tree Comparison

```
┌────────────────┬──────────────────┬──────────────────┐
│ Factor         │ B-Tree           │ LSM-Tree         │
├────────────────┼──────────────────┼──────────────────┤
│ Write speed    │ Moderate         │ Very fast ✅      │
│ Read speed     │ Very fast ✅      │ Moderate         │
│ Space usage    │ Higher (fragm.)  │ Lower ✅          │
│ Write amplif.  │ Lower ✅          │ Higher (compact) │
│ Predictability │ Consistent ✅     │ Compaction spikes│
│ Concurrency    │ Good (page locks)│ Excellent ✅      │
├────────────────┼──────────────────┼──────────────────┤
│ Used by        │ PostgreSQL,MySQL │ Cassandra, Rocks │
│                │ SQLite, Oracle   │ DB, LevelDB,     │
│                │                  │ ScyllaDB         │
│ Best for       │ Read-heavy OLTP  │ Write-heavy,     │
│                │ Transactional    │ time-series, logs│
└────────────────┴──────────────────┴──────────────────┘
```

---

## 4. Where Used in Real Systems?

| Engine | Database | Used By |
|---|---|---|
| B-Tree | PostgreSQL | Instagram, Reddit, Stripe |
| B-Tree | MySQL InnoDB | Facebook, Uber, Airbnb |
| LSM-Tree | Cassandra | Netflix, Discord, Apple |
| LSM-Tree | RocksDB | Facebook (MyRocks), CockroachDB |
| LSM-Tree | LevelDB | Google Chrome (IndexedDB) |

---

## 5. Practical Example

```javascript
// Conceptual: In-memory LSM-Tree with flush to disk

class SimpleLSM {
  constructor() {
    this.memtable = new Map();     // In-memory sorted buffer
    this.wal = [];                  // Write-ahead log
    this.sstables = [];             // On-disk sorted tables
    this.maxMemtableSize = 1000;
  }

  // Write: WAL → memtable → (flush if full)
  set(key, value) {
    // 1. Write to WAL
    this.wal.push({ op: 'SET', key, value, ts: Date.now() });
    
    // 2. Insert into memtable
    this.memtable.set(key, value);
    
    // 3. Flush if memtable is full
    if (this.memtable.size >= this.maxMemtableSize) {
      this.flush();
    }
  }

  // Read: memtable → SSTables (newest first)
  get(key) {
    // 1. Check memtable (most recent data)
    if (this.memtable.has(key)) return this.memtable.get(key);
    
    // 2. Check SSTables newest-to-oldest
    for (let i = this.sstables.length - 1; i >= 0; i--) {
      if (this.sstables[i].has(key)) return this.sstables[i].get(key);
    }
    
    return null; // Key not found
  }

  // Flush memtable to disk as SSTable
  flush() {
    const sstable = new Map(this.memtable); // Sorted snapshot
    this.sstables.push(sstable);
    this.memtable.clear();
    this.wal = []; // Clear WAL after successful flush
    console.log(`Flushed memtable → SSTable #${this.sstables.length}`);
  }

  // Compact: merge SSTables, remove duplicates
  compact() {
    if (this.sstables.length < 2) return;
    const merged = new Map();
    for (const table of this.sstables) {
      for (const [k, v] of table) merged.set(k, v);
    }
    this.sstables = [merged];
    console.log(`Compacted ${this.sstables.length} SSTables → 1`);
  }
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| "All databases work the same way" | B-Tree and LSM-Tree have fundamentally different performance profiles |
| Using LSM-Tree DB for read-heavy OLTP | B-Tree (PostgreSQL) is better for read-heavy transactional workloads |
| Using B-Tree DB for write-heavy ingestion | LSM-Tree (Cassandra, ScyllaDB) handles write-heavy loads better |
| Ignoring write amplification in LSM | Compaction causes write amplification — plan for disk I/O headroom |
| Not understanding WAL | WAL is how databases survive crashes — it's not optional |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  B-Tree: read-optimized, in-place updates        │
│  ├── PostgreSQL, MySQL, SQLite                   │
│  └── Best for: OLTP, read-heavy                  │
│                                                  │
│  LSM-Tree: write-optimized, append-only          │
│  ├── Cassandra, RocksDB, LevelDB                 │
│  └── Best for: write-heavy, time-series, logs    │
│                                                  │
│  WAL: crash recovery — log before modifying      │
│  Page: basic unit of disk I/O (4-16 KB)          │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why can LSM-Trees write faster than B-Trees?**
2. **What is write amplification, and which engine suffers more?**
3. **Your app has 90% reads, 10% writes, needs strong consistency. B-Tree or LSM?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** B-Trees do random I/O for writes — navigate the tree, find the page, modify in-place, potentially split pages. LSM-Trees do sequential I/O — just append to an in-memory buffer, then sequentially flush a sorted file to disk. Sequential I/O is 100x faster than random I/O on HDDs and significantly faster on SSDs.

**2.** Write amplification = total bytes written to disk / bytes of actual data. B-Trees write each page (~16KB) even if only modifying a few bytes = moderate amplification. LSM-Trees write data to memtable, flush to L0 SSTable, then compact L0→L1, L1→L2, etc. Each level re-writes the data = higher amplification (10-30x). LSM suffers more from write amplification.

**3.** B-Tree (PostgreSQL). 90% reads means B-Tree's read optimization matters most. Strong consistency needs ACID transactions, which B-Tree databases handle natively. LSM-Tree databases often trade consistency for write performance (Cassandra is eventually consistent by default).

</details>

---

*Next: [02-relational-database-design.md](./02-relational-database-design.md)*
