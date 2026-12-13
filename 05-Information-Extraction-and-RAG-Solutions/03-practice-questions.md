# 03. Module 05 Practice Questions (Information Extraction & RAG)

Test your mastery of Domain 5 (10–15% of Exam AI-103).

---

### Question 1
Users complain that your pure vector search RAG index misses documents when they search for exact internal policy codes like `POL-2026-88B`, even though semantic synonyms work well. How should you update the query?
- A. Switch from HNSW to `Developer` SKU
- B. Configure **Hybrid Search** combining `search_text` (BM25 keyword) and `vector_queries` (vector search) merged via **Reciprocal Rank Fusion (RRF)**
- C. Remove `SemanticConfiguration`
- D. Set `top=1`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Hybrid search** runs BM25 full-text search (which excels at exact alphanumeric codes like `POL-2026-88B`) and vector similarity concurrently, merging results via **RRF**.

</details>

---

### Question 2
You enable **Semantic Ranking** (`query_type="semantic"`) on a hybrid Azure AI Search query with `top=5`, but notice relevant documents are still missing from the top 5. Checking the code, you find `k_nearest_neighbors=5`. What should you change?
- A. Change `k_nearest_neighbors` to `50` (and ensure `maxTextRecallSize` / candidate pool is at least `50`) while keeping `top=5`.
- B. Change `k_nearest_neighbors` to `1`.
- C. Replace `VectorizableTextQuery` with `TextTranslationClient`.
- D. Disable BM25 `search_text`.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
The Azure AI Search Semantic Ranker takes up to **50** candidates from the RRF step. Setting `k_nearest_neighbors=5` starves the reranker; set `k=50` while returning `top=5`.

</details>

---

### Question 3
A team wants to ingest PDFs containing scanned diagrams, dense multi-page tables, and text into Azure AI Search without writing custom client-side chunking and embedding scripts. Which Azure AI Search components should they configure?
- A. A **Data Source**, a **Skillset** (e.g., `OcrSkill` / layout + `SplitSkill` + `AzureOpenAIEmbeddingSkill` + Index Projections), and a scheduled **Indexer**
- B. `SearchClient.autocomplete()` only
- C. `Sora 2` video remix
- D. `TextAnalyticsClient.detect_language()`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
Azure AI Search pull pipelines use a **Data Source**, **Skillset** (OCR, chunking via `SplitSkill`, `AzureOpenAIEmbeddingSkill`, optional Image Verbalization/Custom Web API skills, and Index Projections), and an **Indexer** to populate the index automatically.

</details>

---

### Question 4
A Foundry IQ Knowledge Base queries both an Azure Blob indexed knowledge source and a Remote SharePoint knowledge source. Users ask complex multi-part questions, and occasionally the first search pass misses subtopics. Which retrieval reasoning effort handles automatic query decomposition with a retry pass and L3 rescoring?
- A. `minimal`
- B. `medium`
- C. `off`
- D. `exhaustive`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**`medium`** retrieval reasoning effort enables LLM query planning plus a **second retry iteration and L3 rescoring** when initial retrieval results are insufficient. (`minimal` skips LLM planning; `low` does a single pass.)

</details>

---

### Question 5
What is a key difference in query results between an **Indexed Knowledge Source** and a **Remote Knowledge Source** in Foundry IQ?
- A. Remote knowledge sources support `GlobalBatch` 50% discount.
- B. Indexed knowledge sources return service-generated **citation URLs** resolving to documents in the backing search index, whereas remote knowledge sources have no backing index and do not return those index citation URLs.
- C. Remote knowledge sources copy all SharePoint files into Azure SQL.
- D. Indexed knowledge sources cannot use vector search.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Indexed knowledge sources maintain a backing search index (supporting citation URLs, scheduled sync, and ACL sync), while remote knowledge sources query external APIs live without ingesting copies.

</details>

---

