# 🤖 RAG Pipelines (Retrieval-Augmented Generation)

---

## 1. Simple Explanation (Beginner Level)

**RAG** = Give an AI model access to YOUR data. Instead of relying only on its training data, the AI **retrieves** relevant documents from your knowledge base and uses them to generate accurate answers.

```
Without RAG:
  User: "What's our company refund policy?"
  LLM: "I don't know your company's policy." (hallucination risk)

With RAG:
  User: "What's our company refund policy?"
  System: 
    1. Search your docs for "refund policy"
    2. Find: "policy.pdf → 30-day refund window..."
    3. Feed document + question to LLM
  LLM: "Your company offers a 30-day refund window..." ✅
```

---

## 2. Real-World Analogy

| RAG Concept | Analogy |
|---|---|
| **RAG pipeline** | Open-book exam — AI can look up answers in your textbooks |
| **Vector embedding** | Converting a book into a GPS coordinate — similar books are near each other |
| **Vector database** | Library organized by concept similarity (not alphabetically) |
| **Chunking** | Breaking a textbook into flashcard-sized pieces |
| **Retrieval** | Librarian finding the 5 most relevant flashcards for your question |
| **Generation** | Student writing an answer using those flashcards |

---

## 3. Technical Working (Step-by-Step)

### RAG Pipeline Architecture

```
┌──────────────────────────────────────────────────────────┐
│              RAG PIPELINE                                 │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  INDEXING PHASE (one-time, background):                  │
│                                                          │
│  Documents (PDF, docs, web pages)                        │
│       │                                                  │
│       ▼                                                  │
│  ┌──────────┐                                            │
│  │ Chunking  │ Split into 500-1000 token pieces          │
│  └────┬─────┘                                            │
│       │                                                  │
│       ▼                                                  │
│  ┌──────────┐                                            │
│  │ Embedding │ Convert text → vector (1536 dimensions)   │
│  │ Model     │ "refund policy" → [0.12, -0.34, 0.56...] │
│  └────┬─────┘                                            │
│       │                                                  │
│       ▼                                                  │
│  ┌──────────┐                                            │
│  │ Vector   │ Store vectors for similarity search        │
│  │ Database │ (Pinecone, Weaviate, pgvector)             │
│  └──────────┘                                            │
│                                                          │
│                                                          │
│  QUERY PHASE (every user question):                      │
│                                                          │
│  User Question                                           │
│       │                                                  │
│       ▼                                                  │
│  ┌──────────┐                                            │
│  │ Embed    │ Question → vector                          │
│  │ Question │                                            │
│  └────┬─────┘                                            │
│       │                                                  │
│       ▼                                                  │
│  ┌──────────┐                                            │
│  │ Vector   │ Find top-k most similar chunks             │
│  │ Search   │ cosine similarity / ANN                    │
│  └────┬─────┘                                            │
│       │  Retrieved chunks (context)                      │
│       ▼                                                  │
│  ┌──────────┐                                            │
│  │ LLM      │ Prompt: "Given this context: {chunks},    │
│  │ (GPT-4)  │  answer: {question}"                      │
│  └────┬─────┘                                            │
│       │                                                  │
│       ▼                                                  │
│  Answer (grounded in your documents)                     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Chunking Strategies

```
┌──────────────────────────────────────────────────────────┐
│              CHUNKING STRATEGIES                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. Fixed-size chunking:                                 │
│     Split every 500 tokens with 100 token overlap        │
│     Simple, works for most cases                         │
│                                                          │
│  2. Semantic chunking:                                   │
│     Split at paragraph/section boundaries                │
│     Better context preservation                          │
│                                                          │
│  3. Recursive chunking:                                  │
│     Try splitting by: \n\n → \n → . → space              │
│     Preserves natural boundaries                         │
│                                                          │
│  4. Document-aware chunking:                             │
│     Split by headings, chapters (for structured docs)    │
│     Best for manuals, documentation                      │
│                                                          │
│  Chunk size trade-off:                                   │
│  ├── Too small (100 tokens): loses context               │
│  ├── Too large (2000 tokens): dilutes relevance          │
│  └── Sweet spot: 500-1000 tokens with overlap            │
│                                                          │
│  Overlap: Include 10-20% of previous chunk               │
│  Why: Ensures context isn't cut mid-sentence             │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Vector Search (How Similarity Works)

```
Vector Space (simplified to 2D):

  "refund policy"     ●  ← Query vector
                     /|
                    / |
  "return process" ●  |  ← Very similar (cosine: 0.95)
                      |
  "shipping info"  ●  |  ← Somewhat similar (cosine: 0.72)
                      |
                      |
  "team structure" ●     ← Not similar (cosine: 0.15)

Cosine Similarity:
  1.0 = identical direction (same meaning)
  0.0 = orthogonal (unrelated)
 -1.0 = opposite

Embedding dimensions: 1536 (OpenAI) or 384-768 (open-source)
Actual similarity is computed in high-dimensional space
```

---

## 4. Where Used in Real Systems?

