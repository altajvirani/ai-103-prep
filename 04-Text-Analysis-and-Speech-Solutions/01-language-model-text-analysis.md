# 01. Language Model Text Analysis & Translation

> **Exam Objectives Covered:**
> - Extract entities, topics, summaries, and structured JSON outputs via generative prompting and Foundry Tools.
> - Detect sentiment, tone, safety issues, and sensitive content (PII).
> - Translate text using Azure Translator in Foundry Tools or LLM-powered translation flows.
> - Customize language model outputs for domain tasks (compliance summarization, domain extraction).

---

## 1. Generative LLMs vs. Azure Language in Foundry Tools

> **Important Platform Transition (MS Learn 2026 Guidance):**
> - **Azure Language Core Capabilities (Actively Invested):** **PII Detection** (text, conversation, document, synthetic replacement), **Language Detection**, **Prebuilt & Custom NER**, and **Text Analytics for Health**.
> - **Retiring March 31, 2029 (Migrate New Projects to Foundry Models):** Sentiment Analysis & Opinion Mining, Key Phrase Extraction, Summarization, Entity Linking, Conversational Language Understanding (CLU), and Custom Question Answering (CQA).

| Need | Use **Azure Language (`TextAnalyticsClient`)** | Use **Foundry LLM (`responses.create`)** |
| :--- | :--- | :--- |
| **Compliance PII detection & masking** | **Yes** — deterministic offsets, redaction, entity categories, conversation PII | Only as supplemental validation |
| **Domain-specific NER with fixed taxonomy** | **Custom NER** (tagged training set, fast deterministic spans) | Few-shot / SFT fine-tuning if complex reasoning is required |
| **Medical / Clinical terminology** | **Text Analytics for Health** (RxNorm/UMLS/SNOMED-CT linking, assertion/negation) | General reasoning over medical notes |
| **Topics, abstraction, compliance summaries, tone & JSON schemas** | Legacy summarization/sentiment (retiring 2029) | **Yes** — `text={"format": {"type": "json_schema", "strict": True}}` |
| **Safety & harm detection** | Use **Azure AI Content Safety** (`analyze_text` + Prompt Shields) | Built-in model guardrails |

---

## 2. Python: Azure Language (`TextAnalyticsClient`) & Generative JSON Extraction

### A. Azure Language: PII Redaction & Multi-Action Analysis
```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.textanalytics import (
    TextAnalyticsClient,
    RecognizeEntitiesAction,
    RecognizePiiEntitiesAction,
    AnalyzeSentimentAction,
)

client = TextAnalyticsClient(
    endpoint=os.environ["LANGUAGE_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

docs = ["Patient Alice called from 555-0199; the billing process was frustrating."]

# 1. Fast PII Detection & Redaction (Core capability)
pii_resp = client.recognize_pii_entities(docs, language="en")
for doc in pii_resp:
    print("Redacted:", doc.redacted_text)
    for ent in doc.entities:
        print(f"  {ent.text} -> {ent.category} (conf={ent.confidence_score:.2f})")

# 2. Combined NER + PII + Sentiment (with Opinion Mining)
poller = client.begin_analyze_actions(
    docs,
    actions=[
        RecognizeEntitiesAction(),
        RecognizePiiEntitiesAction(),
        AnalyzeSentimentAction(show_opinion_mining=True),
    ],
)
for doc_results in poller.result():
    for res in doc_results:
        if res.kind == "SentimentAnalysis":
            print("Sentiment:", res.sentiment)
```

### B. Generative Prompting for Domain Extraction & Compliance Summary
For domain-specific topics, compliance checks, and typed JSON output, pair a **Foundry LLM** with strict JSON Schema (`responses.create()`):
- **Customize domain behavior** via: (1) Domain system prompt + glossary/rules, (2) Few-shot examples, (3) Strict `json_schema`, or (4) **Supervised Fine-Tuning (SFT)** when consistent proprietary terminology/format is needed at scale.

### C. Azure Language MCP Server (Agent Integration)
Instead of writing custom wrappers for every NLP function, connect a Foundry agent to the **Azure Language MCP Server** (`https://{foundry-resource}.cognitiveservices.azure.com/language/mcp?api-version=2025-11-15-preview`, or self-hosted locally) via `MCPTool`. The agent dynamically calls NER, PII redaction, Language Detection, and Health analytics as native tools!

---

## 3. Text Translation: Azure Translator vs. LLM Flows

```mermaid
flowchart LR
    Src["Source Text"] --> Choice{"Translation Need?"}
    Choice -->|Deterministic, 100+ langs, glossaries/Custom Translator| NMT["Azure Translator (NMT)"]
    Choice -->|Adaptive tone, gender-aware, cultural nuance| LLMTrans["Translator 2026-06-06 LLM Mode / Foundry LLM"]
```

### Azure Translator in Foundry Tools (`2026-06-06` & SDK)
- **Neural Machine Translation (NMT):** Ultra-fast, low-cost, deterministic translation across **100+ languages & dialects**, supports **Transliteration** (converting script, e.g., Thai -> Latin) and **Custom Translator** (custom industry glossaries/style models).
- **LLM-Powered Translation (`2026-06-06` API / Foundry resource):** Lets you choose between standard NMT and supported Generative AI LLMs within Translator to produce **tone-specific** (formal/informal) and **gender-aware** adaptive translations.
- **LLM-Only Translation Flows:** Best when translation must happen *alongside* complex formatting preservation, compliance rewriting, or domain glossary reasoning inside a Foundry prompt/workflow.

```python
import os
from azure.ai.translation.text import TextTranslationClient, TranslatorCredential
from azure.ai.translation.text.models import InputTextItem

translator = TextTranslationClient(
    endpoint=os.environ["TRANSLATOR_ENDPOINT"],
    credential=TranslatorCredential(os.environ["TRANSLATOR_KEY"], os.environ["TRANSLATOR_REGION"]),
)

resp = translator.translate(
    content=[InputTextItem(text="Your policy renewal is ready.")],
    from_parameter="en",
    to=["es", "fr"],
)
for item in resp[0].translations:
    print(f"[{item.to}] {item.text}")
```

---

## 4. Quick Check Questions
1. **A medical support pipeline needs to redact patient SSNs and phone numbers with exact character offsets before sending tickets to an LLM. Which service should run first?**
   - *Answer:* **Azure Language PII Detection** (`recognize_pii_entities`), which deterministically identifies PII spans and outputs `redacted_text` before LLM processing.
2. **Which Azure Language capabilities are retiring on March 31, 2029, and what should new projects use instead?**
   - *Answer:* Sentiment/Opinion Mining, Key Phrase Extraction, Summarization, Entity Linking, CLU, and CQA are retiring in 2029; use **Microsoft Foundry Models** (LLMs/SLMs with generative prompting & structured outputs) for new workloads. *(Core capabilities—PII, Language Detection, Prebuilt/Custom NER, Health—remain actively supported.)*
3. **When should you select Translator's LLM mode (or an LLM translation flow) over standard NMT?**
   - *Answer:* When translations require **adaptive tone (formal/casual), gender-aware variations**, or domain-specific contextual rewriting rather than literal high-speed NMT.
