# ⚙️ AI Workflow Engines & Agent Architectures

---

## 1. Simple Explanation (Beginner Level)

**AI Workflow Engine** = A framework that chains multiple LLM calls, tools, and logic steps together to solve complex tasks that one single LLM call can't handle.

```
Simple LLM call:
  User → LLM → Answer   (one shot)

AI Workflow:
  User → Plan → Search Web → Read Results → Think → 
         Search DB → Combine → Draft → Review → Answer
         (multi-step, uses tools, makes decisions)
```

**Agents** = AI systems that can decide WHICH tools to use and WHEN, in a loop, until the task is complete.

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **LLM** | A very smart employee |
| **Tool** | Employee's access card, calculator, phone |
| **Agent** | Employee who decides: "I need to call the client, then check inventory, then write a report" |
| **Chain** | A fixed recipe — "do step 1, then 2, then 3" |
| **Workflow engine** | The project management system that coordinates everything |
| **Memory** | Employee's notebook — notes from past steps |

---

## 3. Technical Working (Step-by-Step)

### Chain vs Agent Architecture

```
┌──────────────────────────────────────────────────────────┐
│       CHAIN (deterministic, fixed steps)                  │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Input → Step 1 → Step 2 → Step 3 → Output              │
│          (LLM)    (Tool)   (LLM)                         │
│                                                          │
│  Example: "Summarize this PDF"                           │
│  1. Extract text from PDF (tool)                         │
│  2. Chunk the text (code)                                │
│  3. Summarize each chunk (LLM)                           │
│  4. Combine summaries (LLM)                              │
│                                                          │
│  ✅ Predictable, debuggable, cheaper                     │
│  ❌ Can't handle unexpected situations                   │
│                                                          │
├──────────────────────────────────────────────────────────┤
│       AGENT (autonomous, dynamic steps)                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Input → Think → Act → Observe → Think → Act → Output   │
│          │               │                               │
│          │  ┌────────────┘                               │
│          │  │   (loop until done)                        │
│          │  │                                            │
│          ▼  ▼                                            │
│     ┌──────────────┐                                     │
│     │ Available     │                                    │
│     │ Tools:        │                                    │
│     │ - Web search  │                                    │
│     │ - Calculator  │                                    │
│     │ - Database    │                                    │
│     │ - File I/O    │                                    │
│     │ - Code exec   │                                    │
│     └──────────────┘                                     │
│                                                          │
│  ✅ Handles complex, open-ended tasks                    │
│  ❌ Unpredictable, expensive, can loop forever           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### ReAct Pattern (Reason + Act)

```
┌──────────────────────────────────────────────────────────┐
│        ReAct LOOP                                         │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  User: "What's the weather in the city where             │
│         Virat Kohli was born?"                            │
│                                                          │
│  Iteration 1:                                            │
│  ┌─────────────────────────────────────────────┐         │
│  │ THOUGHT: I need to find Virat Kohli's       │         │
│  │   birthplace first.                         │         │
│  │ ACTION: web_search("Virat Kohli birthplace")│         │
│  │ OBSERVATION: "Born in Delhi, India"         │         │
│  └─────────────────────────────────────────────┘         │
│                                                          │
│  Iteration 2:                                            │
│  ┌─────────────────────────────────────────────┐         │
│  │ THOUGHT: Birthplace is Delhi. Now I need    │         │
│  │   the current weather in Delhi.             │         │
│  │ ACTION: weather_api("Delhi, India")         │         │
│  │ OBSERVATION: "32°C, Sunny"                  │         │
│  └─────────────────────────────────────────────┘         │
│                                                          │
│  Iteration 3:                                            │
│  ┌─────────────────────────────────────────────┐         │
│  │ THOUGHT: I have all the info. Virat Kohli   │         │
│  │   was born in Delhi, and it's 32°C, Sunny.  │         │
│  │ ACTION: final_answer("The weather in Delhi, │         │
│  │   where Virat Kohli was born, is 32°C...")   │         │
│  └─────────────────────────────────────────────┘         │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Multi-Agent Architecture

```
┌──────────────────────────────────────────────────────────┐
│        MULTI-AGENT SYSTEM                                 │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  User Task: "Research and write a blog post about        │
│              serverless computing"                        │
│                                                          │
│  ┌──────────┐    assigns tasks    ┌──────────────┐       │
│  │ MANAGER  │ ──────────────────→ │ RESEARCHER   │       │
│  │ Agent    │                     │ Agent        │       │
│  │          │                     │ Tools:       │       │
│  │ Plans,   │                     │ - web_search │       │
│  │ assigns, │                     │ - read_paper │       │
│  │ reviews  │                     └──────┬───────┘       │
│  │          │                            │ findings      │
│  │          │ ◀───────────────────────────┘               │
│  │          │                                            │
│  │          │    assigns writing    ┌──────────────┐     │
│  │          │ ──────────────────→   │ WRITER       │     │
│  │          │                      │ Agent        │     │
│  │          │                      │ Tools:       │     │
│  │          │                      │ - text_edit  │     │
│  │          │                      └──────┬───────┘     │
│  │          │                             │ draft        │
│  │          │ ◀────────────────────────────┘              │
│  │          │                                            │
│  │          │    assigns review     ┌──────────────┐     │
│  │          │ ──────────────────→   │ REVIEWER     │     │
│  │          │                      │ Agent        │     │
│  │          │                      │ Checks:      │     │
│  │          │                      │ - factual    │     │
│  │          │                      │ - grammar    │     │
│  └──────────┘                      └──────────────┘     │
│                                                          │
│  Frameworks: CrewAI, AutoGen, LangGraph                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Tool Calling (Function Calling)

```
┌──────────────────────────────────────────────────────────┐
│        TOOL/FUNCTION CALLING                              │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  You define tools with JSON schema:                      │
│                                                          │
│  tools = [{                                              │
│    name: "get_weather",                                  │
│    description: "Get current weather for a city",        │
│    parameters: {                                         │
│      type: "object",                                     │
│      properties: {                                       │
│        city: { type: "string" },                         │
│        unit: { type: "string", enum: ["C", "F"] }        │
│      }                                                   │
│    }                                                     │
│  }]                                                      │
│                                                          │
│  Flow:                                                   │
│  1. User: "What's the weather in Delhi?"                 │
│  2. LLM returns: { tool: "get_weather",                  │
│                     args: { city: "Delhi", unit: "C" } } │
│  3. YOUR CODE calls the actual weather API               │
│  4. Result: { temp: 32, condition: "Sunny" }             │
│  5. Feed result back to LLM                              │
│  6. LLM: "It's 32°C and sunny in Delhi!"                │
│                                                          │
│  LLM NEVER calls the tool directly.                      │
│  LLM decides WHICH tool + arguments.                     │
│  YOUR CODE executes the tool.                            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| System | Architecture |
|---|---|
| **ChatGPT Plugins** | Agent with tool calling (web browse, code interpreter) |
| **GitHub Copilot Chat** | Chain: understand code → search repo → generate answer |
| **Perplexity AI** | Agent: search web → extract info → synthesize answer |
| **Customer support bots** | Workflow: classify intent → RAG → generate → human review |
| **AutoGPT / CrewAI** | Multi-agent: planner + researcher + coder + reviewer |

---

## 5. Practical Example

### AI Agent with Tool Calling (Node.js)
```javascript
const { OpenAI } = require('openai');

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

// ========== DEFINE TOOLS ==========

const tools = [
  {
    type: 'function',
    function: {
      name: 'search_database',
      description: 'Search the product database for items matching a query',
      parameters: {
        type: 'object',
        properties: {
          query: { type: 'string', description: 'Search query' },
          category: { type: 'string', enum: ['electronics', 'clothing', 'books'] },
          max_price: { type: 'number', description: 'Maximum price filter' },
        },
        required: ['query'],
      },
    },
  },
  {
    type: 'function',
    function: {
      name: 'get_order_status',
      description: 'Get the status of a customer order by order ID',
      parameters: {
        type: 'object',
        properties: {
          order_id: { type: 'string', description: 'The order ID (e.g., ORD-12345)' },
        },
        required: ['order_id'],
      },
    },
  },
  {
    type: 'function',
    function: {
      name: 'create_support_ticket',
      description: 'Create a customer support ticket for issues that need human review',
      parameters: {
        type: 'object',
        properties: {
          subject: { type: 'string' },
          description: { type: 'string' },
          priority: { type: 'string', enum: ['low', 'medium', 'high', 'urgent'] },
        },
        required: ['subject', 'description', 'priority'],
      },
    },
  },
];

// ========== TOOL IMPLEMENTATIONS ==========

const toolImplementations = {
  async search_database({ query, category, max_price }) {
    // Simulated database search
    console.log(`  🔍 Searching DB: "${query}" | Category: ${category || 'all'} | Max: ₹${max_price || 'any'}`);
    return [
      { id: 'P001', name: 'MacBook Air M3', price: 114900, category: 'electronics', stock: 5 },
      { id: 'P002', name: 'ThinkPad X1', price: 98000, category: 'electronics', stock: 3 },
    ];
  },

  async get_order_status({ order_id }) {
    console.log(`  📦 Checking order: ${order_id}`);
    return {
      order_id,
      status: 'shipped',
      tracking: 'TRK-987654',
      estimated_delivery: '2025-01-20',
      items: ['MacBook Air M3'],
    };
  },

  async create_support_ticket({ subject, description, priority }) {
    console.log(`  🎫 Creating ticket: [${priority}] ${subject}`);
    return { ticket_id: 'TKT-54321', status: 'created', assigned_to: 'support-team' };
  },
};

// ========== AGENT LOOP ==========

async function runAgent(userMessage, maxIterations = 5) {
  const messages = [
    {
      role: 'system',
      content: `You are a helpful shopping assistant for ShopMart.
Use the available tools to help customers. 
If you can't resolve an issue, create a support ticket.
Always be polite and concise.`,
    },
    { role: 'user', content: userMessage },
  ];

  console.log(`\n👤 User: ${userMessage}`);

  for (let i = 0; i < maxIterations; i++) {
    const response = await openai.chat.completions.create({
      model: 'gpt-4-turbo',
      messages,
      tools,
      tool_choice: 'auto', // LLM decides whether to use a tool
    });

    const choice = response.choices[0];
    const assistantMessage = choice.message;
    messages.push(assistantMessage);

    // If no tool calls, we have the final answer
    if (!assistantMessage.tool_calls || assistantMessage.tool_calls.length === 0) {
      console.log(`🤖 Agent: ${assistantMessage.content}`);
      return assistantMessage.content;
    }

    // Execute each tool call
    for (const toolCall of assistantMessage.tool_calls) {
      const fnName = toolCall.function.name;
      const fnArgs = JSON.parse(toolCall.function.arguments);
      
      console.log(`  🔧 Tool: ${fnName}(${JSON.stringify(fnArgs)})`);
      
      const result = await toolImplementations[fnName](fnArgs);
      
      // Feed result back to LLM
      messages.push({
        role: 'tool',
        tool_call_id: toolCall.id,
        content: JSON.stringify(result),
      });
    }
    
    console.log(`  ↩️  Iteration ${i + 1} complete, continuing...`);
  }

  return 'I apologize, but I was unable to complete the request within the allowed steps.';
}

// ========== WORKFLOW CHAIN ==========

async function processCustomerQuery(query) {
  // Step 1: Classify intent
  const classifyResponse = await openai.chat.completions.create({
    model: 'gpt-4-turbo',
    messages: [
      { role: 'system', content: 'Classify the customer query into: product_search, order_status, complaint, general. Reply with just the category.' },
      { role: 'user', content: query },
    ],
    max_tokens: 10,
  });
  const intent = classifyResponse.choices[0].message.content.trim().toLowerCase();
  console.log(`Intent: ${intent}`);

  // Step 2: Route based on intent
  switch (intent) {
    case 'product_search':
      return runAgent(query);
    case 'order_status':
      return runAgent(query);
    case 'complaint':
      // Complaints always create tickets
      return runAgent(`${query}\n\n[SYSTEM: This is a complaint. Create a support ticket with high priority.]`);
    default:
      // Simple questions — direct LLM answer (no tools)
      const response = await openai.chat.completions.create({
        model: 'gpt-4-turbo',
        messages: [
          { role: 'system', content: 'You are a helpful shopping assistant. Answer general questions briefly.' },
          { role: 'user', content: query },
        ],
      });
      return response.choices[0].message.content;
  }
}

// Usage:
// await processCustomerQuery("Where is my order ORD-12345?");
// await processCustomerQuery("Show me laptops under ₹1,00,000");
// await processCustomerQuery("My laptop arrived broken!");
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Agent with no iteration limit | Always set maxIterations (5-10) to prevent infinite loops |
| Tool descriptions too vague | Write clear, specific tool descriptions — LLM reads them |
| Giving agent too many tools (20+) | Keep to 5-10 focused tools; LLM gets confused with too many |
| No error handling for tool failures | Wrap tool execution in try/catch, feed error back to LLM |
| Using agents for simple fixed tasks | Use chains for predictable workflows, agents for open-ended tasks |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       AI WORKFLOW ENGINES                                 │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Chain: Fixed steps (Input → LLM → Tool → LLM → Out)    │
│  Agent: Dynamic steps (Think → Act → Observe → loop)     │
│  Multi-Agent: Multiple specialists coordinated           │
│                                                          │
│  Key Patterns:                                           │
│  ├── ReAct: Reason + Act in a loop                       │
│  ├── Tool Calling: LLM decides tools, you execute        │
│  ├── Plan-and-Execute: Plan first, then execute steps    │
│  └── Multi-Agent: Manager → Workers (specialized)        │
│                                                          │
│  Frameworks:                                             │
│  ├── LangChain/LangGraph: most popular, Python/JS        │
│  ├── CrewAI: multi-agent, role-based                     │
│  ├── AutoGen: Microsoft's multi-agent framework          │
│  └── Vercel AI SDK: React + streaming + tools            │
│                                                          │
│  Best Practice: Start with chains, add agents only       │
│  when flexibility is needed                              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **When should you use a chain vs an agent architecture?**
2. **Explain the ReAct (Reason + Act) pattern with an example.**
3. **What is the role of tool descriptions in function calling?**
4. **Design a multi-agent system for automated code review.**
5. **How do you prevent an AI agent from running forever or making mistakes?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Chain: Use when the workflow is predictable and the steps are known in advance. Examples: summarize a document (always: extract → chunk → summarize → combine), generate email from template (fill variables → format → send). Cheaper, faster, more debuggable. Agent: Use when the task is open-ended and requires dynamic decision-making. Examples: "Research this topic and write a report" (might need web search, might need database, depends on what it finds), customer support (might need order lookup, might need refund, might escalate). More flexible but unpredictable. Rule: start with chains, evolve to agents only when chains can't handle the variability.

**2.** ReAct loop example — Task: "Find the cheapest flight from Delhi to Mumbai on Jan 25": Thought 1: I need to search for flights on this route and date. Action 1: search_flights({from: "DEL", to: "BOM", date: "2025-01-25"}). Observation 1: [IndiGo ₹3,500, Air India ₹4,200, SpiceJet ₹3,100]. Thought 2: SpiceJet at ₹3,100 is cheapest, but I should check if it has good timing. Action 2: get_flight_details({flight: "SpiceJet", id: "SG-301"}). Observation 2: Departs 5:30 AM. Thought 3: 5:30 AM is very early. Let me check IndiGo which is only ₹400 more. Action 3: get_flight_details({flight: "IndiGo", id: "6E-201"}). Observation 3: Departs 10:15 AM. Thought 4: I have enough info. Final answer: "The cheapest is SpiceJet at ₹3,100 (5:30 AM). IndiGo at ₹3,500 (10:15 AM) is ₹400 more but at a better time."

**3.** Tool descriptions are CRITICAL because the LLM uses them to decide: (1) Whether to use a tool at all, (2) Which tool to use, (3) What arguments to pass. A vague description like "does stuff with data" will cause the LLM to misuse or ignore the tool. A good description: "Search the product catalog by name, category, or price range. Returns product name, price, and stock count. Use when the customer asks about available products." Include: what the tool does, what inputs it expects, what output it returns, when to use it. Tip: test with edge cases — "does the LLM pick the right tool for this query?"

**4.** Multi-agent code review system: (1) Manager Agent: receives PR diff, assigns to specialists. (2) Security Agent: checks for SQL injection, XSS, hardcoded secrets, insecure dependencies. Tools: grep for patterns, check CVE database. (3) Style Agent: checks coding standards, naming conventions, file organization. Tools: ESLint output parser. (4) Logic Agent: checks for bugs, edge cases, error handling. Tools: read related test files, trace function calls. (5) Performance Agent: checks for N+1 queries, memory leaks, unnecessary re-renders. Tools: analyze database queries, check complexity. (6) Manager collects all reviews, deduplicates, prioritizes, and generates final review comment. Use LangGraph or CrewAI. Each agent has a focused prompt and specialized tools.

**5.** Preventing agent issues: (1) Max iterations: hard limit (5-10 iterations), after which agent must return best answer or escalate. (2) Token budget: set max total tokens per agent run to prevent runaway costs. (3) Tool guardrails: validate tool inputs before execution (e.g., don't allow SQL DELETE). (4) Human-in-the-loop: for high-stakes actions (refunds, deletions), require human approval. (5) Timeout: set overall time limit (30 seconds). (6) Logging: log every thought, action, observation for debugging. (7) Fallback: if agent fails, fall back to simpler chain or human agent. (8) Rate limiting: limit how many times each tool can be called per run. (9) Sandboxing: run code execution tools in isolated containers. (10) Testing: test agents with adversarial inputs to find failure modes.

</details>

---

*Next: [05-realtime-ai-systems.md](./05-realtime-ai-systems.md)*
