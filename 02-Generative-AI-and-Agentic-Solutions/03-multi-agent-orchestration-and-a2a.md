# 03. Multi-Agent Orchestration, Workflows, HITL & A2A

> **Exam Objectives Covered:**
> - Choose the right Microsoft custom agent development path.
> - Implement orchestrated multi-agent solutions (Foundry Workflows & Microsoft Agent Framework).
> - Build autonomous/semiautonomous workflows with safeguards and human-in-the-loop (HITL) approval controls.
> - Connect and expose remote agents via Agent2Agent (A2A) protocol.

---

## 1. Choosing the Right Custom Agent Development Path

| Platform / Tool | Target Builder | Best When |
| :--- | :--- | :--- |
| **M365 Copilot / Declarative Agents** | Low-code / JSON manifest | Extending Microsoft 365 Copilot out-of-the-box with enterprise plugins/connectors inside M365 UX |
| **Microsoft Copilot Studio** | App Makers / Low-code visual studio | Building business-process bots rapidly with Power Platform connectors & M365 publishing |
| **Microsoft 365 Agents SDK / Teams SDK** | Pro-code Developers | Multi-channel bots (Teams, Slack, Web, M365) with custom engine routing and Bot Framework compatibility |
| **Microsoft Foundry + Agent Framework** | Pro-code AI Engineers (Python / .NET) | **AI-103 Core:** Full control over models, tools, MCP, custom multi-agent orchestrations, RAG, hosted containers, and GenAIOps evals |

---

## 2. Foundry Workflows vs. Microsoft Agent Framework

- **Foundry Workflows (Visual / Declarative YAML):** Low-code orchestration inside Microsoft Foundry portal or VS Code (`Human in the loop`, `Sequential`, `Group chat` templates) with branching (`if/else`), variables, and repeatable multi-agent steps.
- **Microsoft Agent Framework (`agent-framework` + `agent-framework-foundry`):** Pro-code Python/.NET SDK built on `FoundryChatClient` (which wraps the Foundry SDK & Responses API). Supports both custom graphs (`WorkflowBuilder`) and 5 built-in multi-agent orchestrations:

```mermaid
flowchart LR
    S["Sequential (A -> B -> C)"]
    C["Concurrent (Fan-out / Aggregate)"]
    H["Handoff (Peer Transfer)"]
    G["Group Chat (Star + Speaker Selector)"]
    M["Magentic (Dynamic Manager Planner)"]
```

### Multi-Agent Orchestration Patterns Comparison
| Pattern (`agent_framework.orchestrations`) | Topology & Control Flow | Context Sharing | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Sequential** (`SequentialBuilder`) | Pipeline: Agent A -> Agent B -> Agent C | Output of one becomes input to next | Draft -> Review -> Translate; triage -> enrich -> respond |
| **Concurrent** (`ConcurrentBuilder`) | Fan-out/Fan-in: all agents run in parallel, aggregator merges | Independent execution over same input | Ensemble reasoning, parallel research (Legal + Finance + Tech) |
| **Handoff** (`HandoffBuilder`) | Decentralized peer-to-peer transfer (`handoff` vs `agent-as-tools`) | Full conversation transferred; receiving agent owns task | Interactive customer support routing (Triage -> Billing / Tech Support) |
| **Group Chat** (`GroupChatBuilder`) | Star topology with central orchestrator selecting next speaker (round-robin or LLM selector) | Orchestrator broadcasts responses so each agent's `AgentSession` stays synced | Collaborative debate, writer-critic iterative refinement |
| **Magentic** (`MagenticBuilder`) | Manager agent builds & adapts a dynamic execution plan in real time | Manager tracks progress ledger & delegates subtasks | Complex open-ended problems where steps aren't known upfront |

> **Exam Distinction — Handoff vs. Agent-as-Tools:**
> - **Handoff:** Control & full task ownership permanently transfer to the target agent; interactive back-and-forth with the user continues directly with the specialist.
> - **Agent-as-Tools:** A primary orchestrator calls sub-agents like tools for subtasks, retains overall ownership, and synthesizes the final response.

---

## 3. Code Example: Agent Framework Sequential & Concurrent Flows

