# 02. Foundry Agents, Memory & Tool Integrations

> **Exam Objectives Covered:**
> - Define agent roles, goals, conversation tracking, and tool schemas.
> - Build agents integrating retrieval, function calling, and conversation memory (`PromptAgentDefinition` & Hosted Agents).
> - Integrate built-in, custom, MCP, Foundry IQ, Web IQ, Work IQ, Fabric IQ, Content Understanding, OpenAPI, and Azure Functions tools.

---

## 1. Agent Types & Identity in Microsoft Foundry

> **Critical 2026 Change:** Foundry agents are **no longer identified by a random GUID (`AgentID`)**. Instead, agents are stored as **named, immutable versioned assets** (`agent_name` + `agent_version`), invoked via `extra_body={"agent_reference": {"name": ..., "version": ..., "type": "agent_reference"}}` or `project.get_openai_client(agent_name=...)`.

| Agent Type | Definition & Execution | When to Use |
| :--- | :--- | :--- |
| **Prompt Agent** | Declarative (`PromptAgentDefinition`): model + instructions + tools + structured inputs; hosted/executed by Foundry Agent Service | Standard tool-calling, RAG, MCP, and workflow agents without custom runtime containers |
| **Hosted Agent** | Custom Python/C#/LangGraph code packaged as a container (via `azd ai agent init` + Agent Framework `FoundryChatClient`) and scaled by Foundry | Custom middleware, stateful loops, complex orchestration logic, or custom local tools |
| **Voice Agent** | Real-time speech-to-speech / telephony (`voice_agents.realtime` / Voice Live) | Low-latency spoken customer service or IVR |

**Foundry Toolkit for Visual Studio Code:** Enables local-first agent building, prompt debugging, tool inspection, MCP testing, tracing, and `azd` deployment directly from VS Code.

---

## 2. Agent Tool Execution Loop (How Function Calling Works)

```mermaid
sequenceDiagram
    participant App as Python App
    participant Agent as Foundry Agent (LLM)
    participant Tool as Local Function / Remote MCP

    App->>Agent: responses.create(input, agent_reference)
    Agent-->>App: output item: function_call (name, args, call_id)
    App->>Tool: Execute local function / approve MCP call
    Tool-->>App: Tool result (JSON / string)
    App->>Agent: responses.create(input=[function_call_output], previous_response_id)
    Agent-->>App: Final grounded output_text
```

---

## 3. Built-In & Enterprise Agent Tools Reference

| Tool Class (`azure.ai.projects.models`) | Purpose | Key Configuration |
| :--- | :--- | :--- |
| `FunctionTool` | Custom Python functions with strict JSON Schema | `name`, `description`, `parameters` (`additionalProperties: False`), `strict=True`; executed client-side |
| `FileSearchTool` | Built-in managed RAG over uploaded docs | `vector_store_ids=[vector_store.id]` |
| `CodeInterpreterTool` | Isolated Python sandbox for math, data analysis, charts | Optional `file_ids=[...]` or inline base64 CSV/files |
| `WebSearchTool` / `WebSearchPreviewTool` (**Web IQ**) | Real-time public web & image search grounding | Optional `search_content_types=["text", "image"]`; returns citations |
| `MCPTool` | Connects any remote Model Context Protocol server | `server_label`, `server_url`, `project_connection_id`, `allowed_tools`, `require_approval` (`"always"` / `"never"`) |
| **Foundry IQ** (`MCPTool` -> Knowledge Base) | Enterprise multi-source agentic RAG (AI Search, SharePoint, Blob, OneLake) | Endpoint: `{search_endpoint}/knowledgebases/{kb}/mcp`; `allowed_tools=["knowledge_base_retrieve"]` |
| **Work IQ** (`MCPTool`) | Microsoft 365 emails, chats, meetings, docs (plus publishing agents to Teams/M365 Copilot) | `server_url="https://workiq.svc.cloud.microsoft/mcp"`, OBO Entra connection |
| **Fabric IQ** (`MCPTool`) | OneLake Ontology (NL2Ontology), Power BI semantic models, Fabric Data Agents | OneLake endpoint discovery / workspace MCP URL, Entra OBO (`UserEntraToken`) |
| `OpenApiTool` / Azure Functions | Calls REST endpoints described by OpenAPI 3.0 spec or serverless Azure Functions | Spec JSON + auth connection (Managed Identity / API key in Key Vault) |
| **Toolboxes** (`.toolboxes`) | Reusable, versioned bundles of tools exposed via a single managed MCP endpoint | Centralizes credential management, versioning, and policy across agents |
| **Memory Search** (Preview) | Persists and recalls long-term user memories across separate conversations | Scoped per user/project |

---

## 4. Python Implementation Patterns

