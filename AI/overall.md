
Software Systems
├╌╌ 1. `Traditional Software`
└╌╌ 2. `AI`
    ├╌╌ 2.1. `Rule-based AI` : separates facts and rules from an inference engine
    ┊   └╌╌ 2.1.1. Expert systems, Rule-based chatbots
    └╌╌ 2.2. `ML` : Learns patterns from data
        ├╌╌ 2.2.1. `Classical ML` : predictive tasks + manually chosen features + tabular data
        ┊   ├╌╌ 2.2.1.1. Linear Regression, Logistic Regression, Decision Trees, Random Forest, SVM
        └╌╌ 2.2.2. `Deep Learning` : Predictive AI < Generative AI < Agentic AI
            └╌╌ 2.2.2.1. `Neural Network` : multi-layer neural networks
                └╌╌ 2.2.2.1.1. `GEN AI`
                    ├╌╌ 2.2.2.1.1.1. `Language models`
                    ┊   └╌╌ 2.2.2.1.2.1.1. SLM, `LLM`(GPT, Claude, Gemini, Llama.) 
                    ├╌╌ 2.2.2.1.1.2. `Image models`
                    └╌╌ 2.2.2.1.1.3. `Audio models`

--------------------------------------------------------------------------------------------

# LLM

- `LLM`: model trained + on extensive text data + autoregressive LLMs generate text by repeatedly predicting the next token.

- Language models existed long before ChatGPT. 
- Modern LLMs generally have: Large neural networks with many parameters.
- GPT - Family of models

- `TRAINING`: training data -> learning[pre post fineTuning](Predict → Measure error → Adjust weights → Repeat) -> trained models (learned weights)

- `INFERENCE`: `Prompts` -> `Tokenization` -> `ContextWindow` (truncation/limit) -> `Embedding` -> `Transformer` (Attention + FFN) -> OutputToken -> [Loop back to ContextWindow]

- no verification -- `hallucinations` occur -- `RAG` and `tool calling` become useful
- @Most GenAI application developers work with already-trained models, rather than training their own LLMs

--------------------------------------------------------------------------------------------

# Prompts, Tokens & Context Window

- `Token`: any text fragment + imp for calc model usage, API costs and context limits
- `context window`: 
    - LLM can process only a limited number of tokens within a single inference sequence 
    - when conv becomes too large, app may truncate, summarize or selectively retrieve previous information

    ---------

    - Input Context: User prompt + `System instructions + Memory + Conversation history(Δ)`
        ↓ Input guardrails
    - LLM <-Execution guardrails-> `RAG` + `tool calling`
        ↓ Output guardrails
    - Personalized response

    ---------

    - User prompt
        ↓
    - Application
        ├── Calls embedding model
        ├── Searches vector DB using embedding
        ├── Retrieves relevant documents
        ├── Builds enriched prompt
        ├── Calls LLM
        └── Returns response
        ↓
    - User

    ----------

- model contains learned knowledge in its weights (compile time)
- context contains information supplied (runtime)  
- app manages conv state as underlying model does not automatically remember previous API requests
- RAG can happen before the first LLM call or during an iterative workflow

--------------------------------------------------------------------------------------------

# Embeddings, Semantic Search & VectorDB

- syntax -- grammatical
- semantics -- make sense (vs keyword match search)
- pragmatics -- context & usage

- `Embedding`: numerical vector
- `Embedding model` : 
    - Text to Numerical vector for Represent meaning
    - Example : Sentence-Transformers (number of dimensions is predefined by the model)
    - n-dimensional embedding -- one input is represented by n numbers
    - It is not necessarily one vector per input

- `VectorDB`: 
    - embeddings can be stored in vectorDB 
    - Vectors + IDs + Metadata(to combine similarity search with ordinary filters)
    - Example: Qdrant, Pinecone, Milvus, PostgreSQL(pgvector extension)
    - Sample: 
        {
            "id": "JIRA-101",
            "text": "Database connection timeout",
            "vector": [0.82, -0.31, 0.67, "..."],
            "metadata": {
                "project": "payments",
                "status": "resolved"
            }
        }

--------------------------------------------------------------------------------------------

# RAG

- LLM limitation: outdated learned knowledge + doesn't inherently know private data + can hallucinate
- So instead of retraining the model, we retrieve relevant documentation and provide it as context

- `RAG`: architectural pattern + retrieves relevant external info + supplies it to an LLM
    - Retrieval -- Fetch relevant information
    - Augmented -- Enrich the model's input with that information
    - Generation -- LLM generates an answer

