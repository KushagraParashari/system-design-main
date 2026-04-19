# 🧩 Context Management & Token Windows

---

## 1. Simple Explanation (Beginner Level)

**Context Window** = The "memory" of an LLM — how much text it can see at once. Like a whiteboard of fixed size: if you write too much, oldest text gets erased.

**Context Management** = Strategies to fit the most relevant information into that limited window.

```
GPT-4 Turbo: 128,000 tokens (~96,000 words)
Claude 3:    200,000 tokens (~150,000 words)
GPT-3.5:      4,096 tokens (~3,000 words)

1 token ≈ 0.75 words (English)
1 token ≈ 1-2 characters (Hindi/other scripts)

Problem: Your knowledge base = 10 million tokens
         Your LLM context = 128,000 tokens
         Solution = Context Management
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **Context window** | Your desk — limited workspace, can only have a few books open |
| **Token limit** | Desk size — can't make it bigger |
| **Context management** | Deciding which books/pages to keep open |
| **Summarization** | Writing CliffsNotes instead of keeping the full book |
| **Sliding window** | Moving the desk lamp to illuminate only the current section |
| **Conversation memory** | Secretary taking notes from past meetings (you don't remember everything) |

---

## 3. Technical Working (Step-by-Step)

### Token Window Architecture

```
┌──────────────────────────────────────────────────────────┐
│        LLM CONTEXT WINDOW (128K tokens)                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │ System Prompt (~500 tokens)                       │    │
│  │ "You are a helpful customer support agent..."     │    │
│  └──────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────┐    │
│  │ Retrieved Context / RAG chunks (~2000 tokens)     │    │
│  │ [Document 1: Refund policy...]                    │    │
│  │ [Document 2: Return process...]                   │    │
│  └──────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────┐    │
│  │ Conversation History (~1000 tokens)               │    │
│  │ User: "I bought a laptop last week"               │    │
│  │ Assistant: "I can help with that..."              │    │
│  │ User: "I want to return it"                       │    │
│  │ Assistant: "Sure, let me check the policy..."     │    │
│  └──────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────┐    │
│  │ Current User Message (~100 tokens)                │    │
│  │ "What documents do I need?"                       │    │
│  └──────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────┐    │
│  │ ← REMAINING for RESPONSE (~124,400 tokens)       │    │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
│  Total: system + context + history + message ≤ 128K      │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Context Management Strategies

```
┌──────────────────────────────────────────────────────────┐
│        STRATEGY 1: SLIDING WINDOW                         │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Keep only the last N messages:                          │
│                                                          │
│  Conversation: [msg1, msg2, msg3, msg4, msg5, msg6]      │
│  Window size: 4                                          │
│  Sent to LLM: [msg3, msg4, msg5, msg6]                  │
│                                                          │
│  ✅ Simple, predictable token usage                      │
│  ❌ Loses early context ("I told you my name is Keshav") │
│                                                          │
├──────────────────────────────────────────────────────────┤
│        STRATEGY 2: SUMMARIZE + KEEP RECENT               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  When conversation exceeds threshold:                    │
│  1. Summarize old messages into 1 paragraph              │
│  2. Keep summary + recent N messages                     │
│                                                          │
│  [Summary: "User wants to return a laptop bought         │
│   last week. Already provided order ID #12345."]         │
│  + [msg5, msg6]  (recent messages)                       │
│                                                          │
│  ✅ Preserves key facts from early conversation          │
│  ❌ Summary might miss important details                 │
│                                                          │
├──────────────────────────────────────────────────────────┤
│        STRATEGY 3: HIERARCHICAL MEMORY                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Short-term: Last 5 messages (full text)                 │
│  Medium-term: Summary of last 20 messages                │
│  Long-term: Key facts stored in DB                       │
│    → User preferences, past interactions                 │
│                                                          │
│  Context = long-term facts + medium summary + recent     │
│                                                          │
│  ✅ Best of all worlds                                   │
│  ❌ Complex to implement, extra LLM calls for summary    │
│                                                          │
├──────────────────────────────────────────────────────────┤
│        STRATEGY 4: SEMANTIC WINDOW                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Instead of keeping last N messages,                     │
│  keep messages MOST RELEVANT to current query.           │
│                                                          │
│  1. Embed current message                                │
│  2. Compare with all past messages (embeddings)          │
│  3. Include top-k most relevant past messages            │
│                                                          │
│  ✅ Always includes relevant context                     │
│  ❌ Might miss sequential flow of conversation           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Token Counting

```
┌──────────────────────────────────────────────────────────┐
│           TOKEN COUNTING                                  │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  "Hello, how are you?" = 6 tokens                        │
│  "Keshav" = 2 tokens (less common words split)           │
│  "Artificial Intelligence" = 2 tokens                    │
│  "supercalifragilisticexpialidocious" = 9 tokens         │
│                                                          │
│  Tokenizer: BPE (Byte Pair Encoding)                     │
│  Splits words into subword units:                        │
│  "unbelievable" → ["un", "believ", "able"]               │
│                                                          │
│  Cost Formula:                                           │
│  Total cost = (input_tokens + output_tokens) × price     │
│                                                          │
│  GPT-4 Turbo:                                            │
│  Input:  $10 per 1M tokens                               │
│  Output: $30 per 1M tokens                               │
│                                                          │
│  10K token conversation:                                 │
│  Cost = (8K input × $10/1M) + (2K output × $30/1M)      │
│       = $0.08 + $0.06 = $0.14 per conversation           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| System | Context Management Strategy |
|---|---|
| **ChatGPT** | Sliding window + conversation forking |
| **Claude** | 200K window, handles entire codebases |
| **Customer support AI** | Hierarchical memory (past tickets in DB) |
| **Code assistants** | Semantic window (relevant files only) |
| **AI agents (AutoGPT)** | Long-term memory in vector DB + working memory in context |

