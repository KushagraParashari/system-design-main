# 🧠 Vector Databases

---

## 1. Simple Explanation (Beginner Level)

**Vector Database** = A database designed to store and search **embeddings** (arrays of numbers that represent the meaning of text, images, or audio).

Normal database: "Find all users WHERE name = 'Keshav'"
Vector database: "Find all documents SIMILAR TO this query" (semantic search)

```
Traditional DB:
  Query: WHERE color = 'red'
  Result: Exact match only
  
Vector DB:
  Query: [0.12, -0.34, 0.56, ...]  (vector for "sunset colors")
  Result: "orange sky", "red clouds", "warm tones"  (similar meanings)
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **Vector** | GPS coordinates of a concept in "meaning space" |
| **Vector DB** | Map where similar concepts are plotted near each other |
| **Embedding model** | Translator that converts text → GPS coordinates |
| **Similarity search** | "Find all restaurants within 2km of my location" |
| **Index (HNSW)** | Highway system connecting nearby locations for fast travel |
| **Metadata filter** | "Find nearby restaurants BUT only Italian ones" |

---

## 3. Technical Working (Step-by-Step)

### What is a Vector?

```
Text:                     Embedding Vector:
"machine learning" ──→    [0.12, -0.34, 0.56, 0.78, ..., 0.23]
                          ╰─────── 1536 dimensions ──────────╯

Each dimension captures some aspect of meaning:
  Dimension 1: technical vs casual
  Dimension 2: positive vs negative sentiment
  Dimension 3: abstract vs concrete
  ... (learned automatically by the model)

Similar texts → similar vectors → close in vector space
```

### How Similarity Search Works

```
┌──────────────────────────────────────────────────────────┐
│         VECTOR SIMILARITY SEARCH                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Query: "How to deploy Node.js?"                         │
│  Query Vector: [0.45, -0.12, 0.78, ...]                 │
│                                                          │
│  Stored Vectors:                                         │
│  ┌──────────────────────────────────┬──────────┐         │
│  │ Document                         │ Cosine   │         │
│  ├──────────────────────────────────┼──────────┤         │
│  │ "Deploy Express to AWS"          │ 0.94 ✅  │         │
│  │ "Node.js production setup"       │ 0.91 ✅  │         │
│  │ "Docker container deployment"    │ 0.85 ✅  │         │
│  │ "React frontend basics"          │ 0.42 ❌  │         │
│  │ "SQL database queries"           │ 0.31 ❌  │         │
│  └──────────────────────────────────┴──────────┘         │
│                                                          │
│  Return top-k (k=3) most similar documents               │
│                                                          │
│  Distance Metrics:                                       │
│  ├── Cosine: angle between vectors (most common)         │
│  ├── Euclidean (L2): straight-line distance              │
│  └── Dot Product: magnitude + direction                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### HNSW Index (Hierarchical Navigable Small World)

```
┌──────────────────────────────────────────────────────────┐
│              HNSW INDEX                                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Layer 3 (sparse):    A ──────── B                       │
│                       │                                  │
│  Layer 2:         A ──── C ──── B                        │
│                   │      │      │                        │
│  Layer 1:     A ── D ── C ── E ── B ── F                │
│               │    │    │    │    │    │                  │
│  Layer 0:   A-G-D-H-C-I-E-J-B-K-F-L (all nodes)        │
│                                                          │
│  Search process:                                         │
│  1. Start at top layer → find closest node               │
│  2. Drop to next layer → refine search                   │
│  3. Repeat until bottom layer                            │
│  4. Return k nearest neighbors                           │
│                                                          │
│  Why fast?                                               │
│  ├── Skip connections (like express highway)             │
│  ├── O(log n) search time vs O(n) brute force            │
│  └── 1M vectors: ~20 comparisons vs 1M comparisons      │
│                                                          │
│  Parameters:                                             │
│  ├── M: max connections per node (16 default)            │
│  ├── ef_construction: build quality (200 default)        │
│  └── ef_search: search quality (higher = slower + better)│
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Vector Database Comparison

```
┌─────────────────┬──────────────┬───────────────┬───────────────┐
│ Feature         │ Pinecone     │ Weaviate      │ pgvector      │
├─────────────────┼──────────────┼───────────────┼───────────────┤
│ Type            │ Managed SaaS │ Self-hosted/  │ PostgreSQL    │
│                 │              │ Cloud         │ extension     │
├─────────────────┼──────────────┼───────────────┼───────────────┤
│ Max vectors     │ Billions     │ Billions      │ Millions      │
├─────────────────┼──────────────┼───────────────┼───────────────┤
│ Hybrid search   │ ❌ (sparse   │ ✅ Built-in   │ ✅ with FTS   │
│                 │  vectors)    │               │               │
├─────────────────┼──────────────┼───────────────┼───────────────┤
│ Metadata filter │ ✅           │ ✅            │ ✅ (SQL WHERE) │
├─────────────────┼──────────────┼───────────────┼───────────────┤
│ Index type      │ Proprietary  │ HNSW          │ HNSW/IVFFlat │
├─────────────────┼──────────────┼───────────────┼───────────────┤
│ Pricing         │ Pay per      │ Free self-    │ Free (part    │
│                 │ usage        │ hosted        │ of Postgres)  │
├─────────────────┼──────────────┼───────────────┼───────────────┤
│ Best for        │ Quick start  │ Full-featured │ Already using │
│                 │ production   │ AI apps       │ PostgreSQL    │
└─────────────────┴──────────────┴───────────────┴───────────────┘