| Product | RAG Application |
|---|---|
| **ChatGPT (Custom GPTs)** | Upload files → RAG retrieval for answers |
| **GitHub Copilot** | Retrieves relevant code from your repository |
| **Notion AI** | Searches your Notion pages to answer questions |
| **Customer support bots** | Search knowledge base before answering |
| **Legal AI tools** | RAG over case law and contracts |

---

## 5. Practical Example

### Complete RAG Pipeline (Node.js)
```javascript
const { OpenAI } = require('openai');
const { PineconeClient } = require('@pinecone-database/pinecone');
const { RecursiveCharacterTextSplitter } = require('langchain/text_splitter');
const pdf = require('pdf-parse');
const fs = require('fs');

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const pinecone = new PineconeClient();

const INDEX_NAME = 'knowledge-base';
const EMBEDDING_MODEL = 'text-embedding-3-small';
const CHAT_MODEL = 'gpt-4-turbo';

// ========== INDEXING PHASE ==========

// Step 1: Load and chunk documents
async function loadAndChunkDocument(filePath) {
  const buffer = fs.readFileSync(filePath);
  const pdfData = await pdf(buffer);
  
  const splitter = new RecursiveCharacterTextSplitter({
    chunkSize: 500,        // ~500 tokens
    chunkOverlap: 100,     // 20% overlap
    separators: ['\n\n', '\n', '. ', ' ', ''],
  });
  
  const chunks = await splitter.createDocuments(
    [pdfData.text],
    [{ source: filePath, title: filePath.split('/').pop() }]
  );
  
  return chunks.map((chunk, i) => ({
    id: `${filePath}-chunk-${i}`,
    text: chunk.pageContent,
    metadata: {
      source: filePath,
      chunkIndex: i,
      ...chunk.metadata,
    },
  }));
}

// Step 2: Generate embeddings
async function generateEmbeddings(texts) {
  const response = await openai.embeddings.create({
    model: EMBEDDING_MODEL,
    input: texts,
  });
  return response.data.map(d => d.embedding);
}

// Step 3: Store in vector database
async function indexDocuments(chunks) {
  await pinecone.init({
    environment: 'us-east-1',
    apiKey: process.env.PINECONE_API_KEY,
  });
  
  const index = pinecone.Index(INDEX_NAME);
  
  // Batch embed and upsert (100 at a time)
  const batchSize = 100;
  for (let i = 0; i < chunks.length; i += batchSize) {
    const batch = chunks.slice(i, i + batchSize);
    const texts = batch.map(c => c.text);
    const embeddings = await generateEmbeddings(texts);
    
    const vectors = batch.map((chunk, j) => ({
      id: chunk.id,
      values: embeddings[j],
      metadata: { text: chunk.text, ...chunk.metadata },
    }));
    
    await index.upsert({ vectors });
    console.log(`Indexed ${i + batch.length}/${chunks.length} chunks`);
  }
}

// ========== QUERY PHASE ==========

// Step 4: Search for relevant chunks
async function searchRelevantChunks(query, topK = 5) {
  const queryEmbedding = await generateEmbeddings([query]);
  
  await pinecone.init({
    environment: 'us-east-1',
    apiKey: process.env.PINECONE_API_KEY,
  });
  
  const index = pinecone.Index(INDEX_NAME);
  
  const results = await index.query({
    vector: queryEmbedding[0],
    topK,
    includeMetadata: true,
  });
  
  return results.matches.map(match => ({
    text: match.metadata.text,
    score: match.score,
    source: match.metadata.source,
  }));
}

// Step 5: Generate answer with context
async function generateAnswer(question, retrievedChunks) {
  const context = retrievedChunks
    .map((c, i) => `[Source ${i + 1}: ${c.source}]\n${c.text}`)
    .join('\n\n---\n\n');
  
  const response = await openai.chat.completions.create({
    model: CHAT_MODEL,
    messages: [
      {
        role: 'system',
        content: `You are a helpful assistant that answers questions based ONLY on the provided context.