---

## 5. Practical Example

### Complete Context Manager (Node.js)
```javascript
const { OpenAI } = require('openai');
const { encoding_for_model } = require('tiktoken');

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

class ContextManager {
  constructor(options = {}) {
    this.maxContextTokens = options.maxContextTokens || 8000;
    this.maxHistoryMessages = options.maxHistoryMessages || 20;
    this.summaryThreshold = options.summaryThreshold || 3000; // Summarize when history exceeds this
    this.model = options.model || 'gpt-4-turbo';
    this.encoder = encoding_for_model(this.model);
    
    // Memory layers
    this.systemPrompt = '';
    this.longTermFacts = [];    // Key facts (stored in DB)
    this.conversationSummary = '';  // Summary of old messages
    this.recentMessages = [];  // Recent full messages
    this.retrievedContext = []; // RAG chunks
  }

  // Count tokens in a string
  countTokens(text) {
    return this.encoder.encode(text).length;
  }

  // Count tokens in messages array
  countMessagesTokens(messages) {
    let total = 0;
    for (const msg of messages) {
      total += this.countTokens(msg.role) + this.countTokens(msg.content) + 4; // overhead per message
    }
    return total + 2; // reply priming
  }

  // Set system prompt
  setSystemPrompt(prompt) {
    this.systemPrompt = prompt;
  }

  // Add a long-term fact (from DB, user profile, etc.)
  addFact(fact) {
    this.longTermFacts.push(fact);
  }

  // Add RAG context
  setRetrievedContext(chunks) {
    this.retrievedContext = chunks;
  }

  // Add a message to history
  async addMessage(role, content) {
    this.recentMessages.push({ role, content });
    
    // Check if we need to summarize
    const historyTokens = this.countMessagesTokens(this.recentMessages);
    if (historyTokens > this.summaryThreshold) {
      await this.summarizeOldMessages();
    }
  }

  // Summarize older messages to save tokens
  async summarizeOldMessages() {
    if (this.recentMessages.length <= 4) return; // Keep at least last 4
    
    // Split: old messages → summarize, keep recent 4
    const oldMessages = this.recentMessages.slice(0, -4);
    const recentMessages = this.recentMessages.slice(-4);
    
    const oldText = oldMessages
      .map(m => `${m.role}: ${m.content}`)
      .join('\n');
    
    const summaryResponse = await openai.chat.completions.create({
      model: 'gpt-4-turbo',
      messages: [
        {
          role: 'system',
          content: 'Summarize this conversation into key facts and decisions. Be concise. Preserve: user name, preferences, decisions, action items.',
        },
        { role: 'user', content: oldText },
      ],
      max_tokens: 300,
      temperature: 0,
    });
    
    const newSummary = summaryResponse.choices[0].message.content;
    
    // Merge with existing summary
    if (this.conversationSummary) {
      this.conversationSummary = `${this.conversationSummary}\n\nUpdate: ${newSummary}`;
    } else {
      this.conversationSummary = newSummary;
    }
    
    this.recentMessages = recentMessages;
    console.log(`Summarized ${oldMessages.length} messages → ${this.countTokens(newSummary)} tokens`);
  }

  // Build final messages array for LLM
  buildMessages(userMessage) {
    const messages = [];
    let usedTokens = 0;
    const budget = this.maxContextTokens;
    
    // 1. System prompt (always included)
    let systemContent = this.systemPrompt;
    
    // 2. Add long-term facts to system prompt
    if (this.longTermFacts.length > 0) {
      systemContent += `\n\nKey facts about this user:\n${this.longTermFacts.map(f => `- ${f}`).join('\n')}`;
    }
    
    // 3. Add conversation summary
    if (this.conversationSummary) {
      systemContent += `\n\nPrevious conversation summary:\n${this.conversationSummary}`;
    }
    
    messages.push({ role: 'system', content: systemContent });
    usedTokens += this.countTokens(systemContent) + 4;
    
    // 4. Add retrieved RAG context
    if (this.retrievedContext.length > 0) {
      const contextText = this.retrievedContext
        .map((c, i) => `[Source ${i + 1}]: ${c}`)
        .join('\n\n');
      
      const contextTokens = this.countTokens(contextText);
      if (usedTokens + contextTokens < budget * 0.5) { // Max 50% for context
        messages.push({
          role: 'system',
          content: `Relevant documents:\n${contextText}`,
        });
        usedTokens += contextTokens + 4;
      }
    }
    
    // 5. Add recent messages (newest first, stop when budget exceeded)
    const userMsgTokens = this.countTokens(userMessage) + 4;
    const remainingBudget = budget - usedTokens - userMsgTokens - 500; // 500 for response
    
    const messagesToInclude = [];
    let historyTokens = 0;
    
    for (let i = this.recentMessages.length - 1; i >= 0; i--) {
      const msg = this.recentMessages[i];
      const msgTokens = this.countTokens(msg.content) + 4;
      
      if (historyTokens + msgTokens > remainingBudget) break;
      
      messagesToInclude.unshift(msg);
      historyTokens += msgTokens;
    }
    
    messages.push(...messagesToInclude);
    
    // 6. Current user message
    messages.push({ role: 'user', content: userMessage });
    
    const totalTokens = usedTokens + historyTokens + userMsgTokens;
    console.log(`Context: ${totalTokens}/${budget} tokens | ` +
      `System: ${usedTokens} | History: ${historyTokens} (${messagesToInclude.length} msgs) | ` +
      `User: ${userMsgTokens}`);
    
    return messages;
  }

  // Send message and get response
  async chat(userMessage) {
    await this.addMessage('user', userMessage);
    
    const messages = this.buildMessages(userMessage);
    
    const response = await openai.chat.completions.create({
      model: this.model,
      messages,
      temperature: 0.7,
      max_tokens: 1000,
    });
    
    const assistantMessage = response.choices[0].message.content;
    await this.addMessage('assistant', assistantMessage);
    
    return {
      answer: assistantMessage,
      usage: response.usage,
    };
  }

  // Get stats
  getStats() {
    return {
      recentMessages: this.recentMessages.length,
      hasSummary: !!this.conversationSummary,
      summaryTokens: this.conversationSummary ? this.countTokens(this.conversationSummary) : 0,
      factsCount: this.longTermFacts.length,
      retrievedChunks: this.retrievedContext.length,
    };
  }
}

// ========== USAGE ==========

async function main() {
  const ctx = new ContextManager({
    maxContextTokens: 8000,
    summaryThreshold: 2000,
    model: 'gpt-4-turbo',
  });
  
  ctx.setSystemPrompt('You are a friendly customer support agent for ShopMart.');
  ctx.addFact('User name: Keshav');
  ctx.addFact('Premium member since 2023');
  ctx.addFact('Preferred language: English');
  
  // Simulate RAG retrieval
  ctx.setRetrievedContext([
    'Refund policy: Full refund within 30 days. After 30 days, store credit only.',
    'Premium members get priority support and free returns.',
  ]);
  
  // Chat
  const r1 = await ctx.chat('Hi, I want to return a laptop I bought 2 weeks ago.');
  console.log('Bot:', r1.answer);
  
  const r2 = await ctx.chat('Order ID is #12345');
  console.log('Bot:', r2.answer);
  
  console.log('Stats:', ctx.getStats());
}

// main();
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Sending entire conversation history every time | Use sliding window or summarization |
| Not counting tokens before sending | Always count; truncate if needed |
| Ignoring system prompt token cost | System prompts can be 500-2000 tokens — budget for them |
| Using max context window for every request | Cost increases linearly with tokens — use only what's needed |
| No conversation summary for long chats | Summarize after 10-15 messages to preserve key facts |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       CONTEXT MANAGEMENT                                  │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Problem: LLM has fixed context window                   │
│  Solution: Fit most relevant info into that window       │
│                                                          │
│  Strategies:                                             │
│  ├── Sliding Window: keep last N messages                │
│  ├── Summarize + Recent: compress old, keep new          │
│  ├── Hierarchical: short/medium/long-term memory         │
│  └── Semantic: include most relevant past messages       │
│                                                          │
│  Token Budget:                                           │
│  ├── System prompt: 500-2000 tokens                      │
│  ├── RAG context: 1000-3000 tokens                       │
│  ├── Conversation history: 1000-3000 tokens              │
│  ├── User message: 50-500 tokens                         │
│  └── Response: 500-2000 tokens                           │
│                                                          │
│  Key: Count tokens (tiktoken), budget carefully,         │
│  summarize proactively, cache embeddings                 │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **What happens when conversation exceeds the context window limit?**
2. **Compare sliding window vs summarization — when to use which?**
3. **Design context management for a customer support chatbot handling 50+ message conversations.**
4. **How do you optimize token costs for a high-traffic AI application?**
5. **What is the "lost in the middle" problem and how does it affect context management?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** When conversation exceeds context window: (1) API returns an error if total tokens > model limit. (2) If you truncate from the beginning, the model "forgets" early context (user's name, original question). (3) If you truncate from the middle, model misses important details. Solutions: summarize old messages, use sliding window, or switch to a model with larger context window. Important: output tokens are also counted — set max_tokens on response to leave room.

**2.** Sliding window: Pros — simple, no extra API calls, predictable. Cons — loses early context completely. Best for: short-lived conversations (5-10 messages), FAQs, stateless queries. Summarization: Pros — preserves key facts, handles long conversations. Cons — extra API call for summary (cost + latency), summary might miss nuances. Best for: support tickets, ongoing projects, multi-session chats. Hybrid (recommended): Keep summary + last N messages. Update summary every 10-15 messages. Store key facts separately in a database.

**3.** Customer support with 50+ messages: (1) Short-term memory: last 6 messages (full text). (2) Medium-term: summarize every 10 messages, keep rolling summary (~300 tokens). (3) Long-term: store in database — ticket ID, customer info, issue category, resolution status, key decisions. (4) On each message: retrieve long-term facts from DB + RAG search for relevant KB articles + rolling summary + recent 6 messages. (5) Token budget: system prompt (500) + facts (200) + RAG (1500) + summary (300) + recent messages (1500) + user message (200) + response buffer (800) = ~5000 tokens per turn. (6) After resolution: store final summary in customer profile for future reference.

**4.** Token cost optimization: (1) Use cheaper models for summarization (GPT-3.5 for summaries, GPT-4 for answers). (2) Cache common responses — if same question is asked frequently, return cached answer. (3) Reduce system prompt — remove unnecessary instructions. (4) Limit RAG chunks — 3 chunks instead of 10. (5) Set max_tokens on response — prevent runaway generation. (6) Batch similar requests. (7) Use streaming — user sees response faster even if same cost. (8) Monitor with token tracking — per-user, per-conversation costs. (9) Prompt compression — tools like LLMLingua reduce prompt by 2-5x with minimal quality loss.

**5.** "Lost in the middle": Research shows LLMs pay most attention to the beginning and end of context, less to the middle. In a 128K context window with 20 retrieved documents, documents placed in positions 8-15 get less attention than positions 1-3 and 18-20. Impact on context management: (1) Put system prompt at the beginning (always attended to). (2) Put the most relevant RAG chunk first and the user message last. (3) Don't stuff 20 documents — use 3-5 highly relevant ones. (4) Re-rank retrieved documents and place best ones at start. (5) Consider "sandwich" approach: best context at beginning, second-best at end, rest in middle.

</details>

---

*Next: [04-workflow-engines.md](./04-workflow-engines.md)*