Other options:
├── Qdrant: Rust-based, very fast, great filtering
├── Milvus: Distributed, enterprise scale
├── ChromaDB: Python-native, simple for prototyping
└── Redis (with vector module): If already using Redis
```

---

## 4. Where Used in Real Systems?

| System | Vector DB Use |
|---|---|
| **OpenAI (ChatGPT Retrieval)** | Store user-uploaded documents as embeddings |
| **Spotify** | Recommend songs based on audio embeddings |
| **Google Images** | Reverse image search using image embeddings |
| **E-commerce** | "Similar products" recommendations |
| **Security** | Face recognition using face embeddings |

---

## 5. Practical Example

### pgvector Setup + RAG (Node.js + PostgreSQL)

```javascript
const { Pool } = require('pg');
const { OpenAI } = require('openai');

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

// ========== SETUP ==========

async function setupVectorDB() {
  await pool.query(`CREATE EXTENSION IF NOT EXISTS vector;`);
  
  await pool.query(`
    CREATE TABLE IF NOT EXISTS documents (
      id SERIAL PRIMARY KEY,
      content TEXT NOT NULL,
      metadata JSONB DEFAULT '{}',
      embedding vector(1536),  -- OpenAI embedding size
      created_at TIMESTAMP DEFAULT NOW()
    );
  `);
  
  // HNSW index for fast similarity search
  await pool.query(`
    CREATE INDEX IF NOT EXISTS docs_embedding_idx
    ON documents
    USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 200);
  `);
  
  console.log('Vector DB setup complete');
}

// ========== EMBEDDING ==========

async function getEmbedding(text) {
  const response = await openai.embeddings.create({
    model: 'text-embedding-3-small',
    input: text,
  });
  return response.data[0].embedding;
}

// ========== INSERT DOCUMENTS ==========

async function insertDocument(content, metadata = {}) {
  const embedding = await getEmbedding(content);
  
  // pgvector expects array as string: '[0.1, 0.2, ...]'
  const vectorStr = `[${embedding.join(',')}]`;
  
  const result = await pool.query(
    `INSERT INTO documents (content, metadata, embedding)
     VALUES ($1, $2, $3::vector)
     RETURNING id`,
    [content, JSON.stringify(metadata), vectorStr]
  );
  
  return result.rows[0].id;
}

// Batch insert
async function insertDocuments(docs) {
  const results = [];
  for (const doc of docs) {
    const id = await insertDocument(doc.content, doc.metadata);
    results.push(id);
    console.log(`Inserted doc ${id}: ${doc.content.slice(0, 50)}...`);
  }
  return results;
}

// ========== SIMILARITY SEARCH ==========

async function searchSimilar(query, { topK = 5, threshold = 0.7, filter = {} } = {}) {
  const queryEmbedding = await getEmbedding(query);
  const vectorStr = `[${queryEmbedding.join(',')}]`;
  
  // Build metadata filter if provided
  let filterClause = '';
  const params = [vectorStr, topK];
  
  if (filter.source) {
    filterClause = `AND metadata->>'source' = $3`;
    params.push(filter.source);
  }
  
  const result = await pool.query(
    `SELECT
       id,
       content,
       metadata,
       1 - (embedding <=> $1::vector) AS similarity
     FROM documents
     WHERE 1 - (embedding <=> $1::vector) > ${threshold}
     ${filterClause}
     ORDER BY embedding <=> $1::vector
     LIMIT $2`,
    params
  );
  
  return result.rows;
}