```python
import asyncio, os
from agent_framework import Agent, WorkflowBuilder
from agent_framework.foundry import FoundryChatClient
from agent_framework.orchestrations import ConcurrentBuilder, SequentialBuilder
from azure.identity import AzureCliCredential

async def main():
    client = FoundryChatClient(
        project_endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
        model=os.environ["FOUNDRY_MODEL"],
        credential=AzureCliCredential(),
    )

    researcher = Agent(client=client, name="Researcher", instructions="Gather key facts concisely.")
    writer = Agent(client=client, name="Writer", instructions="Draft a crisp executive brief.")
    reviewer = Agent(client=client, name="Reviewer", instructions="Check accuracy and tone.")

    # 1. Sequential pipeline (or custom WorkflowBuilder().add_edge(writer, reviewer))
    seq_workflow = SequentialBuilder(participants=[researcher, writer, reviewer]).build()

    # 2. Concurrent parallel analysis
    conc_workflow = ConcurrentBuilder(participants=[researcher, writer]).build()

    result = await seq_workflow.run("Summarize Azure AI-103 Foundry Agent capabilities.")
    print(result.text)

asyncio.run(main())
```

---

## 4. Safeguards & Human-in-the-Loop (HITL) Approval Controls

Autonomous agents calling write/delete/payment APIs must enforce deterministic human approval gates:

1. **Agent Framework Tool Approval (`@tool(approval_mode=...)`):**
   - `"never_require"` (default for read-only tools like `get_balance`)
   - `"always_require"` (mandatory for sensitive writes like `transfer_funds`, `execute_db_query`, `delete_database`)
   - `"conditional"` (custom predicate)
   - When invoked, workflow **pauses** and emits a `RequestInfoEvent` (`type == "function_approval_request"`). The client inspects arguments, approves/rejects, and resumes via `send_response`.
2. **Response Review Pause (`.with_request_info()` / `RequestPort`):** Pauses a workflow *after* an agent generates a response so a human reviews/edits before the next agent runs.
3. **Foundry MCP Tool Approval (`MCPTool(require_approval="always")`):**
   - Responses API pauses and emits `item.type == "mcp_approval_request"` (`server_label`, `name`, `arguments`, `id`).
   - Application presents this to a human and resumes by passing `McpApprovalResponse(type="mcp_approval_response", approval_request_id=item.id, approve=True)` with `previous_response_id=response.id` (or same `conversation`).

```python
# Agent Framework HITL tool marker
from typing import Annotated
from pydantic import Field
from agent_framework import tool

@tool(approval_mode="always_require")
def issue_refund(
    order_id: Annotated[str, Field(description="Order ID to refund")],
    amount: Annotated[float, Field(description="Refund amount in USD")],
) -> str:
    """Issue a customer refund. Requires manager approval."""
    return f"Refunded ${amount} for {order_id}"
```

---

## 5. Agent2Agent (A2A) Protocol

**MCP** connects **Agent ↔ Tools/Data**. **A2A** connects **Agent ↔ Remote Agent** across frameworks, teams, or clouds.

```mermaid
sequenceDiagram
    participant ClientAgent as Foundry Primary Agent
    participant Card as Agent Card (/.well-known/agent-card.json)
    participant RemoteAgent as External A2A Agent

    ClientAgent->>Card: Discover capabilities & protocolVersion (v1.0)
    Card-->>ClientAgent: Agent metadata, skills, auth scheme
    ClientAgent->>RemoteAgent: A2ATool task delegation
    RemoteAgent-->>ClientAgent: Structured task result
```

### Key A2A Concepts in Microsoft Foundry
- **Agent Card:** JSON descriptor published at `/.well-known/agent-card.json` (or `agentCard/v1.0` on Foundry endpoints requiring Entra bearer auth) advertising the agent's name, skills, and protocol version.
- **Consuming a Remote A2A Agent:** Use the GA **`A2ATool`** (`a2a`, protocol v1.0) inside `PromptAgentDefinition` (replacing preview `a2a_preview`), or mount via a Foundry **Toolbox**.
- **Exposing a Foundry Agent via A2A:** Call `project.agents.update_details(...)` (Python SDK `>=2.5.0`) or `PATCH` REST API to attach an `agent_card` and enable the `A2A` protocol.
- **Registering External A2A Agents:** Register in **Foundry Control Plane** — Foundry auto-discovers the agent card and issues a governed **AI Gateway proxy URL** with centralized auth and monitoring.

---

## 6. Quick Check Questions
1. **Which multi-agent orchestration pattern keeps a central manager planning subtasks dynamically when the exact workflow steps aren't known upfront?**
   - *Answer:* **Magentic** (`MagenticBuilder`).
2. **How does `Group Chat` synchronize context across participants without sharing a single mutable `AgentSession` object?**
   - *Answer:* After each turn, the central orchestrator broadcasts the message to all other agents so each agent updates its own `AgentSession` history.
3. **What is the difference between MCP and A2A in a Foundry agent architecture?**
   - *Answer:* **MCP** standardizes how an agent accesses external tools, APIs, and knowledge sources (like Foundry IQ or GitHub); **A2A** standardizes discovery (`agent-card.json`) and peer task delegation between autonomous agents.
