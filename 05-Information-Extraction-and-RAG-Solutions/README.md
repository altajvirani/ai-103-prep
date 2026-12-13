# Module 05: Implement Information Extraction & Grounding Solutions (10–15%)

> **Exam Weight:** 10–15% of Exam AI-103
> **Focus:** Multimodal RAG ingestion & indexing pipelines (Azure AI Search / Foundry IQ), Keyword / Vector / Hybrid (RRF) / Semantic ranking, Built-in & Custom Skillsets, Chunking & Integrated Vectorization, Agentic Retrieval (Knowledge Sources & Knowledge Bases), and Document Extraction via **Azure Content Understanding** vs. **Azure Document Intelligence**.

---

## Information Extraction & Grounding Pipeline

```mermaid
flowchart LR
    Raw["Unstructured Media (PDF / Office / Image / Audio / Video)"] --> Extract{"Extraction Approach?"}
    Extract -->|Forms & Fixed Docs| DI["Azure Document Intelligence"]
    Extract -->|Multimodal Schema / RAG Markdown| CU["Azure Content Understanding"]
    Extract -->|Search Indexer + OCR/Split| AIS["Azure AI Search Indexer & Skillsets"]

    DI --> Index["Azure AI Search / Foundry IQ Index"]
    CU --> Index
    AIS --> Index
    Index --> Retrieval["Hybrid (RRF) + Semantic Ranker / Agentic KB"]
    Retrieval --> Agent["Foundry Agent (Grounded Citations)"]
```

---

## Files in This Module

| File | Topic Coverage | Official Study Guide Mapping |
| :--- | :--- | :--- |
| [01-retrieval-and-grounding-pipelines.md](./01-retrieval-and-grounding-pipelines.md) | Multimodal ingestion, chunking & embeddings, Indexers & Skillsets, Vector/Hybrid(RRF)/Semantic search, Foundry IQ Knowledge Sources & Agentic Retrieval | Build retrieval and grounding pipelines |
| [02-document-and-content-extraction.md](./02-document-and-content-extraction.md) | Multimodal OCR+layout+field pipelines, Content Understanding analyzers (content/base/RAG/domain/custom/classifier, standard vs pro), `to_llm_input`, Document Intelligence vs Content Understanding | Extract content from documents |
| [03-practice-questions.md](./03-practice-questions.md) | 10 scenario-based exam questions with explanations | Full Domain 5 knowledge check |
