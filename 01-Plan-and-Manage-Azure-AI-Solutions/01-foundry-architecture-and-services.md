# 01. Microsoft Foundry Architecture & Service Selection

> **Exam Objectives Covered:**
> - Choose an appropriate model category for each task (LLM, SLM, multimodal, Foundry Tools).
> - Choose the right Foundry services for generation, grounding, vector search, agent workflows, and multimodal processing.
> - Choose appropriate retrieval, indexing, memory, tool, and knowledge integration services.

---

## 1. Microsoft Foundry Hierarchy

Microsoft Foundry unifies models, agents, tools, evaluations, and observability under a clean resource hierarchy.

```mermaid
flowchart LR
    Sub["Azure Subscription"] --> RG["Resource Group"]
    RG --> FRes["Microsoft Foundry Resource (Account)"]
    FRes --> P1["Foundry Project A (Dev)"]
    FRes --> P2["Foundry Project B (Prod)"]
    P1 --> Conn["Connections (Search, Storage, Key Vault, MCP)"]
    P1 --> Depl["Model Deployments & Agents"]
    P1 --> Eval["Evaluations & App Insights Traces"]
```

### Foundry Resource vs. Foundry Project vs. Classic Hub
| Concept | Purpose | Endpoint Format | When to Use |
| :--- | :--- | :--- | :--- |
| **Foundry Resource** | Top-level Azure resource (`Microsoft.CognitiveServices/accounts`) hosting models, endpoints, RBAC, and billing | `https://<resource>.services.ai.azure.com` | Standard foundation for all new AI-103 apps and agents |
| **Foundry Project** | Isolated workspace inside a Foundry resource grouping connections, agents, evaluations, datasets, and traces | `https://<resource>.services.ai.azure.com/api/projects/<project>` | Separate dev/test/prod teams or isolated app scopes |
| **Azure OpenAI `/openai/v1` Endpoint** | Direct OpenAI-compatible inference route | `https://<resource>.openai.azure.com/openai/v1` | Embeddings, low-latency Chat Completions, Sora 2 / Image APIs |
| **Hub-based Project (Classic)** | Legacy Azure ML workspace-backed hub (`1.x` SDK) | Hub workspace endpoint | Only for legacy workloads or specific classic preview features (e.g., Content Understanding Pro-mode UI) |

> **Exam Tip:** Prefer **Foundry Resource + Foundry Project** (`azure-ai-projects>=2.3.0`) for all new development. Classic Assistants API and classic hub-based Agent Service patterns are being deprecated in favor of the unified **Foundry Agent Service + Responses API**.

---

## 2. Choosing the Right Azure AI Service

Use this decision flow whenever an exam scenario describes a workload:

```mermaid
flowchart TD
    Q["What is the primary task?"] --> Gen["Open-ended text, code, or reasoning"]
    Q --> Spec["Narrow NLP, Speech, or Vision task"]
    Q --> Doc["Extract structured data from files/media"]
    Q --> Ground["Ground LLM on enterprise or live data"]
    Q --> Auto["Autonomous multi-step tool execution"]

    Gen --> M1["Foundry Models (LLM / SLM / Reasoning)"]
    Spec --> M2["Foundry Tools (Language / Speech / Vision / Translator)"]
    Doc --> M3{"Standard form or unstructured/multimodal?"}
    M3 -->|Standard receipt/invoice/ID| DI["Azure Document Intelligence"]
    M3 -->|Unstructured docs/audio/video/RAG MD| CU["Azure Content Understanding"]
    Ground --> M4["Foundry IQ (Azure AI Search)"]
    Auto --> M5["Foundry Agent Service / Agent Framework"]
```

### Service Capabilities Matrix
| Service | Best Used For | Key Differentiator |
| :--- | :--- | :--- |
| **Foundry Models** | Chat, reasoning, summarization, code generation, image/video generation | Access to Azure OpenAI (GPT-4.1, GPT-5.x, o-series, GPT-Image, Sora 2), Anthropic Claude, Meta Llama, Mistral, Microsoft Phi |
| **Foundry Agent Service** | Stateful agents with built-in tools, memory, tracing, and governance | Managed runtime with Responses API, Conversations API, versioned agents, and hosted containers |
| **Foundry Tools — Language** | PII redaction, Language Detection, Prebuilt/Custom NER, Health text analytics | Deterministic, low-cost, low-latency, compliance-grade PII redaction & health NLP |
| **Foundry Tools — Translator** | High-volume real-time & batch text/document translation (100+ languages) | Supports standard NMT and LLM-powered tone/gender-aware translation (`2026-06-06`) |
| **Foundry Tools — Speech** | STT, TTS, Custom Speech, Custom Neural Voice, real-time Voice Live agents | Diarization, SSML, low-latency WebSocket Voice Live, Speech Translation |
| **Foundry Tools — Content Safety** | Text, image, and multimodal moderation; Prompt Shields; Protected Material | Standalone moderation API and integrated model/agent guardrails |
| **Azure Content Understanding** | Multimodal extraction across documents, images, audio, and video | Outputs clean RAG-ready Markdown + JSON fields with confidence scores & grounding |
| **Azure Document Intelligence** | Deterministic extraction from structured forms (invoices, receipts, W-2, IDs) | Prebuilt/custom ML models; cheaper and faster for high-volume standard forms |
| **Foundry IQ (Azure AI Search)** | Vector, keyword, hybrid, semantic, and agentic retrieval over enterprise data | Shared knowledge bases, query planning, RRF + semantic reranking, multi-source routing |