- `Vector-based` RAG system
    - Documents
        ↓
    - Chunking (retrieval precision, reduces irrelevant info, within the context window)
        ↓
    - Embedding model
        ↓
    - Vector DB
- Vector-based ain't mandatory for RAG: keyword search, SQL retrieval

--------------------------------------------------------------------------------------------

# Tool/Fn Calling

- RAG : giving LLM knowledge. 
    - can be exposed as a tool: searchCompanyDocs(query)
- `Tool/Fn Calling`: giving LLM capabilities -- like fetch account balance through exposed fn
    - wrap: API, database query, local function, shell command or browser operation(Playwright).
    - can perform write operations too

- multi-round LLM tool calling:
              ┌→ Tool A ─┐
    LLM ──────┼→ Tool B ─┼→ Results → LLM
              └→ Tool C ─┘

- @This is largely backend engineering and orchestration, not model training.

--------------------------------------------------------------------------------------------

# MCP

- `MCP` -- open protocol -- for tool/fn calling
- the LLM requests a tool call:
    - .NET AI Application (Host App managing the interaction)
            ↕
    -   MCP Client (Communicates with an MCP server)
            ↕
    -       ↕  Streamable HTTP(MCP Protocol)
            ↕
    - Python FastMCP Server(Exposes capabilities)
            ↕
    - ClickHouse / PostgreSQL

--------------------------------------------------------------------------------------------

# Connectors, Plugins

- `Connectors`: 
    - provides the external integration
    - authentication, permissions, API integration and capabilities to search
    - Gmail, Github, Jira, Google Drive
- Plugins: 
    - packaged: Connector + Tools / MCP server + Skills + Optional UI

# Browser Automation & Computer Use

- Three ways AI interacts with software
    - API(Structured requests and responses)
    - Browser(DOM, buttons, forms)
    - Computer(Mouse, Keyboard)

--------------------------------------------------------------------------------------------

# AI Agents & Agentic AI

- `AI Agents`: 
    - system that uses an AI model 
    - to make decisions, take actions, observe results and work towards a goal
    - AI Agenets wraps the [LLM + Tools + Context / Memory + Instructions/Skills + Orchestration + Guardrails]
    - AI dynamically decides the execution flow within defined constraints.
    - Receive goal -> LLM decides(Search Jira, Inspect logs, Read source code, Query database, Repeat as needed) -> Final report
    - In an agent, the LLM can decide which tool to call next based on previous results.

- `AI Workflows`:
    - Developer decides the execution flow.
    - Predefined execution path
    - Receive ticket -> Retrieve similar tickets -> LLM analyses tickets -> Generate solution -> Send report
    - In a workflow, the developer defines when to call the LLM.

- Combine as hybrid: You give AI autonomy where reasoning is needed and retain programmatic control where reliability matters.

- `Agentic AI`:
    - An approach emphasizing autonomous, goal-directed behaviour
    - coordinates one or more agents, tools, memory, and guardrails
    - Example: Coding agent

- Technologies:
    - `LangChain` -- LLM application framework
    - `LangGraph` -- Stateful workflow and agent orchestration framework
    - `CrewAI` -- Agent and multi-agent framework
    - None of these is an LLM.

--------------------------------------------------------------------------------------------

# AI Memory

- Input Context: User prompt + `System instructions + Memory + Conversation history(Δ)`
    - Context -- Information currently available to the LLM
    - Memory -- Retains information across interactions

- An LLM is fundamentally stateless between independent inference requests
    - short-term memory -- conversation history -- In-memory state, Redis
    - long-term memory -- - user preferences, persistent facts -- PostgreSQL, Vector DB

--------------------------------------------------------------------------------------------

# Skills, SKILL.md & AGENTS.md

- `SKILL`: 
    - teaches AI how to perform a particular task without retraining it
    - Instead of repeating these instructions, you package them into a reusable skill
    - Across projects: java-code-review, database-migration-review
    - `progressive disclosure` - loading information when needed rather than putting everything into the context upfront
    - skills/
        └── java-code-review/
            ├── SKILL.md
            ├── scripts/
            ├── references/
            └── templates/

- `AGENTS.md`:
    - provides project-specific instructions to coding agents
    - project's engineering conventions
    - Usually project-specific: BarbRelay Project Instructions

# Planning & PLAN.md
    - Planning breaks a complex goal into manageable tasks.
    - A Markdown file used to maintain a task's implementation plan, decisions and progress.

# Hooks
    - LLM might forget or fail to follow post instructions tasks like run test
    - A hook is a mechanism that automatically executes predefined logic when a particular event occurs
    - Hooks are not inherently AI
    - Pre-execution hook and Post-execution hook

