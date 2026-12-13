# Module 02: Implement Generative AI and Agentic Solutions (30–35%)

> **Exam Weight:** 30–35% of Exam AI-103 (Highest-weighted domain!)
> **Focus:** Foundry SDK & Responses API, Conversations, Prompt & Hosted Agents, Function/MCP/Knowledge tools (Foundry IQ, Web IQ, Work IQ, Fabric IQ), Microsoft Agent Framework multi-agent orchestrations, HITL safeguards, A2A protocol, Fine-tuning, Evaluation, and OpenTelemetry Tracing.

---

## Module Architecture Map

```mermaid
flowchart TB
    App["Python App / Foundry Toolkit (VS Code)"] --> SDK["AIProjectClient (Foundry SDK)"]
    SDK --> Resp["Responses API & Conversations API"]
    SDK --> AgentSvc["Foundry Agent Service (Prompt & Hosted Agents)"]
    AgentSvc --> Builtin["Built-in Tools: File Search, Code Interpreter, Web IQ"]
    AgentSvc --> External["External Tools: FunctionTool, OpenAPI, MCPTool, Toolbox"]
    AgentSvc --> Enterprise["Enterprise Knowledge: Foundry IQ, Work IQ, Fabric IQ"]
    AgentSvc --> Multi["Multi-Agent: Workflows, Agent Framework, A2A"]
    AgentSvc --> Obs["Evaluations & OpenTelemetry Tracing"]
```

---

## Files in This Module

| File | Topic Coverage | Official Study Guide Mapping |
| :--- | :--- | :--- |
| [01-generative-apps-and-responses-api.md](./01-generative-apps-and-responses-api.md) | Foundry SDK, Responses API vs Chat Completions, Conversations, streaming, structured outputs, reasoning, RAG | Build generative applications by using Foundry |
| [02-foundry-agents-and-tools.md](./02-foundry-agents-and-tools.md) | Prompt & hosted agents, roles/memory, structured inputs, FunctionTool, File Search, Code Interpreter, MCP, Foundry/Web/Work/Fabric IQ | Build agents by using Foundry (tools & memory) |
| [03-multi-agent-orchestration-and-a2a.md](./03-multi-agent-orchestration-and-a2a.md) | Agent development path selection, Foundry Workflows, Agent Framework (Sequential, Concurrent, Handoff, Group Chat, Magentic), HITL, A2A | Multi-agent orchestration, safeguards & approval controls |
| [04-optimization-evaluation-and-tracing.md](./04-optimization-evaluation-and-tracing.md) | Prompt & parameter tuning, reflection/self-critique loops, fine-tuning, hybrid LLM+rules, Evaluators, AI Red Teaming, OpenTelemetry tracing | Optimize & operationalize generative AI systems |
| [05-practice-questions.md](./05-practice-questions.md) | 14 scenario-based exam questions with detailed explanations | Full Domain 2 knowledge check |

---

## Official MS Learn Alignment
- *Develop generative AI apps in Azure* (`foundry-sdk`, `use-generative-ai-tools`, `optimize-generative-ai-model-performance`)
- *Develop AI agents on Azure* (All 10 modules: VS Code toolkit, custom tools, MCP, Foundry IQ, Web IQ, M365/Work IQ, Workflows, Agent Framework, Multi-agent, A2A)
- *Operationalize generative AI applications (GenAIOps)* (`evaluate-optimize-agents`, `optimize-finetune-agents`, `automated-evaluation-genaiops`, `monitor-generative-ai-app`, `tracing-generative-ai-app`)
