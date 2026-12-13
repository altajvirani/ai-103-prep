# Exam AI-103: Quick-Reference Cheat Sheet (Cram Guide)

Keep this page as your high-yield last-mile review before sitting Exam AI-103.

---

## 1. Python Packages & Endpoints Matrix

| Capability / Service | Python Package (`pip install`) | Primary Client Class | Endpoint Shape |
| :--- | :--- | :--- | :--- |
| **Foundry Unified SDK** | `azure-ai-projects>=2.3.0`, `openai>=3.0.0` | `AIProjectClient` + `.get_openai_client()` | `https://<res>.services.ai.azure.com/api/projects/<proj>` |
| **Agent Framework** | `agent-framework`, `agent-framework-foundry` | `FoundryChatClient`, `Agent`, `*Builder` | Foundry Project Endpoint |
| **OpenAI Direct (Images / Video / Chat)** | `openai>=3.0.0` | `OpenAI(base_url=...)` | `https://<res>.openai.azure.com/openai/v1/` |
| **Azure Content Understanding** | `azure-ai-contentunderstanding` | `ContentUnderstandingClient` | `https://<res>.services.ai.azure.com/` |
| **Azure Document Intelligence** | `azure-ai-documentintelligence` | `DocumentIntelligenceClient` | `https://<res>.cognitiveservices.azure.com/` |
| **Azure AI Search / Foundry IQ** | `azure-search-documents` | `SearchClient`, `SearchIndexClient`, `SearchIndexerClient` | `https://<svc>.search.windows.net` |
| **Azure AI Vision 4.0** | `azure-ai-vision-imageanalysis` | `ImageAnalysisClient` | `https://<res>.cognitiveservices.azure.com/` |
| **Azure AI Content Safety** | `azure-ai-contentsafety` | `ContentSafetyClient` | `https://<res>.cognitiveservices.azure.com/` |
| **Azure Language** | `azure-ai-textanalytics` | `TextAnalyticsClient` | `https://<res>.cognitiveservices.azure.com/` |
| **Azure Translator** | `azure-ai-translation-text` | `TextTranslationClient` | `https://api.cognitive.microsofttranslator.com` (or custom) |
| **Azure Speech** | `azure-cognitiveservices-speech` | `SpeechRecognizer`, `SpeechSynthesizer`, `TranslationRecognizer` | Region / Speech Endpoint |
| **Azure Speech Transcription** | `azure-ai-transcription` | `TranscriptionClient` | Speech Endpoint |
| **Azure Voice Live** | `azure-ai-voicelive[aiohttp]` | `connect(...)` (`azure.ai.voicelive.aio`) | `https://<res>.services.ai.azure.com` / `wss://...` |
| **OpenTelemetry Tracing** | `azure-monitor-opentelemetry` | `configure_azure_monitor(...)` | App Insights Connection String |

---

## 2. Authentication & RBAC Cheat Sheet

### Keyless Entra ID vs. API Key Rules
- **STRICTLY Require Entra ID (`DefaultAzureCredential`):** **Foundry Agent Service**, **Evaluations**, **Toolboxes**. (API keys are rejected!)
- **Admin Role != Data Role:** `Contributor` / `Cognitive Services Contributor` CANNOT call inference APIs—must explicitly assign **`Foundry User`** or **`Cognitive Services User`**.

### Essential RBAC Roles
| Role | Scope | Grants |
| :--- | :--- | :--- |
| **Foundry User** *(prev. Azure AI User)* | Project / Resource | Inference, agents, evaluations, read connections |
| **Foundry Project Manager** *(prev. Azure AI Project Manager)* | Project | Manage project settings & connections |
| **Foundry Owner** / **Foundry Account Owner** | Project / Resource | Create projects, fine-tune models, enable App Insights tracing |
| **Cognitive Services User** | Foundry Resource | Data-plane inference (`accounts/MaaS/*`) |
| **Storage Blob Data Reader** | Storage Account | Search / Foundry IQ managed identity reads source blobs |
| **Key Vault Crypto User** | Key Vault | Foundry managed identity uses **CMK** encryption |
| **Log Analytics Reader** + **Privileged Monitoring Data Reader** | App Insights / Logs | View OpenTelemetry trace tables (second role required if tables are *Protected*) |
| **Private Endpoint Setup (3 roles)** | Foundry + VNet + DNS | `Contributor/Owner` + `Network Contributor` + `Private DNS Zone Contributor` |

---

## 3. Model Deployment SKUs & Routing

| SKU (`sku.name`) | Data Processing Scope | Billing | Use When |
| :--- | :--- | :--- | :--- |
| `GlobalStandard` | Any global Azure region | PAYG tokens | Default: newest models, highest quota, lowest PAYG price |
| `DataZoneStandard` | **US**, **EU Data Boundary**, or **APAC** | PAYG tokens | Regional compliance (e.g., GDPR/EU) + higher quota than Regional |
| `Standard` | Single Azure geography | PAYG tokens | Strict single-country/geography inference residency |
| `*ProvisionedManaged` (PTU) | Global / Data Zone / Regional | Reserved PTUs | High consistent volume + **lowest latency variance** |
| `GlobalBatch` / `DataZoneBatch` | Global / Data Zone | **50% cheaper** | Async bulk jobs (24h turnaround), **separate enqueued token quota** |
| `Developer` | Single region | No SLA | Temporary evaluation of **fine-tuned** models |
| `model-router` / `auto` | Global or Data Zone | Routing fee + usage | Auto-routes prompt complexity (`Balanced` / `Cost` / `Quality`); uses your PTU -> PAYG -> router capacity |

