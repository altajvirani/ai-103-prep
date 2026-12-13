# 05. Module 02 Practice Questions (Generative AI & Agents)

Test your mastery of Domain 2 (30–35% of Exam AI-103).

---

### Question 1
You are building a new Python application on Microsoft Foundry (`azure-ai-projects>=2.3.0`) that needs server-side multi-turn state, tool calling, and strict JSON schema compliance. Which API and parameter should you use?
- A. Assistants API with `threads.runs.create` and `response_format`
- B. Responses API (`openai.responses.create`) with `conversation=conversation.id` and `text={"format": {"type": "json_schema", "strict": True, ...}}`
- C. Chat Completions API with `previous_response_id`
- D. Embeddings API with `json_schema`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
The Assistants API retires August 26, 2026. The **Responses API** uses `conversation=conversation.id` (or `previous_response_id`) for server-side state and **`text={"format": ...}`** for strict structured outputs.

</details>

---

### Question 2
In Foundry Agent Service (`PromptAgentDefinition`), how do you invoke a specific persisted agent across API calls?
- A. Pass its 36-character GUID `asst_...` in `assistant_id`
- B. Pass `agent_reference` with `agent.name` and `agent.version` (or bind via `project.get_openai_client(agent_name=...)`)
- C. Pass the Foundry Project resource ID as `model`
- D. Pass the `vector_store_id` in headers

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
In Foundry Agent Service (new), agents no longer use GUID `AgentID`s—they are versioned assets identified by **`agent_name` and `agent_version`**.

</details>

---

### Question 3
You want to deploy a single reusable `PromptAgentDefinition` that dynamically connects to a different tenant's MCP server URL and vector store ID at runtime without creating a separate agent version per tenant. What should you configure?
- A. `GlobalBatch` SKU
- B. `StructuredInputDefinition` with Handlebar placeholders (`{{server_url}}`) passed via `extra_body["structured_inputs"]`
- C. A `Developer` deployment
- D. `MagenticBuilder`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Structured inputs** (`StructuredInputDefinition` + `{{placeholder}}` templates in `instructions` or tool definitions) let you supply tenant-specific configuration dynamically at runtime in `extra_body["structured_inputs"]`.

</details>

---

### Question 4
An agent uses `MCPTool` connected to an ERP API that can create and cancel invoices. Compliance requires an engineer or user to confirm every write action before execution. How do you enforce this in Python?
- A. Set `tool_choice="none"`
- B. Set `require_approval="always"` on `MCPTool` and inspect `item.type == "mcp_approval_request"` in `response.output`, returning `McpApprovalResponse`
- C. Set `temperature=0.0`
- D. Wrap the MCP server in `FileSearchTool`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Setting `require_approval="always"` pauses execution and returns an `mcp_approval_request` output item; the application only continues the tool call after returning `mcp_approval_response` (`approve=True`).

</details>

---

### Question 5
What is the key architectural difference between **Handoff** orchestration and **Agent-as-Tools** in Microsoft Agent Framework?
- A. Handoff runs agents in parallel, while Agent-as-Tools runs sequentially.
- B. In Handoff, control and full task ownership pass completely to the receiving agent; in Agent-as-Tools, the primary agent delegates subtasks and retains ownership to synthesize the final answer.
- C. Agent-as-Tools requires A2A protocol, while Handoff only works with Copilot Studio.
- D. Handoff cannot support multi-turn conversations.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
In **Handoff**, the specialist takes full ownership and interacts directly with the user going forward; in **Agent-as-Tools**, the orchestrator delegates narrow subtasks and retains final response control.

</details>

---

### Question 6
You are designing a multi-agent code workflow with three experts—Security, Legal, and Cost—that must analyze the exact same architecture proposal independently in parallel before an aggregator merges their findings. Which Agent Framework builder should you use?
- A. `SequentialBuilder`
- B. `ConcurrentBuilder`
- C. `HandoffBuilder`
- D. `RequestPort`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
`ConcurrentBuilder(participants=[...]).build()` fans out the input to multiple agents in parallel and aggregates their outputs.

</details>

---

### Question 7
Your Foundry agent needs to delegate specialized tax calculations to an external third-party agent hosted outside Azure by another vendor. Both agents follow open multi-agent interoperability standards. Which protocol and Foundry tool should you configure?
- A. MCPTool connecting to `/.well-known/agent-card.json`
- B. `A2ATool` (`a2a`) discovering the remote agent's Agent Card at `/.well-known/agent-card.json`
- C. `FileSearchTool`
- D. `CodeInterpreterTool`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Agent2Agent (A2A)** (`A2ATool` in Foundry Agent Service) enables discovery via `/.well-known/agent-card.json` and standardized agent-to-agent task delegation across platforms.