// ========== HYBRID SEARCH (Vector + Full-Text) ==========

async function hybridSearch(query, topK = 5) {
  const queryEmbedding = await getEmbedding(query);
  const vectorStr = `[${queryEmbedding.join(',')}]`;
  
  // Combine vector similarity + full-text search
  const result = await pool.query(
    `WITH vector_results AS (
       SELECT id, content, metadata,
              1 - (embedding <=> $1::vector) AS vector_score,
              ROW_NUMBER() OVER (ORDER BY embedding <=> $1::vector) AS vector_rank
       FROM documents
       ORDER BY embedding <=> $1::vector
       LIMIT $2 * 2
     ),
     text_results AS (
       SELECT id, content, metadata,
              ts_rank(to_tsvector('english', content), plainto_tsquery('english', $3)) AS text_score,
              ROW_NUMBER() OVER (ORDER BY ts_rank(to_tsvector('english', content), plainto_tsquery('english', $3)) DESC) AS text_rank
       FROM documents
       WHERE to_tsvector('english', content) @@ plainto_tsquery('english', $3)
       LIMIT $2 * 2
     )
     SELECT 
       COALESCE(v.id, t.id) AS id,
       COALESCE(v.content, t.content) AS content,
       COALESCE(v.metadata, t.metadata) AS metadata,
       v.vector_score,
       t.text_score,
       -- Reciprocal Rank Fusion
       COALESCE(1.0 / (60 + v.vector_rank), 0) + 
       COALESCE(1.0 / (60 + t.text_rank), 0) AS rrf_score
     FROM vector_results v
     FULL OUTER JOIN text_results t ON v.id = t.id
     ORDER BY rrf_score DESC
     LIMIT $2`,
    [vectorStr, topK, query]
  );
  
  return result.rows;
}

// ========== USAGE EXAMPLE ==========

async function demo() {
  await setupVectorDB();
  
  // Index some documents
  await insertDocuments([
    { content: 'Our refund policy allows returns within 30 days of purchase. Items must be in original condition.', metadata: { source: 'policy', category: 'refunds' } },
    { content: 'Shipping is free for orders above ₹500. Standard delivery takes 5-7 business days.', metadata: { source: 'policy', category: 'shipping' } },
    { content: 'To reset your password, go to Settings > Security > Change Password.', metadata: { source: 'faq', category: 'account' } },
  ]);
  
  // Search
  const results = await searchSimilar('How can I return a product?');
  console.log('\n--- Search Results ---');
  results.forEach(r => {
    console.log(`[${r.similarity.toFixed(3)}] ${r.content}`);
  });
  
  // Hybrid search
  const hybrid = await hybridSearch('refund policy 30 days');
  console.log('\n--- Hybrid Results ---');
  hybrid.forEach(r => {
    console.log(`[RRF: ${r.rrf_score.toFixed(4)}] ${r.content}`);
  });
}

// demo();
```

### Pinecone Setup (Cloud)

```javascript
const { Pinecone } = require('@pinecone-database/pinecone');

const pinecone = new Pinecone({ apiKey: process.env.PINECONE_API_KEY });

async function setupPinecone() {
  // Create index (one-time)
  await pinecone.createIndex({
    name: 'knowledge-base',
    dimension: 1536,
    metric: 'cosine',
    spec: {
      serverless: {
        cloud: 'aws',
        region: 'us-east-1',
      },
    },
  });
}

async function upsertToPinecone(vectors) {
  const index = pinecone.Index('knowledge-base');
  
  // Namespace for multi-tenant isolation
  const ns = index.namespace('company-docs');
  
  await ns.upsert(vectors.map(v => ({
    id: v.id,
    values: v.embedding,
    metadata: { text: v.text, source: v.source },
  })));
}

