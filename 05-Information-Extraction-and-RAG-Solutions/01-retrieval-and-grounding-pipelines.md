# 01. Retrieval & Grounding Pipelines (Azure AI Search / Foundry IQ)

> **Exam Objectives Covered:**
> - Ingest and index multimodal content (documents, images, audio, video).
> - Configure vector search, keyword search, hybrid search (RRF), and semantic ranking.
> - Implement enrichment using built-in and custom skills (text, images, layout, OCR) and RAG chunking flows.
> - Connect retrieval pipelines and Foundry IQ Knowledge Bases directly to workflows and agent tools.

---

## 1. Ingestion & Enrichment Pipeline (`SearchIndexerClient`)

To turn raw Blob/OneLake/SQL/SharePoint files into a searchable RAG index, Azure AI Search runs a pull-based **Indexer + Skillset** pipeline:

```mermaid
flowchart LR
    DS["1. Data Source (Blob / SharePoint / OneLake / SQL)"] --> Idx["2. Indexer (Schedule + Incremental Watermark)"]
    Idx --> Skill["3. Skillset (OCR -> Layout/Split -> Embeddings -> Custom Web API)"]
    Skill --> Proj["4. Index Projections (1 doc -> N chunk rows)"]
    Proj --> Index["5. Search Index (Text + Vector Fields)"]
```

### Key Enrichment Skills & Best Practices
| Skill Type | Purpose in RAG Pipeline |
| :--- | :--- |
| **OCR Skill (`OcrSkill`) / Document Extraction** | Extracts printed/handwritten text from scanned PDFs and embedded images |
| **Split Skill (`SplitSkill`)** | Chunks long text into overlapping windows (e.g., 512–1,000 tokens with 10–20% overlap) preserving sentence/page boundaries |
| **Layout / Document Intelligence / Content Understanding** | Preserves headings, Markdown tables, and logical section hierarchy before chunking |
| **Image Verbalization / Vision Skill** | Generates text descriptions of diagrams/charts in PDFs so they become searchable |
| **Azure OpenAI Embedding Skill** | Calls `text-embedding-3-large` (3072-dim) or `text-embedding-3-small` (1536-dim) during indexing |
| **Custom Web API Skill (`WebApiSkill`)** | Calls an external Azure Function / REST endpoint for domain enrichment (e.g., PII masking, custom lookup) |
| **Index Projections** | Maps parent document + child chunks into an index so each chunk is independently searchable (`one-to-many`) |

---

## 2. Search Modes: Keyword vs. Vector vs. Hybrid vs. Semantic

| Search Mode | Algorithm / Mechanism | Strengths & Weaknesses |
| :--- | :--- | :--- |
| **Full-Text (Keyword)** | Inverted index + **BM25** scoring | Exact matches for **SKU codes, product IDs, error codes (`E404`), names, dates**; misses synonyms |
| **Vector Search** | **HNSW** (fast Approximate Nearest Neighbor) or **eKNN** (exact brute-force) over embeddings | Understands conceptual intent & cross-lingual meaning; weaker on exact alphanumeric IDs |
| **Hybrid Search** | Executes Full-Text + Vector queries **in parallel**, merges via **Reciprocal Rank Fusion (RRF)** | **Production default:** captures both exact IDs and semantic intent |
| **Semantic Ranking (L2 Reranker)** | Cross-encoder transformer re-scores top fused results (`query_type="semantic"`) | Highest RAG accuracy (+~10% relevance); returns **extractive captions & semantic answers** |

> **Critical Exam Rules for Hybrid & Semantic Search:**
> 1. **RRF Score Scale:** RRF combines ranks (1/(60+rank)), not raw cosine scores—RRF scores look tiny (e.g., `0.032`) compared to single vector cosine scores (`0.84`). **Never compare them directly!**
> 2. **The `k=50` Semantic Ranker Rule:** The Semantic Ranker evaluates up to **50** top input candidates. Always set `k_nearest_neighbors=50` (and/or `maxTextRecallSize` summing to >=50) even if `top=5`! Setting `k=5` starves the semantic ranker.
> 3. **Integrated Vectorization (`VectorizableTextQuery`):** Define an `AzureOpenAIVectorizer` inside the index so you pass raw text (`text="..."`) at query time and Search embeds it automatically using the exact same model used during indexing.