If the context doesn't contain the answer, say "I don't have enough information to answer that."
Always cite your sources using [Source N] notation.
Be concise and accurate.`,
      },
      {
        role: 'user',
        content: `Context:\n${context}\n\n---\n\nQuestion: ${question}`,
      },
    ],
    temperature: 0.1, // Low temperature for factual accuracy
    max_tokens: 1000,
  });
  
  return {
    answer: response.choices[0].message.content,
    sources: retrievedChunks.map(c => c.source),
    confidence: retrievedChunks[0]?.score || 0,
  };
}

// ========== FULL RAG QUERY ==========

async function askRAG(question) {
  console.log(`\nQuestion: ${question}`);
  
  // Retrieve
  const chunks = await searchRelevantChunks(question);
  console.log(`Found ${chunks.length} relevant chunks (top score: ${chunks[0]?.score})`);
  
  // Filter low-relevance chunks
  const relevantChunks = chunks.filter(c => c.score > 0.7);
  
  if (relevantChunks.length === 0) {
    return { answer: "I don't have enough relevant information.", sources: [] };
  }
  
  // Generate
  const result = await generateAnswer(question, relevantChunks);
  console.log(`Answer: ${result.answer}`);
  console.log(`Sources: ${result.sources.join(', ')}`);
  
  return result;
}

// Usage
// Index: await indexDocuments(await loadAndChunkDocument('./docs/handbook.pdf'));
// Query: await askRAG("What is our refund policy?");
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Chunks too large (2000+ tokens) | Use 500-1000 tokens with overlap |
| No overlap between chunks | 10-20% overlap preserves context |
| Using only embedding similarity | Add keyword search (hybrid search) for better recall |
| Not filtering low-relevance results | Set a similarity threshold (e.g., 0.7) |
| Stuffing too many chunks into prompt | Use top 3-5 most relevant chunks |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│             RAG PIPELINE                              │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Index: Documents → Chunk → Embed → Vector DB        │
│  Query: Question → Embed → Search → LLM → Answer    │
│                                                      │
│  Components:                                         │
│  ├── Chunking: 500-1000 tokens, with overlap         │
│  ├── Embedding: text-embedding-3-small (OpenAI)      │
│  ├── Vector DB: Pinecone, Weaviate, pgvector         │
│  ├── Search: cosine similarity, top-k                │
│  └── LLM: GPT-4, Claude (with retrieved context)    │
│                                                      │
│  Improve accuracy with:                              │
│  ├── Hybrid search (vector + keyword)                │
│  ├── Re-ranking retrieved chunks                     │
│  ├── Better chunking (semantic, document-aware)      │
│  └── Metadata filtering (date, source, category)    │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why use RAG instead of fine-tuning the LLM on your data?**
2. **What is the trade-off between chunk size and retrieval quality?**
3. **Design a RAG system for a legal firm with 100,000 contracts.**
4. **How does hybrid search (vector + keyword) improve RAG?**
5. **What is the "lost in the middle" problem and how do you solve it?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** RAG vs fine-tuning: RAG advantages: (1) No training required — add/remove documents instantly, (2) Always up-to-date — change documents, answers change, (3) Traceable — you can cite which document the answer came from, (4) Cheaper — no GPU training costs, (5) No hallucination about your data — LLM sees actual text. Fine-tuning advantages: (1) Better for teaching the model a specific style or format, (2) Lower latency (no retrieval step), (3) Works for tasks where retrieval isn't applicable (code generation style). Rule: RAG for factual Q&A over your data. Fine-tuning for style/format changes. Best: RAG + fine-tuned model together.

**2.** Small chunks (100-200 tokens): Pros — precise retrieval, less noise in results. Cons — loses context (a sentence without its paragraph is ambiguous), more chunks to search. Large chunks (1500-2000 tokens): Pros — more context per chunk, fewer chunks needed. Cons — dilutes relevance (chunk about "refund policy" also contains "shipping info"), wastes LLM context window. Sweet spot: 500-1000 tokens with 10-20% overlap. Advanced: use small chunks for retrieval but expand to parent chunk for context (parent document retriever pattern).

**3.** Legal RAG system: Indexing: OCR for scanned contracts, extract text from PDFs. Chunk by clause/section (not fixed-size). Store metadata: contract date, parties, type, jurisdiction. Embedding: legal-specific model (e.g., fine-tuned on legal corpus). Vector DB: pgvector (co-located with metadata in PostgreSQL). Query: hybrid search (vector + full-text for legal terms like "force majeure"). Re-rank results with a cross-encoder model. LLM: GPT-4 with strict instructions to cite clause numbers. Access control: filter by user permissions (which contracts they can access). Compliance: log all queries and answers for audit trail. Don't send confidential data to external APIs — use Azure OpenAI with data residency.

**4.** Hybrid search combines vector (semantic) + keyword (lexical) search. Vector search finds conceptually similar results ("refund" matches "return policy"). Keyword search finds exact matches ("GDPR Article 17" won't match semantically but matches exactly). Example: query "HIPAA compliance checklist" — vector search finds related health privacy documents, keyword search ensures "HIPAA" appears literally. Implementation: run both searches, combine scores (reciprocal rank fusion or weighted sum). Tools: Weaviate has built-in hybrid, or use pgvector + pg_trgm in PostgreSQL. Hybrid improves recall by 15-30% in most benchmarks.

**5.** "Lost in the middle": LLMs pay more attention to the beginning and end of their context window, and less to the middle. If the most relevant chunk is placed in the middle of 10 retrieved chunks, the LLM might ignore it. Solutions: (1) Reduce retrieved chunks — use only top 3-5 instead of 20, (2) Re-rank and put most relevant first, (3) Use a re-ranking model (Cohere Rerank, cross-encoder) to score relevance, (4) Summarize retrieved chunks before passing to LLM, (5) Use map-reduce: send each chunk separately to LLM, then combine answers.

</details>

---

*Next: [02-vector-databases.md](./02-vector-databases.md)*