- Prompt     → What to do
- AGENTS.md  → What rules to follow
- SKILL.md   → How to perform a task
- PLAN.md    → What steps to take and track
- Tools      → How to execute actions
- Memory     → What to remember
- Hooks      → Automatic event-driven actions

--------------------------------------------------------------------------------------------

# Multi-Agent Systems

- Instead of one agent handling everything, we could assign different responsibilities to specialized agents
- Architect agent, Developer agent, Reviewer agent, Tester agent
- This provides separation of responsibilities, independent context and potential parallel execution
- Ways:
    - Parallel -- Independent agents work concurrently
    - Supervisor -- A supervisor dynamically delegates and coordinates tasks
- `A2A` (Agent-to-Agent) -- Protocol for communication between agents

--------------------------------------------------------------------------------------------

# Guardrails & AI Security

- `Guardrails`:  
    - mechanisms that constrain, validate and monitor AI behaviour to improve safety, security and reliability.
    - Input guardrails, Execution guardrails, Output guardrails

- `Prompt injection`:
    - occurs when untrusted input attempts to manipulate the AI into ignoring its intended instructions
    - Direct prompt injection -- User input
    - Indirect prompt injection -- Retrieved documents, websites, emails or tool results

- RBAC -- Restrict permissions
- Sandboxing -- Isolate execution
- Tool allowlist -- Restrict available tools
- Schema validation -- Validate inputs and outputs
- Rate limiting -- Control usage
- Token budget -- Limit inference consumption
- Execution timeout -- Prevent endless execution
- Human approval -- Authorize sensitive actions
- Data masking -- Protect sensitive information
- Hooks -- Automatically trigger checks
- Human-in-the-loop -- Introduces human review or approval

--------------------------------------------------------------------------------------------

# AI Evals (Evaluations)

- `Evals`:
    - systematic assessments used to measure the quality, correctness, safety and reliability of AI systems
    - Evaluators can be 
        - Rules -- Validate JSON schema or exact values
        - Human -- Expert reviews generated answers
        - LLM-as-a-judge -- Another LLM evaluates the response against criteria
    - Correctness, Relevance, Groundedness, Retrieval quality, Tool selection, Task success, Safety
    - Example: You hide the solutions and ask your AI application to suggest root causes and fixes. Then compare its suggestions against the actual resolutions.

--------------------------------------------------------------------------------------------

# AI Observability

- time taken splits
- tokens consumed, Cost per request
- correct or wrong response, if wrong why
- LLM calls, tools called
- context it received
- LLM latency, tools latency
- retrieval quality 
- Guardrail violations

- Langfuse -- LLM observability and evaluation
- LangSmith -- LLM tracing, debugging and evaluation
- Phoenix -- AI observability and evaluation

--------------------------------------------------------------------------------------------

# AI Engineering in Practice

- AI engineers: 
    - AI Research Scientist -- Develop new AI techniques and models
    - ML Engineer -- Train, deploy and optimize ML models
    - MLOps Engineer -- Manage model infrastructure and lifecycle
    - GenAI Engineer -- Build applications using generative models
    - Agentic AI Engineer -- Build goal-directed AI systems
    - AI Platform Engineer -- Build shared infrastructure for AI applications

- AI architecture:
    - User / Frontend
    - Backend API
    - AI Orchestration Layer (Agent loop, Planning, Memory, Skills, Guardrails, Hooks)
    - LLM(GPT / Claude / Gemini), RAG(Embeddings + Vector DB), Tools(MCP / APIs)
    - External Systems(Jira · GitHub · Databases · Logs)
    - Evals and Observability

- Languages:
    - Python -- LangChain, LangGraph, FastMCP
    - Java -- Spring AI, LangChain4j
    - C#/.NET -- Semantic Kernel, Microsoft Agent Framework
    - TypeScript -- Vercel AI SDK, LangChain.js
    - Rust -- Rig, direct LLM API integration

- Work
    - Integrate LLM APIs -- Backend
    - Build MCP servers -- Backend
    - Implement RAG pipelines -- Backend + Search
    - Manage agent execution -- Orchestration
    - Store conversation memory -- State management
    - Parallelize tool calls -- Concurrency
    - Implement guardrails -- Security
    - Manage retries and failures -- Distributed systems
    - Write evals -- Testing
    - Monitor token costs and latency -- Observability
    - Design prompts and skills -- AI-specific engineering

--------------------------------------------------------------------------------------------