</details>

---

### Question 8
A financial assistant agent needs to query curated Power BI semantic model measures and OneLake business entities using natural language. Which Microsoft IQ service should you connect as an MCP tool?
- A. Web IQ (`WebSearchTool`)
- B. Work IQ
- C. Fabric IQ
- D. File Search

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: C**
**Fabric IQ** connects agents via OneLake Catalog hosted MCP servers to query **Ontology** (NL2Ontology), **Power BI semantic models**, and **Fabric data agents**.

</details>

---

### Question 9
Your customer support chatbot uses `gpt-5-mini` with RAG over company policies, yet 12% of answers still hallucinate unsupported refund exceptions not present in the retrieved documents. Which built-in evaluator best measures this defect, and what prompt/system change helps prevent it?
- A. `builtin.fluency`; increase `temperature` to `1.2`
- B. `builtin.groundedness`; add explicit instructions to answer solely from retrieved context and say "I don't know" when absent
- C. `builtin.code_vulnerability`; switch to DPO fine-tuning
- D. `builtin.bleu`; disable Prompt Caching

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**`builtin.groundedness`** measures whether model statements are supported by retrieved context (fabrications/hallucinations). Explicit grounding instructions (and reflection/critique loops) mitigate ungrounded claims.

</details>

---

### Question 10
A company wants to train a smaller model (`gpt-4.1-mini`) to strictly mimic their medical coding JSON tone and abbreviated phrasing where prompt examples alone still miss edge cases. Which approach should they use, and what SKU should they deploy the fine-tuned model on first for temporary testing?
- A. Supervised Fine-Tuning (SFT); deploy on `Developer` SKU
- B. Semantic Ranking; deploy on `GlobalBatch`
- C. Prompt Shields; deploy on `GlobalProvisionedManaged`
- D. `ConcurrentBuilder`; deploy on `DataZoneBatch`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
**Supervised Fine-Tuning (SFT)** adapts style, domain phrasing, and strict behavior; test fine-tuned models cheaply on the **`Developer`** SKU (temporary evaluation tier, no SLA) before production rollout.

</details>

---

### Question 11
Your team wants to automatically evaluate production agent interactions every night based on recorded OpenTelemetry conversations without writing a custom cron server. Which Foundry feature enables this?
- A. `CodeInterpreterTool`
- B. Scheduled Trace Evaluations / Continuous Evaluation Rules in Microsoft Foundry (`EvaluationRuleEventType.RESPONSE_COMPLETED` or `Schedule`)
- C. `WebSearchPreviewTool`
- D. `HandoffBuilder`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Foundry supports **Continuous Evaluation Rules** (triggered on `RESPONSE_COMPLETED`) and **Scheduled Trace Evaluations** (`Schedule` with `azure_ai_trace_data_source_preview`) over Application Insights traces.

</details>

---

### Question 12
You inspect an agent built with `agent_framework` and want to pause execution right before a `delete_customer_record` Python tool executes so an admin can review it in the UI. Which decorator configuration enables this?
- A. `@tool(approval_mode="always_require")`
- B. `@tool(strict=False)`
- C. `@tool(cache=True)`
- D. `@tool(reasoning="pro")`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
`@tool(approval_mode="always_require")` pauses the workflow and emits a `RequestInfoEvent` (`function_approval_request`) until human approval is provided.

</details>

---

### Question 13
When using `gpt-5.6` with `reasoning={"mode": "pro", "effort": "high"}`, a developer tries to parse raw internal chain-of-thought reasoning tokens via a prompt hack. Why is this problematic?
- A. It lowers `temperature` to `0.0`.
- B. Attempting to extract raw reasoning outside the official `reasoning.summary` parameter violates the Acceptable Use Policy and can lead to throttling or suspension.
- C. `pro` mode only works in `Standard` SKU.
- D. It disables `Conversations` API state.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Microsoft Learn explicitly warns that attempting to extract raw reasoning outside the supported **`reasoning.summary`** parameter violates the Acceptable Use Policy and risks throttling/suspension.

</details>

---

### Question 14
How do you connect an OpenTelemetry pipeline in Python to export Foundry project traces to Azure Monitor Application Insights?
- A. Hardcode the instrumentation key in `PromptAgentDefinition(instructions=...)`
- B. Call `project_client.telemetry.get_application_insights_connection_string()` and pass it to `configure_azure_monitor(connection_string=...)`
- C. Enable `Spotlighting` on the deployment
- D. Pass `stream=True` to `responses.create`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
`project_client.telemetry.get_application_insights_connection_string()` fetches the connected Application Insights connection string, which `configure_azure_monitor` (from `azure.monitor.opentelemetry`) uses to export OpenTelemetry spans.

</details>