### Question 6
You are building an accounts-payable automation pipeline processing 500,000 standardized retail receipts and US W-2 tax forms per month. Cost minimization and deterministic accuracy are top priorities, and no generative summaries are needed. Which service should you select?
- A. Azure AI Document Intelligence (prebuilt receipt / W-2 models)
- B. Content Understanding Pro Mode with `gpt-5.2`
- C. Sora 2
- D. Azure Language Custom NER

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
Microsoft guidance recommends **Azure Document Intelligence** for high-volume standard documents that match prebuilt models (invoices, receipts, W-2s, IDs), as it is deterministic and more cost-effective than LLM-powered Content Understanding.

</details>

---

### Question 7
You need to process mixed multi-page PDF packets containing cover letters, utility bills, and custom legal addendums, automatically split them by document type, extract custom compliance clauses with AI summaries, and output clean Markdown for an agent RAG index. Which service fits best?
- A. Azure Content Understanding (`ContentUnderstandingClient`) with a custom Classifier (`enable_segment=True`) and field schema (`EXTRACT` / `GENERATE` / `CLASSIFY`) + `to_llm_input()`
- B. Azure AI Vision `SMART_CROPS`
- C. Azure Speech `TranscriptionClient`
- D. Document Intelligence `prebuilt-businessCard`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
**Azure Content Understanding** supports automated document classification & splitting (`enable_segment=True`), routing to prebuilt/custom analyzers, generative field extraction (`EXTRACT`/`GENERATE`/`CLASSIFY`), and clean Markdown via `to_llm_input()`.

</details>

---

### Question 8
In Azure Content Understanding, a financial workflow needs to cross-validate data across **three separate uploaded PDF documents simultaneously** (application, tax return, and appraisal) while referencing an external knowledge base to compute an approval recommendation. Which mode is designed for this?
- A. Content extraction analyzer `prebuilt-read`
- B. **Pro Mode** (`pro`)
- C. `GlobalBatch` text translation
- D. Standard Mode (`standard`)

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Pro Mode** in Content Understanding (documents only) adds multi-file reasoning across multiple input files simultaneously plus external knowledge base linking for cross-document validation and enrichment.

</details>

---

### Question 9
Your team calls `prebuilt-layout` in Azure Content Understanding and notices it succeeds even though no GPT or embedding models are mapped on the resource, whereas `prebuilt-invoice` fails with a deployment-not-found error. Why?
- A. `prebuilt-layout` is a content-extraction analyzer that does not require LLM or embedding model mappings; domain-specific/RAG analyzers (`prebuilt-invoice`, `prebuilt-documentSearch`) require default model deployment mappings (`gpt-*`, `text-embedding-3-large`) configured on the Foundry resource.
- B. `prebuilt-invoice` requires `Azure Speech SDK`.
- C. `prebuilt-layout` only runs in Pro Mode.
- D. `prebuilt-invoice` only accepts `.mp4` files.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
Pure OCR/layout analyzers (`prebuilt-read`, `prebuilt-layout`, `prebuilt-digitalParse`) don't require LLM mappings; generative/RAG/domain analyzers require configuring the one-time default model deployment mappings on the Foundry resource.

</details>

---

### Question 10
A hybrid search query returns `@search.score: 0.031` for the top document, whereas a pure vector search query returned `@search.score: 0.87`. A junior engineer thinks hybrid search hurt relevance. What is the real explanation?
- A. The index is corrupted and needs re-indexing.
- B. Hybrid search uses **Reciprocal Rank Fusion (RRF)** (`1 / (60 + rank)`), which naturally produces much smaller numeric scores than raw cosine similarity (`0.87`) and shouldn't be compared directly across query modes.
- C. `vector_queries` was ignored.
- D. The semantic ranker downgraded the document.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
RRF computes scores from reciprocal rank positions across lists, producing uniformly smaller magnitudes (around `0.01–0.05`) compared to cosine similarity (`0–1`).

</details>
