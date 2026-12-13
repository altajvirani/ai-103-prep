# 01. Generative Apps & the Responses API

> **Exam Objectives Covered:**
> - Configure an application to connect to a Foundry project using Foundry SDKs.
> - Deploy and consume LLMs, small models, code models, reasoning models, and multimodal models.
> - Implement streaming, structured outputs, conversation state, and RAG in a generative application.

---

## 1. Choosing the Right SDK

| SDK | Package (Python) | Primary Use Case |
| :--- | :--- | :--- |
| **Foundry SDK** | `azure-ai-projects>=2.3.0` + `openai>=3.0.0` | **Default for AI-103:** Project ops (`AIProjectClient`), Responses API, Conversations, Prompt/Hosted Agents, Evaluations, Toolboxes |
| **Microsoft Agent Framework** | `agent-framework`, `agent-framework-foundry` | Multi-agent code orchestrations (`Sequential`, `Concurrent`, `Handoff`, `GroupChat`, `Magentic`) via `FoundryChatClient` |
| **OpenAI SDK (direct)** | `openai>=3.0.0` | Maximum OpenAI portability, lowest-latency Chat Completions/Embeddings, Sora 2 / Image APIs on `/openai/v1` |
| **LangChain Azure SDKs** | `langchain-azure-ai` | Integrating existing LangChain / LangGraph graphs with Foundry hosted agents |
| **Anthropic SDK** | `anthropic` | Calling Claude models deployed in Foundry (`/anthropic`) |

> **Deprecation Note:** The legacy **Assistants API** retires **August 26, 2026**. New apps must use the **Responses API** (`openai.responses.create`) and **Foundry Agent Service**.

---

## 2. Responses API vs. Chat Completions API

The **Responses API** is Microsoft Foundry's unified stateful inference interface powering models, tools, reasoning, and agents.

```mermaid
flowchart LR
    Client["App (project.get_openai_client())"] -->|"responses.create()"| RespAPI["Responses API (/openai/v1/responses)"]
    RespAPI -->|"conversation_id / previous_response_id"| State["Server-Side Conversation State"]
    RespAPI --> Tools["Built-in & MCP Tools"]
    RespAPI --> Model["Foundry Model (GPT / Reasoning / Multimodal)"]
```

| Feature | Chat Completions (`/chat/completions`) | Responses API (`/responses`) |
| :--- | :--- | :--- |
| **Conversation State** | Stateless (you resend full `messages[]` array) | Stateful via `conversation=conv.id` or `previous_response_id` (or stateless) |
| **Structured Output Param** | `response_format={"type": "json_schema", ...}` | `text={"format": {"type": "json_schema", ...}}` |
| **Built-in Tool Execution** | Client must execute all tool calls manually | Supports native server-side tools (File Search, Web Search, MCP, Code Interpreter) + function tools |
| **Reasoning Controls** | Limited | Full `reasoning={"mode": "pro", "effort": "medium", "summary": "auto"}` |
| **Output Access** | `resp.choices[0].message.content` | `resp.output_text` (shortcut) & typed `resp.output` items |

---

## 3. Core Patterns in Python

### A. Project Connection, Multi-Turn Conversations & Streaming
```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

project = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)
openai = project.get_openai_client()

# 1. Create server-side conversation for multi-turn memory
conversation = openai.conversations.create()

# 2. First turn (with streaming)
stream = openai.responses.create(
    model="gpt-5-mini",
    conversation=conversation.id,
    instructions="You are a concise Azure architect.",
    input="Compare Azure AI Search vs File Search in 2 lines.",
    stream=True,
)
for event in stream:
    if event.type == "response.output_text.delta":
        print(event.delta, end="", flush=True)

# 3. Follow-up turn automatically retains context via conversation.id
followup = openai.responses.create(
    model="gpt-5-mini",
    conversation=conversation.id,
    input="Which one supports SharePoint remote queries without ingestion?",
)
print("\nFollow-up:", followup.output_text)
```

### B. Structured JSON Outputs (Strict Schema)
Enforces exact JSON compliance (`strict=True`, `additionalProperties=False`) for downstream code/pipelines:

```python
schema = {
    "type": "object",
    "properties": {
        "service": {"type": "string"},
        "supports_rag": {"type": "boolean"},
        "max_latency_tier": {"type": "string", "enum": ["low", "medium", "high"]},
    },
    "required": ["service", "supports_rag", "max_latency_tier"],
    "additionalProperties": False,
}

response = openai.responses.create(
    model="gpt-5-mini",
    input="Analyze Foundry IQ for enterprise RAG.",
    text={
        "format": {
            "type": "json_schema",
            "name": "ServiceAnalysis",
            "strict": True,
            "schema": schema,
        }
    },
)
print(response.output_text)  # Guaranteed valid JSON matching schema
```

### C. Reasoning Models (`effort` & `summary`)
- `reasoning.effort` (`low` / `medium` / `high`): Controls compute spent on internal chain-of-thought before answering.
- `reasoning.mode` (`standard` / `pro` on supported models like `gpt-5.6`): Allocates deeper reasoning work for high-difficulty tasks.
- `reasoning.summary`: Returns a safe summary of reasoning steps (never attempt to extract raw hidden CoT tokens).
- *Note:* Classic sampling params (`temperature`, `top_p`) are often unsupported or fixed on dedicated reasoning models (`o3`, `o4-mini`).

---

## 4. Implementing RAG in a Generative App

Two primary RAG patterns exist on Azure:

| Pattern | How It Works | When to Use |
| :--- | :--- | :--- |
| **Classic RAG (Retrieve-Then-Generate)** | App queries Azure AI Search (hybrid + semantic ranker), injects top chunks into prompt, calls `responses.create()` | Simple deterministic Q&A, strict latency/cost budgets, custom query pipeline |
| **Agentic RAG (Foundry IQ)** | Agent plans subqueries from conversation history, calls Knowledge Base MCP across multiple sources in parallel, synthesizes cited answers | Conversational agents, complex multi-part questions, SharePoint + Blob + Web unified grounding |

```python
# Classic RAG pattern: Retrieve chunks -> Ground prompt -> Generate
# (See Module 05 for full SearchClient hybrid/semantic query code)
context_chunks = "\n".join([f"[{doc['title']}]: {doc['content']}" for doc in search_results])

rag_response = openai.responses.create(
    model="gpt-5-mini",
    instructions=(
        "Answer ONLY using the provided context. "
        "Cite sources as [title]. If missing, say 'I do not know.'"
    ),
    input=f"Context:\n{context_chunks}\n\nQuestion: What is the parental leave policy?",
)
print(rag_response.output_text)
```

---

## 5. Quick Check Questions
1. **You migrate an app from Chat Completions to the Responses API and want guaranteed schema-valid JSON output. Which parameter replaces `response_format`?**
   - *Answer:* `text={"format": {"type": "json_schema", "name": "...", "strict": True, "schema": ...}}`.
2. **Which two mechanisms preserve multi-turn conversation state in the Responses API without manually resending message history?**
   - *Answer:* Passing `conversation=conversation.id` (from `openai.conversations.create()`) or chaining `previous_response_id=response.id`.
3. **Why does Microsoft advise against using `temperature` or extracting raw chain-of-thought tokens on reasoning models?**
   - *Answer:* Reasoning models manage internal deliberation via `reasoning.effort`/`mode` (disallowing or ignoring `temperature`), and raw reasoning extraction violates policy—use the official `reasoning.summary` parameter instead.
