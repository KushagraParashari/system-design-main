# 🔍 Search Engine Design

---

## 1. Problem Statement

Design a web-scale search engine like Google/Elasticsearch. Users submit queries, and the system returns ranked results from a corpus of billions of documents. Target: 100K queries/sec, 10B indexed documents.

---

## 2. Requirements

```
FUNCTIONAL:                        NON-FUNCTIONAL:
✓ Full-text search                  ✓ Query latency < 200ms
✓ Ranked results by relevance       ✓ Index freshness < 1 minute
✓ Autocomplete/suggestions          ✓ 99.99% availability
✓ Filters and faceted search        ✓ Handle 10B+ documents
✓ Typo tolerance                    ✓ Horizontal scalability
```

---

## 3. High-Level Design

```
┌────────┐         ┌──────────┐    ┌──────────────┐
│ Client │ ──────→ │ Query    │───→│ Index Shards │
│        │         │ Router   │    │ (distributed │
└────────┘         └──────────┘    │  inverted    │
                        │          │  index)      │
                   ┌────▼─────┐    └──────────────┘
                   │ Ranking  │
                   │ Service  │    ┌──────────────┐
                   │ (TF-IDF, │    │ Crawler /    │
                   │  BM25)   │    │ Ingestion    │
                   └──────────┘    │ Pipeline     │
                                   └──────────────┘
```

---

## 4. Key Design Decisions

### Inverted Index

```
Document 1: "Redis is a fast cache"
Document 2: "Redis cluster provides fast replication"
Document 3: "Memcached is a fast cache alternative"

INVERTED INDEX:
  "redis"       → [doc1, doc2]
  "fast"        → [doc1, doc2, doc3]
  "cache"       → [doc1, doc3]
  "cluster"     → [doc2]
  "memcached"   → [doc3]
  "replication" → [doc2]

Query: "fast cache"
  → "fast" ∩ "cache" = [doc1, doc3]
  → Rank by TF-IDF/BM25 score → return results
```

### Ranking (BM25)

```
BM25 score formula (simplified):
  score(q, d) = Σ IDF(qi) × (tf × (k1 + 1)) / (tf + k1 × (1 - b + b × |d|/avgdl))

Where:
  IDF: inverse document frequency (rarer terms score higher)
  tf: term frequency in the document
  |d|: document length
  avgdl: average document length
  k1, b: tuning parameters (typically k1=1.2, b=0.75)
  
  "redis" appears in 2 of 3 docs → lower IDF (common)
  "memcached" appears in 1 of 3 docs → higher IDF (rare, more discriminating)
```

### Sharding the Index

```
10B documents, each shard handles ~10M documents
→ 1000 shards across hundreds of servers

SHARDING STRATEGIES:
  Document-based: each shard has a subset of documents
    Query → broadcast to ALL shards → merge results
    ✅ Even distribution
    ❌ Every query hits every shard

  Term-based: each shard owns specific terms
    Query → route to relevant term shards only
    ✅ Fewer shards queried per request
    ❌ Uneven distribution (popular terms = hot shards)

  Practical: document-based (Elasticsearch default)
  Query: scatter to all shards → each returns top K → coordinator merges
```

---

## 5. Scale Estimates

```
10B documents × 1KB avg = 10TB raw text
Inverted index: ~2-3x raw text = 20-30TB
100K queries/sec, each hits all shards
1000 shards × 100K QPS = 100M shard-queries/sec
Replication factor 3 → 3000 total shard copies → ~300 servers
```

---

## 6. Deep Dive: Autocomplete

```
User types "syst" → suggest ["system design", "system architecture", "systemd"]

TRIE-BASED:
  Prefix trie with frequency counts at each node
  "syst" → traverse trie → return top-K by frequency

ELASTICSEARCH:
  Completion suggester using FST (Finite State Transducer)
  Stored entirely in memory for speed
  Response time: < 5ms

RANKING suggestions by:
  - Query frequency (how often searched)
  - Recency (trending queries ranked higher)
  - Personalization (user's search history)
```

---

## 7. Trade-offs

| Decision | Trade-off |
|----------|-----------|
| Document-based sharding | Simple, even distribution, but every query hits every shard |
| BM25 over ML ranking | Fast, intuitive, but less accurate than learned relevance models |
| Near-real-time indexing | 1-minute delay acceptable; real-time indexing is much more expensive |

---

## 8. Quiz Questions

1. How does an inverted index differ from a regular database index? Why is it better for search?
2. Google indexes 100B+ pages. How do they return results in < 200ms?
3. How would you implement typo tolerance in a search engine?

---

## 9. Answer Key

1. **Inverted index**: maps TERMS → document IDs (reverse of normal DB index which maps document ID → data). Better for search because: query "fast cache" → look up "fast" (get doc list) + look up "cache" (get doc list) → intersect = 2 lookups regardless of corpus size. B-tree index would require scanning documents, which is O(N).

2. **Google's speed**: (a) Massively distributed index — thousands of shards queried in parallel. (b) Results from each shard are pre-ranked → only top 10 from each need merging. (c) Heavy caching — popular queries cached, index pages cached in RAM. (d) Custom hardware (Tensor Processing Units for ranking). (e) Tiered index: first check "important" documents shard, only query long-tail if needed.

3. **Typo tolerance**: (a) Edit distance (Levenshtein) — "systm" has edit distance 1 from "system". (b) Phonetic matching (Soundex/Metaphone) — "fone" matches "phone". (c) N-gram index — index "system" as ["sy", "ys", "st", "te", "em"] → partial matches work. (d) Elasticsearch uses fuzzy queries with configurable edit distance. Trade-off: typo tolerance increases recall but reduces precision (more irrelevant results).
