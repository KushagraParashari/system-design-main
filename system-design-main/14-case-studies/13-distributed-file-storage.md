# 📁 Distributed File Storage Design

---

## 1. Problem Statement

Design a distributed file storage system like Google File System (GFS), HDFS, or Amazon S3. Support storing petabytes of data across thousands of machines with high durability and availability. Target: 10PB storage, 100K files written/day, 11 nines durability.

---

## 2. Requirements

```
FUNCTIONAL:                        NON-FUNCTIONAL:
✓ Upload/download files (1B-5TB)    ✓ 99.999999999% durability (11 nines)
✓ List files in directory            ✓ 99.99% availability
✓ Delete files                       ✓ Support files from 1 byte to 5TB
✓ Versioning                        ✓ Cross-region replication
✓ Access control (per file)          ✓ Read-after-write consistency
```

---

## 3. High-Level Design

```
┌────────┐         ┌──────────┐    ┌──────────────┐
│ Client │ ──────→ │ Metadata │    │ Chunk Server │
│        │         │ Server   │    │ (stores data)│
└────────┘         │ (Master) │    │              │
                   └────┬─────┘    └──────────────┘
                        │          ┌──────────────┐
                   ┌────▼─────┐    │ Chunk Server │
                   │ Metadata │    │ (replica 1)  │
                   │ DB       │    └──────────────┘
                   └──────────┘    ┌──────────────┐
                                   │ Chunk Server │
                                   │ (replica 2)  │
                                   └──────────────┘
```

---

## 4. Key Design Decisions

### Chunking

```
Large files are split into fixed-size chunks (64MB-256MB):

  100GB file → 1600 chunks of 64MB each
  
Each chunk:
  - Stored on 3 different chunk servers (replication factor 3)
  - Has a unique chunk handle (UUID)
  - Verified with checksum (detect corruption)

Metadata server stores:
  file_path → [chunk1_handle, chunk2_handle, ...]
  chunk_handle → [server_A, server_B, server_C]
```

### Write Flow

```
1. Client → Metadata Server: "I want to write file /data/log.csv"
2. Metadata Server: allocates chunk handles, selects 3 chunk servers
3. Client → Chunk Server A (primary): sends data
4. Chunk Server A → Server B → Server C (chain replication)
5. All 3 ack → Metadata Server marks chunk as committed
6. Client receives success

CONSISTENCY: read-after-write guaranteed
  (metadata only updated after all replicas acknowledge)
```

### Garbage Collection

```
DELETE is lazy — file is marked as deleted in metadata
Actual chunk data is garbage collected later:
  1. Metadata server marks file as "deleted" (rename to hidden)
  2. Background GC scans for deleted files older than 3 days
  3. GC tells chunk servers to remove orphan chunks
  4. Chunk servers reclaim disk space

WHY LAZY DELETE:
  - Accidental deletes can be recovered (3-day window)
  - No blocking operation during delete
  - GC runs during off-peak hours
```

---

## 5. Scale Estimates

```
10PB total storage
Chunk size: 64MB
Total chunks: 10PB / 64MB ≈ 160M chunks
Replication factor 3: 480M chunk replicas
Chunk servers: 480M × 64MB / 10TB per server ≈ 3,000 servers

Metadata:
  160M chunks × 100 bytes metadata = 16GB
  → Fits in memory on metadata server!
```

---

## 6. Deep Dive: Durability

```
11 NINES DURABILITY (99.999999999%):
  Annual probability of data loss: 1 in 100 billion
  
HOW:
  1. 3x replication across different racks/AZs
  2. Continuous integrity checking (checksums)
  3. Automatic re-replication when a server fails
     - Server dies → other 2 replicas still exist
     - System creates 3rd replica on a new server within minutes
  4. Cross-region backup for disaster recovery

FAILURE MATH:
  Probability one server fails in a year: 2%
  Probability all 3 replicas fail: 0.02³ = 8 × 10⁻⁶
  With re-replication within 1 hour, actual risk far lower
```

---

## 7. Trade-offs

| Decision | Trade-off |
|----------|-----------|
| Large chunks (64MB) | Good for large files, sequential reads; wasteful for small files |
| Single metadata server | Simple, consistent; potential bottleneck (solved by: Raft replicas) |
| 3x replication | High durability but 3x storage cost (vs erasure coding: 1.5x cost, same durability) |
| Lazy garbage collection | Recovery possible, but delayed disk reclaim |

---

## 8. Quiz Questions

1. Why use 64MB chunks instead of 4KB blocks like a traditional filesystem?
2. The metadata server is a single point of failure. How do GFS and HDFS handle this?
3. S3 uses erasure coding instead of 3x replication. What's the difference and trade-off?

---

## 9. Answer Key

1. **Large chunks**: (a) Fewer chunks to track — 10PB / 64MB = 160M entries vs 10PB / 4KB = 2.5 trillion entries (metadata won't fit in memory). (b) Fewer network connections — large sequential reads are more efficient. (c) Designed for large files (log files, video, backups). Trade-off: small files waste space (1KB file uses a 64MB chunk). Solution: small file stores use different approach (pack small files together).

2. **Metadata HA**: GFS: single master with operation log replicated to standby masters. Shadow masters serve read-only metadata. HDFS: NameNode has a Standby NameNode with shared edit log (via JournalNodes/quorum). Automatic failover via ZooKeeper. Modern systems (S3): distribute metadata across many servers using consistent hashing.

3. **Erasure coding**: Instead of storing 3 full copies, split data into k data blocks + m parity blocks. Can recover from any m block losses. Example: (10,4) erasure code → 14 blocks total, tolerates 4 failures, storage overhead = 1.4x (vs 3x for replication). **Trade-off**: erasure coding uses less storage but requires more computation for reads (must reconstruct from fragments) and is slower for writes.