---

## 4. Service Selection Decision Table ("Which Azure Service?")

| Scenario Cue | Choose This | Not This |
| :--- | :--- | :--- |
| Multi-turn stateful app + built-in tools | **Responses API** (`conversations.create()`) | Assistants API *(retires Aug 26, 2026)* |
| Simple single-agent PDF Q&A (no custom Search) | **File Search Tool** (Vector Store) | Full Azure AI Search pipeline |
| Multi-agent enterprise RAG (SharePoint/Blob/OneLake + ACLs) | **Foundry IQ** (Knowledge Base MCP) | File Search Tool |
| M365 emails/chats/meetings context | **Work IQ** (MCP + Entra OBO) | Web IQ |
| Power BI semantic models / OneLake Ontology | **Fabric IQ** (OneLake Catalog MCP) | Azure SQL Knowledge Source |
| Standard receipts, invoices, W-2s at scale | **Azure Document Intelligence** | Content Understanding Pro Mode |
| Mixed/unstructured docs, audio, video, custom schema + RAG MD | **Azure Content Understanding** | Document Intelligence |
| Cross-validate **multiple docs** + external KB | **Content Understanding Pro Mode** | Standard Mode |
| Video scene segmentation + keyframes for RAG | **Content Understanding (`prebuilt-videoSearch`)** | Azure AI Vision 4.0 |
| Fast deterministic object bounding boxes / OCR / crops | **Azure AI Vision 4.0** (`ImageAnalysisClient`) | Multimodal LLM |
| Deterministic PII masking / Health NLP | **Azure Language** (`TextAnalyticsClient`) | Classic Sentiment/CLU *(retiring 2029)* |
| Real-time voice bot with barge-in & echo cancel | **Voice Live / Foundry Voice Agents** | Separate STT -> HTTP -> TTS chain |
| Live speech-to-speech meeting translation | **Speech SDK `TranslationRecognizer` / Live Interpreter** | Speech REST API *(doesn't support translation)* |
| Agents delegating tasks to external agents | **A2A Protocol** (`A2ATool` + `agent-card.json`) | MCP *(which connects Agent <-> Tools)* |

---

## 5. Multi-Agent Orchestration Patterns (Agent Framework)

| Pattern | Topology | Use When |
| :--- | :--- | :--- |
| `SequentialBuilder` | `A -> B -> C` | Fixed ordered pipeline (Draft -> Review -> Translate) |
| `ConcurrentBuilder` | Fan-out -> Aggregate | Independent parallel perspectives (Legal + Finance + Tech) |
| `HandoffBuilder` | Peer transfer | Triage routes conversation & full ownership to specialist |
| `GroupChatBuilder` | Star + speaker selector | Collaborative debate / iterative refinement with shared history |
| `MagenticBuilder` | Dynamic manager planner | Complex open-ended tasks needing adaptive planning |

---

## 6. Key Numbers, Limits & Exam Gotchas

1. **Semantic Ranker (`query_type="semantic"`):** Always set `k_nearest_neighbors >= 50` (and/or `maxTextRecallSize >= 50`) so the cross-encoder gets enough candidates even when `top=5`.
2. **RRF Scores:** Hybrid scores (`~0.01–0.05`) are rank-based, **not** comparable to single-vector cosine similarity (`~0.80`).
3. **Content Safety Severity:** `0` (Safe), `2` (Low), `4` (Medium), `6` (High). Blocking levels: `Off`, `Low` (blocks 6–7), `Medium` (blocks 4–7), `High` (blocks 2–7). Disabling *output* filters requires Limited Access approval.
4. **Sora 2 Limits:** Resolutions `480p`/`720p`/`1080p`, durations `4/8/12s` (1–20s), max **2 concurrent jobs**, **24-hour** job download expiry, blocks IP & photorealistic faces.
5. **Tracing Default:** OpenTelemetry tracing is **OFF by default** until Application Insights is connected.
6. **Passing Score:** `700 / 1000`.
7. **2026–2029 Retirements to Know:**
   - Assistants API -> retires **Aug 26, 2026** (use **Responses API + Agent Service**).
   - Content Safety Groundedness Detection / Analyze Multimodal preview -> retires **Apr 30, 2027** (use **Foundry Evaluations `builtin.groundedness`** & **OCR + Prompt Shields**).
   - Classic Azure Language Sentiment/Key Phrases/Summarization/Entity Linking/CLU/CQA -> retires **Mar 31, 2029** (use **Foundry Models** for new apps; Core Language PII/NER/LangDetect/Health remain active).
