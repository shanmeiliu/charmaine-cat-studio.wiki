Good question.

For **this Rust project**, I would actually remove LangChain and LangGraph from the main architecture unless you have a very specific reason to use them.

### LangChain

Originally:

```text
Python → LangChain → LLM
```

But now most production systems simply do:

```text
Python/Go/Rust
    ↓
OpenAI API
Anthropic API
Ollama API
```

without LangChain.

For your Go RAG project, you already discovered this pattern:

```text
Go
├── Retrieval
├── Reranking
├── Prompt Building
├── LLM Calls
└── Streaming
```

No LangChain needed.

The same applies in Rust.

---

### LangGraph

LangGraph is more interesting.

It is basically:

```text
State Machine + Agent Workflow
```

Example:

```text
User Question
      ↓
Rewrite Query
      ↓
Retrieve Docs
      ↓
Rerank
      ↓
Generate Answer
      ↓
Return Result
```

You can absolutely build that in Rust.

In fact, many Rust engineers would prefer:

```text
enum State {
    Retrieve,
    Rerank,
    Generate,
    Complete,
}
```

instead of pulling in LangGraph.

---

### Rust Agent Frameworks

There are some emerging Rust alternatives:

* rig
* swiftide
* llm-chain
* rs-agent
* async-openai

but none are anywhere near as mature as LangGraph.

For portfolio purposes, I'd actually be more impressed by:

```text
Charmaine Cat Studio
├── Rust
├── Axum
├── PostgreSQL
├── OpenAI/Ollama
├── PayPal
└── Custom Agent Workflow Engine
```

than:

```text
Charmaine Cat Studio
├── Python
└── LangGraph
```

because it demonstrates deeper engineering.

---

### What I would do

For v1:

```text
Rust
├── Axum
├── SQLx
├── PostgreSQL
├── OpenAI API
├── Ollama API
└── PayPal
```

For v2:

```text
AI Assistant

User
  ↓
Product Search
  ↓
Recommend Products
  ↓
Cart Assistant
  ↓
Checkout Assistant
```

implemented as a simple Rust workflow:

```rust
enum AssistantStep {
    SearchProducts,
    Recommend,
    AddToCart,
    Checkout,
}
```

---

### If you want to impress AI employers

One thing that would stand out on your resume is:

> Built a Rust-based agentic commerce platform featuring custom workflow orchestration, tool calling, product recommendation, payment integration, and AI-generated digital collectibles.

That sounds more unique than:

> Used LangChain and LangGraph.

Many candidates can use LangGraph. Fewer can build the workflow engine themselves.

Given your existing Go RAG experience, you're already close to building these workflows manually. Rust would be a natural next step and would show another systems language on your resume.