---

## 3. Retrieval, Indexing, Memory & Knowledge Selection

Agents need three distinct layers: **Retrieval/Knowledge**, **Tools**, and **Memory**.

| Requirement | Service / Feature to Choose | Why |
| :--- | :--- | :--- |
| **Quick single-agent document Q&A (small files)** | **File Search Tool** (Foundry Vector Store) | Built-in upload, chunking, embedding, and vector search with zero Search service setup |
| **Enterprise RAG shared across multiple agents** | **Foundry IQ (Azure AI Search Knowledge Base)** | Agentic retrieval, LLM query decomposition, hybrid+semantic ranking, SharePoint/Blob/OneLake sources |
| **Custom ingestion with OCR, images, chunking** | **Azure AI Search Indexer + Skillsets** | Full control over HNSW vectors, BM25, RRF, semantic ranker, and custom Web API skills |
| **Live public internet facts & citations** | **Web IQ / WebSearchTool** | Real-time web grounding without scraping or maintaining an index |
| **M365 workplace context (emails, chats, docs)** | **Work IQ** (MCP endpoint) | Grounded in Microsoft 365 user-authorized workplace signals via Entra OBO |
| **Analytics, Power BI, OneLake business ontology** | **Fabric IQ** (OneLake Catalog MCP) | Translates natural language to ontology queries (NL2Ontology) & semantic model measures |
| **Multi-turn conversation state** | **Conversations API** / `previous_response_id` | Persists turn history server-side across requests |
| **Cross-session user facts & preferences** | **Memory Search Tool** (Preview) | Extracts and recalls long-term facts/memories across separate sessions |
| **Sandboxed math, charts, CSV/code execution** | **Code Interpreter Tool** | Executes Python in an isolated sandbox container and returns files/charts |
| **External APIs & enterprise microservices** | **MCPTool / OpenAPI Tool / Azure Functions / Toolboxes** | Standardized, reusable tool invocation with optional human approval gates |

---

## 4. Connecting a Python App to a Foundry Project

Install the unified Foundry SDK (`azure-ai-projects>=2.3.0`, `openai>=3.0.0`) and authenticate via `DefaultAzureCredential` through a **single project endpoint**.

```python
import os
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential

# Unified Foundry project endpoint
project_endpoint = os.environ["FOUNDRY_PROJECT_ENDPOINT"]
# Format: https://<resource-name>.services.ai.azure.com/api/projects/<project-name>

project = AIProjectClient(
    endpoint=project_endpoint,
    credential=DefaultAzureCredential(),
)

# 1. Project client: Foundry-native ops (connections, deployments, agents, datasets)
for conn in project.connections.list():
    print(f"Connection: {conn.name} ({conn.type})")

# 2. OpenAI-compatible client: Responses, Conversations, Evaluations, Fine-tuning
openai_client = project.get_openai_client()
response = openai_client.responses.create(
    model="gpt-5-mini",
    input="Summarize the benefits of Foundry IQ in two bullet points.",
)
print(response.output_text)
```

---

## 5. Worked Example: Architecture Decision

**Scenario:** Contoso wants an HR assistant that answers employee questions from PDFs in SharePoint and Blob Storage, queries live labor-law updates on the web, and masks SSNs in user logs.

**Solution Mapping:**
1. **Orchestration:** Foundry Agent Service (`PromptAgentDefinition`) connected via `AIProjectClient`.
2. **Enterprise Policy Grounding:** **Foundry IQ** Knowledge Base linking SharePoint (remote/ingested) and Azure Blob Storage.
3. **Live Regulatory Updates:** **Web IQ** (`WebSearchTool`) for current public web info.
4. **PII Redaction:** **Azure Language** PII detection (`recognize_pii_entities`) before logging telemetry.

---

## 6. Exam Traps & Quick Check

> **Exam Watch-Outs:**
> 1. Never store secrets in code or default to API keys for Agents/Evaluations — **Agents Service, Evaluations, and Toolboxes require Microsoft Entra ID** (API key auth is rejected).
> 2. **File Search** = simple built-in vector store for uploaded files; **Foundry IQ (Azure AI Search)** = enterprise multi-source RAG, hybrid/semantic search, RBAC/ACL filtering, and shared agent knowledge bases.
> 3. **Document Intelligence** = deterministic prebuilt/custom forms (invoices, IDs, tax forms); **Content Understanding** = generative schema-driven extraction across docs, images, audio, and video + RAG Markdown.

### Quick Check Questions
1. **A developer needs a single endpoint in Python to enumerate project connections, deploy a prompt agent, and run evaluations. Which SDK client and endpoint should they configure?**
   - *Answer:* `AIProjectClient` from `azure-ai-projects` targeting the Foundry project endpoint (`https://<resource>.services.ai.azure.com/api/projects/<project>`), using `project.get_openai_client()` for Responses and Evaluations.
2. **Which service should an agent use to query Power BI semantic models and business entities bound to OneLake?**
   - *Answer:* **Fabric IQ** (via its hosted MCP server endpoint in the OneLake Catalog).
3. **When should you pick Azure Document Intelligence over Azure Content Understanding?**
   - *Answer:* When processing high volumes of standard document types (like invoices, receipts, or W-2s) that have existing prebuilt models and require deterministic, cost-effective extraction without generative LLM variability.
