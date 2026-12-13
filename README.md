# Exam AI-103: Developing AI Apps and Agents on Azure — Complete Study Notes

> **Certification:** *Microsoft Certified: Azure AI Apps and Agents Developer Associate* (Replaces AI-102)
> **Official Course:** *AI-103T00-A: Develop AI apps and agents on Azure*
> **Passing Score:** **700 / 1000** | **Primary Language:** Python + **Microsoft Foundry**

---

## Master Exam Blueprint & Module Directory

```mermaid
flowchart LR
    M1["01 Plan & Manage (25-30%)"] --> M2["02 GenAI & Agents (30-35%)"]
    M2 --> M3["03 Computer Vision (10-15%)"]
    M2 --> M4["04 Text & Speech (10-15%)"]
    M2 --> M5["05 Extraction & RAG (10-15%)"]
    M3 & M4 & M5 --> Cap["99 Capstone Mock Exam"]
```

| Directory / File | Exam Weight | Core Topics Covered | Practice Questions |
| :--- | :---: | :--- | :---: |
| [00-Exam-Quick-Reference-Cheat-Sheet.md](./00-Exam-Quick-Reference-Cheat-Sheet.md) | All | SDKs, endpoints, RBAC matrix, SKUs, evaluators, limits, retirements, exam traps | — |
| [01-Plan-and-Manage-Azure-AI-Solutions](./01-Plan-and-Manage-Azure-AI-Solutions/README.md) | **25–30%** | Foundry Resource/Project, model selection, SKUs, Model Router, quotas, Entra ID/RBAC, Private Link, CMK, CI/CD, Content Safety, Prompt Shields, Responsible AI | [12 Qs](./01-Plan-and-Manage-Azure-AI-Solutions/05-practice-questions.md) |
| [02-Generative-AI-and-Agentic-Solutions](./02-Generative-AI-and-Agentic-Solutions/README.md) | **30–35%** | Foundry SDK (`AIProjectClient`), Responses & Conversations API, structured outputs, reasoning, Prompt/Hosted Agents, Tools (`FunctionTool`, `FileSearch`, `CodeInterpreter`, `MCP`, `Foundry/Web/Work/Fabric IQ`), Agent Framework (`Sequential`, `Concurrent`, `Handoff`, `GroupChat`, `Magentic`), HITL, A2A, Fine-tuning, Evaluators, OpenTelemetry | [14 Qs](./02-Generative-AI-and-Agentic-Solutions/05-practice-questions.md) |
| [03-Computer-Vision-Solutions](./03-Computer-Vision-Solutions/README.md) | **10–15%** | `GPT-Image-*` & `DALL-E 3`, mask inpainting, `Sora 2` video gen & `remix`, multimodal `input_image`, WCAG alt-text, Azure AI Vision 4.0, Content Understanding image/video, visual safety, XPIA in images, C2PA Content Credentials | [10 Qs](./03-Computer-Vision-Solutions/04-practice-questions.md) |
| [04-Text-Analysis-and-Speech-Solutions](./04-Text-Analysis-and-Speech-Solutions/README.md) | **10–15%** | Generative JSON vs. Azure Language (`TextAnalyticsClient`, PII, Custom NER, Health, 2029 retirements), Language MCP, Azure Translator (`2026-06-06` NMT/LLM), Speech SDK (`STT`/`TTS`/SSML), `TranscriptionClient`, Speech MCP, Voice Live & Foundry Voice Agents, Live Interpreter | [10 Qs](./04-Text-Analysis-and-Speech-Solutions/03-practice-questions.md) |
| [05-Information-Extraction-and-RAG-Solutions](./05-Information-Extraction-and-RAG-Solutions/README.md) | **10–15%** | Azure AI Search Indexers & Skillsets, Chunking & Integrated Vectorization, Keyword (BM25) / Vector (HNSW) / Hybrid (RRF) / Semantic (`k=50`) Search, Foundry IQ Knowledge Sources & Agentic Retrieval, Azure Content Understanding (Standard vs. Pro, classifiers, spans/confidence) vs. Document Intelligence | [10 Qs](./05-Information-Extraction-and-RAG-Solutions/03-practice-questions.md) |
| [99-Capstone-Mock-Exam.md](./99-Capstone-Mock-Exam.md) | **100%** | 25 scenario-based & case-study exam questions across all 5 domains | [25 Qs](./99-Capstone-Mock-Exam.md) |

---

## Official Microsoft Learn Path Cross-Reference

If you are following the official **AI-103T00-A** learning paths on Microsoft Learn, every module maps directly into these notes:

| Microsoft Learn Learning Path | Where Covered in These Notes |
| :--- | :--- |
| **Get started with AI applications and agents on Azure** | Overview across Modules [01](./01-Plan-and-Manage-Azure-AI-Solutions/README.md)–[05](./05-Information-Extraction-and-RAG-Solutions/README.md) |
| **Develop generative AI apps in Azure** (6 modules) | [Module 01](./01-Plan-and-Manage-Azure-AI-Solutions/README.md) + [Module 02 (01 & 04)](./02-Generative-AI-and-Agentic-Solutions/01-generative-apps-and-responses-api.md) |
| **Develop AI agents on Azure** (10 modules) | [Module 02 (02 & 03)](./02-Generative-AI-and-Agentic-Solutions/02-foundry-agents-and-tools.md) + [Module 05 (01)](./05-Information-Extraction-and-RAG-Solutions/01-retrieval-and-grounding-pipelines.md) |
| **Operationalize generative AI applications (GenAIOps)** (7 modules) | [Module 01 (03 & 04)](./01-Plan-and-Manage-Azure-AI-Solutions/03-infrastructure-security-and-cicd.md) + [Module 02 (04)](./02-Generative-AI-and-Agentic-Solutions/04-optimization-evaluation-and-tracing.md) |
| **Operationalize AI responsibly with Microsoft Foundry** (3 modules) | [Module 01 (04)](./01-Plan-and-Manage-Azure-AI-Solutions/04-monitoring-and-responsible-ai.md) + [Module 03 (03)](./03-Computer-Vision-Solutions/03-multimodal-responsible-ai.md) |
| **Develop computer vision solutions / Extract insights from visual data** | [Module 03](./03-Computer-Vision-Solutions/README.md) + [Module 05](./05-Information-Extraction-and-RAG-Solutions/README.md) |
| **Develop natural language solutions in Azure** (7 modules) | [Module 04](./04-Text-Analysis-and-Speech-Solutions/README.md) |

---

## Recommended Study Workflow
1. Read **Modules 01 -> 05** in order (Module 01 + Module 02 = **55–65% of your exam score**).
2. Solve the **practice questions** at the end of every topic and each module (`0*-practice-questions.md` — **56 module questions total**).
3. Review [00-Exam-Quick-Reference-Cheat-Sheet.md](./00-Exam-Quick-Reference-Cheat-Sheet.md) the day before your exam.
4. Take [99-Capstone-Mock-Exam.md](./99-Capstone-Mock-Exam.md) (**25 cross-domain scenario questions**) under timed conditions (~45 minutes).