async function queryPinecone(queryVector, topK = 5) {
  const index = pinecone.Index('knowledge-base');
  const ns = index.namespace('company-docs');
  
  return await ns.query({
    vector: queryVector,
    topK,
    includeMetadata: true,
    filter: { source: { $eq: 'handbook' } }, // Metadata filtering
  });
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using brute-force search on millions of vectors | Use HNSW or IVFFlat index for O(log n) search |
| Same embedding model for different languages | Use multilingual embedding model (e.g., `multilingual-e5`) |
| Not normalizing vectors before cosine similarity | Most embedding models output normalized vectors, verify |
| Storing full documents as single vectors | Chunk documents first, embed each chunk separately |
| Ignoring metadata filtering | Combine vector search with metadata filters (source, date) |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│            VECTOR DATABASES                               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Purpose: Store + search embeddings (semantic search)    │
│                                                          │
│  Key Concepts:                                           │
│  ├── Embedding: text/image → [0.12, -0.34, ...] vector  │
│  ├── Similarity: cosine, euclidean, dot product          │
│  ├── Index: HNSW (fast ANN search, O(log n))            │
│  └── Metadata: filter results (source, date, type)      │
│                                                          │
│  Options:                                                │
│  ├── Pinecone: managed, easiest to start                 │
│  ├── Weaviate: hybrid search, self-hosted                │
│  ├── pgvector: free, lives inside PostgreSQL             │
│  ├── Qdrant: Rust, fast, great filtering                 │
│  └── ChromaDB: Python, prototyping                       │
│                                                          │
│  Best Practice: hybrid search (vector + keyword)         │
│  + metadata filtering + re-ranking                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why can't we use a regular PostgreSQL B-tree index for vector search?**
2. **Explain HNSW indexing and why it's faster than brute-force.**
3. **When would you choose pgvector over Pinecone?**
4. **What is the "curse of dimensionality" in vector search?**
5. **Design the vector search backend for an e-commerce "similar products" feature.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** B-tree indexes work on ordered, scalar values (numbers, strings). They compare values using < > = operators. Vectors are high-dimensional arrays (1536 numbers) — "greater than" doesn't make sense for a vector. Vector search needs distance/similarity metrics (cosine, euclidean) which B-trees can't compute. HNSW and IVFFlat are purpose-built for approximate nearest neighbor (ANN) search in high-dimensional space.

**2.** HNSW = Hierarchical Navigable Small World graph. It builds a multi-layer graph: top layers have few nodes with long-range connections (highways), bottom layers have all nodes with short-range connections (local roads). Search: start at top, find approximate nearest, descend layer by layer, refine. Time: O(log n) vs brute-force O(n). For 1 million vectors: ~20 distance calculations vs 1 million. Trade-off: uses more memory (stores the graph), build time is slower, but query time is much faster. Parameters: M (connections per node, 16 default), ef_search (search breadth).

**3.** Choose pgvector when: (1) Already using PostgreSQL — no new infrastructure, (2) Need ACID transactions with vectors (e.g., update product embedding when product changes), (3) Metadata is complex and needs SQL joins, (4) <5 million vectors (pgvector handles this well), (5) Want to avoid vendor lock-in, (6) Cost-sensitive (pgvector is free). Choose Pinecone when: (1) Need billions of vectors, (2) Don't want to manage infrastructure, (3) Need global distribution, (4) Team doesn't have DB ops expertise, (5) Rapid prototyping — just API calls.

**4.** Curse of dimensionality: As dimensions increase, distances between all points become more similar. In 1536 dimensions, the nearest neighbor might only be slightly closer than the farthest point. This means: (1) Exact nearest neighbor search becomes less meaningful, (2) Index structures become less effective, (3) More data needed to maintain discrimination between similar/dissimilar. Mitigation: (1) Dimensionality reduction (PCA, but loses information), (2) Use ANN (approximate nearest neighbor) instead of exact — good enough for most applications, (3) Better embedding models that produce more discriminative vectors, (4) Combine with metadata filtering to reduce search space.

**5.** E-commerce similar products: (1) Generate product embeddings from title + description + image (multimodal). Use CLIP or product-specific embedding model. (2) Store in Qdrant/Weaviate with metadata: category, price_range, brand, in_stock. (3) On product page: query for top-10 similar, filter: same category, in_stock=true, price within ±30%. (4) Re-rank by: similarity score (60%) + sales_rank (20%) + margin (20%). (5) Cache results in Redis (product embeddings don't change often). (6) Update embeddings when product description changes (async job). (7) A/B test: does similarity-based recommendation improve conversion vs rule-based ("same brand")?

</details>

---

*Next: [03-context-management.md](./03-context-management.md)*