### A. Prompt Agent with `FunctionTool` & `FileSearchTool`
```python
import json, os
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import (
    PromptAgentDefinition,
    FunctionTool,
    FileSearchTool,
)

project = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)
openai = project.get_openai_client()

# 1. Create vector store for FileSearchTool
vs = openai.vector_stores.create(name="PolicyStore")
with open("return_policy.md", "rb") as f:
    openai.vector_stores.files.upload_and_poll(vector_store_id=vs.id, file=f)

# 2. Define strict custom FunctionTool
order_tool = FunctionTool(
    name="get_order_status",
    description="Look up shipping status for an order ID.",
    parameters={
        "type": "object",
        "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"],
        "additionalProperties": False,
    },
    strict=True,
)

# 3. Create versioned agent
agent = project.agents.create_version(
    agent_name="support-agent",
    definition=PromptAgentDefinition(
        model="gpt-5-mini",
        instructions="Check order status with get_order_status and policies via file search.",
        tools=[order_tool, FileSearchTool(vector_store_ids=[vs.id])],
    ),
)

# 4. Run conversation and handle function calls
conv = openai.conversations.create()
resp = openai.responses.create(
    conversation=conv.id,
    input="Where is order ORD-991 and can I return it after 20 days?",
    extra_body={"agent_reference": {"name": agent.name, "version": agent.version, "type": "agent_reference"}},
)

tool_outputs = []
for item in resp.output:
    if item.type == "function_call" and item.name == "get_order_status":
        args = json.loads(item.arguments)
        result = {"order_id": args["order_id"], "status": "Delivered 12 days ago"}
        tool_outputs.append({
            "type": "function_call_output",
            "call_id": item.call_id,
            "output": json.dumps(result),
        })

if tool_outputs:
    resp = openai.responses.create(
        conversation=conv.id,
        input=tool_outputs,
        extra_body={"agent_reference": {"name": agent.name, "version": agent.version, "type": "agent_reference"}},
    )
print(resp.output_text)
```

### B. Connecting an Agent to MCP & Foundry IQ (with Approval Gate)
```python
from azure.ai.projects.models import MCPTool, PromptAgentDefinition

# Connect to Foundry IQ Knowledge Base via MCP (no approval needed for read-only KB)
kb_tool = MCPTool(
    server_label="company-kb",
    server_url=f"{os.environ['SEARCH_ENDPOINT']}/knowledgebases/hr-kb/mcp?api-version=2025-11-01-preview",
    project_connection_id=os.environ["KB_CONNECTION_ID"],
    allowed_tools=["knowledge_base_retrieve"],
    require_approval="never",
)

# Connect to external write-capable MCP server with mandatory human approval
github_mcp = MCPTool(
    server_label="github",
    server_url="https://api.githubcopilot.com/mcp",
    project_connection_id="github-conn",
    require_approval="always",
)

agent = project.agents.create_version(
    agent_name="mcp-agent",
    definition=PromptAgentDefinition(
        model="gpt-5-mini",
        instructions="Always use company-kb for policies. Cite sources. Never fabricate.",
        tools=[kb_tool, github_mcp],
    ),
)
```

### C. Dynamic Runtime Configuration via `StructuredInputDefinition`
Instead of hardcoding tenant URLs or vector store IDs inside the agent definition, use Handlebar templates (`{{var}}`) + `structured_inputs`:
- Define `MCPTool(server_url="{{server_url}}")` or `FileSearchTool(vector_store_ids=["{{vs_id}}"])`.
- Declare `structured_inputs={"vs_id": StructuredInputDefinition(required=True, schema={"type": "string"})}` inside `PromptAgentDefinition`.
- Pass runtime values via `extra_body={"structured_inputs": {"vs_id": "vs_123"}}`.

### D. Integrating Content Understanding & Microsoft 365
- **Content Understanding as an Agent Tool:** Wrap a Content Understanding analyzer inside a `FunctionTool`, Azure Function, or MCP tool so the agent converts uploaded PDFs/images/audio/videos into grounded Markdown or JSON before reasoning.
- **Publishing to M365:** Foundry agents can be published directly to **Microsoft Teams** and **Microsoft 365 Copilot** while leveraging **Work IQ** (Entra OBO) to access emails, meetings, and SharePoint scoped to the logged-in user's permissions.

---

## 5. Quick Check Questions
1. **In Foundry SDK v2 (`azure-ai-projects>=2.3.0`), how are persisted agents identified and updated?**
   - *Answer:* By **`agent_name` and `agent_version`** (created via `project.agents.create_version()`), replacing legacy GUID `AgentID`s.
2. **You have 12 agents across your org that all need the same Jira, GitHub, and SQL MCP tools with centralized policy and auth. What Foundry feature simplifies this?**
   - *Answer:* **Foundry Toolboxes** (`.toolboxes`), which bundle tools into a versioned, policy-enforced, managed MCP endpoint.
3. **Why should `FunctionTool` parameters set `additionalProperties: False` and `strict: True`?**
   - *Answer:* Strict mode guarantees the model's generated tool arguments strictly conform to the JSON schema without unexpected or hallucinated fields.