### Python: Integrated Hybrid + Semantic Query
```python
import os
from azure.identity import DefaultAzureCredential
from azure.search.documents import SearchClient
from azure.search.documents.models import VectorizableTextQuery

search_client = SearchClient(
    endpoint=os.environ["AZURE_SEARCH_ENDPOINT"],
    index_name="enterprise-docs",
    credential=DefaultAzureCredential(),
)

# Integrated vectorization: Search embeds `text` automatically at query time
vector_query = VectorizableTextQuery(
    text="remote worker PTO carryover policy after 2023",
    k_nearest_neighbors=50,  # Feed >=50 candidates to Semantic Ranker!
    fields="chunk_vector",
)

results = search_client.search(
    search_text="PTO carryover policy",         # Parallel BM25 keyword query
    vector_queries=[vector_query],              # Parallel HNSW vector query -> merged via RRF
    query_type="semantic",                      # Secondary cross-encoder reranking
    semantic_configuration_name="semantic_config",
    query_caption="extractive",
    filter="department eq 'HR'",                # Metadata pre/post filtering
    select=["id", "title", "page_chunk"],
    top=5,
)

for r in results:
    print(r["title"], "| Reranker Score:", r.get("@search.reranker_score"))
```

---

## 3. Agentic Retrieval & Foundry IQ Knowledge Bases

**Foundry IQ** sits on top of Azure AI Search to replace brittle single-index query code with **shared, permission-aware Knowledge Bases** for agents.

```mermaid
flowchart LR
    Agent["Foundry Agent (MCPTool: knowledge_base_retrieve)"] --> KB["Foundry IQ Knowledge Base"]
    KB --> Plan["LLM Query Planner (Decomposes complex/multi-turn prompt)"]
    Plan --> KS1["Indexed KS (Blob / OneLake / SQL / SharePoint)"]
    Plan --> KS2["Remote KS (Remote SharePoint / Web / Fabric)"]
    KS1 --> Synth["L2/L3 Rerank -> Extractive Data or Answer Synthesis"]
    KS2 --> Synth
```

### Indexed vs. Remote Knowledge Sources
- **Indexed Knowledge Sources** (`Blob`, `OneLake`, `Indexed SharePoint`, `Azure SQL`, `File upload`, existing `Search Index`): Auto-generate chunking, vectorization, scheduled refresh, **ACL synchronization**, and **document citation URLs**.
- **Remote Knowledge Sources** (`Remote SharePoint` via Copilot Retrieval API, `Web` via Bing, `Fabric`, `Work IQ`, `MCP`): Query external APIs live at runtime **without copying/indexing data**; no local index or citation URLs.

### Retrieval Reasoning Effort & Output Modes
| Property | Options | Behavior |
| :--- | :--- | :--- |
| **`retrievalReasoningEffort`** | `minimal` / `low` / `medium` / `auto` *(preview)* | `minimal` = no LLM planner; `low` = single-pass parallel subqueries; `medium` = adds **retry pass + L3 rescoring** if initial results are insufficient (higher latency/tokens); `auto` = starts minimal, escalates if needed |
| **`outputMode`** | `extractiveData` / `answerSynthesis` | `extractiveData` returns raw grounded chunks + citations for the calling agent; `answerSynthesis` generates a formatted answer directly using `answer_instructions` |
| **Security & Permissions** | Caller Entra identity + Purview labels | Enforces document-level ACLs **only when explicitly configured/supported** on the knowledge source |

### Connecting a Knowledge Base to a Foundry Agent
- **Recommended:** Attach as an `MCPTool` pointing to `{search_endpoint}/knowledgebases/{kb_name}/mcp?api-version=2025-11-01-preview` with `allowed_tools=["knowledge_base_retrieve"]` and `project_connection_id`.
- **Agent Instructions:** Explicitly instruct the agent to *always use the knowledge base tool, never answer from pretraining memory, render annotations/citations, and say "I don't know" if missing*.

---

## 4. Quick Check Questions
1. **Why should `k_nearest_neighbors` be set to `50` even when `top=5` in a hybrid query with Semantic Ranking?**
   - *Answer:* The Semantic Ranker re-scores up to the top **50** candidates returned from RRF fusion; passing fewer (`k=5`) deprives the cross-encoder of strong semantic candidates.
2. **A user searches for an exact product SKU `"XR-904-BL"`, which pure vector search misses because embeddings blur exact part codes. Which search mode fixes this?**
   - *Answer:* **Hybrid search** (combines BM25 keyword matching for exact SKU tokens with vector similarity via RRF).
3. **What is the key operational difference between an Indexed SharePoint Knowledge Source and a Remote SharePoint Knowledge Source in Foundry IQ?**
   - *Answer:* **Indexed** ingests/chunks/vectors SharePoint files into Azure AI Search with scheduled sync and citation URLs; **Remote** queries SharePoint on-demand at runtime via the Copilot Retrieval API without storing copies locally.
