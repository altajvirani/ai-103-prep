# 02. Document & Multimodal Content Extraction

> **Exam Objectives Covered:**
> - Extract information via multimodal pipelines combining OCR, layout analysis, and field extraction.
> - Produce clean, grounded Markdown/JSON representations for agents and RAG using **Azure Content Understanding**.
> - Implement analyzers (`standard` vs. `pro` mode, prebuilt, custom, and classifier-router analyzers) and know when to use **Azure Document Intelligence**.

---

## 1. Content Understanding vs. Document Intelligence

| Criterion | **Azure Content Understanding** | **Azure AI Document Intelligence** |
| :--- | :--- | :--- |
| **Underlying Tech** | Multimodal generative AI + OCR/Layout | Deterministic pre-trained & custom ML models |
| **Modalities** | **Documents, Images, Audio, Video** | **Documents & Document Images only** |
| **Schema Customization** | Natural-language field descriptions (`EXTRACT`, `GENERATE`, `CLASSIFY`)—no training labels required | Requires labeled training samples (`5+` docs) for Custom Template / Neural models (or `QUERY_FIELDS` add-on) |
| **RAG Output** | Built-in **layout-aware Markdown** (`to_llm_input`, MarkItDown) + contextual summaries | Layout JSON/Markdown (`prebuilt-layout`) |
| **Best Exam Choice For** | Unstructured/complex docs, **custom schemas with summaries/classifications**, **multimodal (audio/video/image)** RAG ingestion | **High-volume standard forms** (invoices, receipts, W-2, IDs) needing lowest cost, speed, and zero LLM variability |

---

## 2. Azure Content Understanding Deep Dive

```mermaid
flowchart LR
    Input["File / URL (Doc, Image, Audio, Video)"] --> Classifier{"Multi-doc file?"}
    Classifier -->|Yes: enable_segment=True| Split["Split & Classify Segments"]
    Split --> Route["Route each segment to target analyzer_id"]
    Classifier -->|No| Analyze["Run Prebuilt or Custom Analyzer"]
    Route --> Output["Outputs: RAG Markdown + JSON Fields + Spans + Confidence (0-1)"]
    Analyze --> Output
```

### A. Prebuilt Analyzers Catalog
| Category | Analyzer IDs | Output & Prerequisites |
| :--- | :--- | :--- |
| **Content Extraction** *(No LLM required)* | `prebuilt-digitalParse` (minimal), `prebuilt-read` (OCR), `prebuilt-layout` (tables, figures, hyperlinks, annotations, signatures) | Text, structural Markdown, layout geometry; billed on document extraction meter only |
| **Base Analyzers** *(Parent for custom)* | `prebuilt-document`, `prebuilt-image`, `prebuilt-audio`, `prebuilt-video` | Foundation modality analyzers used as `base_analyzer_id` |
| **RAG Analyzers** | `prebuilt-documentSearch`, `prebuilt-imageSearch`, `prebuilt-audioSearch`, `prebuilt-videoSearch` | Layout Markdown + 1-paragraph descriptions/segment summaries optimized for RAG |
| **Domain-Specific** | `prebuilt-invoice`, `prebuilt-receipt` (`.generic`, `.hotel`), `prebuilt-idDocument`, `prebuilt-utilityBill`, `prebuilt-purchaseOrder`, `prebuilt-procurement` *(composed)*, `prebuilt-mortgage.us.*`, `prebuilt-tax.us.*`, `prebuilt-callCenter` | Tuned industry schemas (require one-time Foundry resource default model mapping: `gpt-4.1`/`gpt-5.2` + `text-embedding-3-large`) |

### B. Custom Field Extraction Methods (`GenerationMethod`)
1. **`EXTRACT`**: Extracts literal text/numbers directly from the document, with exact **source grounding spans** (page number + bounding box) and **confidence scores (`0.0–1.0`)**.
2. **`GENERATE`**: Synthesizes AI-derived values (e.g., `document_summary`, risk explanation) with confidence score.
3. **`CLASSIFY`**: Categorizes values against a fixed `enum` list (e.g., `["invoice", "contract", "receipt"]`).

> **Human-in-the-Loop (HITL) Routing:** Inspect `field.confidence` (`0.0–1.0`) and `field.source` (page + bounding coordinates) to automatically approve high-confidence records (`>= 0.90`) and highlight exact page coordinates for human review when confidence is low!

### C. Standard Mode (Single-Task) vs. Pro Mode
- **Standard Mode (Default):** Analyzes one file per request across Docs, Images, Audio, or Video.
- **Pro Mode (Preview):** **Documents only** (`.pdf`, `.tiff`, images; <=100 MB / <=150 pages). Adds multi-step reasoning over **multiple input documents simultaneously** and links an **external knowledge base** to cross-validate and enrich fields.

### D. Python: Custom Classifier + Field Extraction + `to_llm_input`
```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.contentunderstanding import ContentUnderstandingClient, to_llm_input
from azure.ai.contentunderstanding.models import (
    AnalysisInput, ContentAnalyzer, ContentAnalyzerConfig,
    ContentCategoryDefinition, ContentFieldSchema, ContentFieldDefinition,
    ContentFieldType, GenerationMethod,
)

client = ContentUnderstandingClient(
    endpoint=os.environ["CONTENTUNDERSTANDING_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

# 1. Create a Classifier that splits a mixed PDF packet and routes Invoices automatically
classifier = ContentAnalyzer(
    base_analyzer_id="prebuilt-document",
    config=ContentAnalyzerConfig(
        enable_segment=True,
        return_details=True,
        content_categories={
            "Invoice": ContentCategoryDefinition(
                description="Vendor billing document with line items and total due.",
                analyzer_id="prebuilt-invoice",  # Auto-route matched segment!
            ),
            "Contract": ContentCategoryDefinition(
                description="Legal agreement with parties, clauses, and obligations.",
            ),
        },
    ),
    models={"completion": "gpt-5.2"},
)
client.begin_create_analyzer(analyzer_id="packet-classifier", resource=classifier).result()

# 2. Analyze binary or URL (async LROPoller)
with open("mixed_packet.pdf", "rb") as f:
    res = client.begin_analyze_binary("packet-classifier", binary_input=f.read()).result()

# 3. Convert structured/classified output directly into clean RAG / LLM Markdown
llm_markdown = to_llm_input(res)
print(llm_markdown)
```

---

## 3. Azure AI Document Intelligence (`azure-ai-documentintelligence`)

Use **Document Intelligence** when processing structured business forms at scale with deterministic accuracy:
- **General Models:** `prebuilt-read` (OCR), `prebuilt-layout` (tables, selection marks, reading order, Markdown output), `prebuilt-document` (general key-value pairs).
- **Prebuilt Domain Models:** Invoices, Receipts, Business Cards, ID Documents, Health Insurance Cards, US Tax (W-2, 1098, 1099), Contracts.
- **Custom Models:**
  - **Custom Template:** Best for fixed visual form layouts (fast, few samples).
  - **Custom Neural:** Deep learning model generalizing across varied layouts of the same document type.
  - **Custom Composed / Classification:** Splits and routes mixed multi-doc PDFs across multiple custom models.
- **Add-on Capabilities:** `DocumentAnalysisFeature.QUERY_FIELDS` (extract extra custom fields on `prebuilt-layout` without training), `BARCODES`, `FORMULAS`, `OCR_HIGH_RESOLUTION`.

```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.documentintelligence import DocumentIntelligenceClient
from azure.ai.documentintelligence.models import AnalyzeDocumentRequest, DocumentAnalysisFeature

di = DocumentIntelligenceClient(
    endpoint=os.environ["DI_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

poller = di.begin_analyze_document(
    model_id="prebuilt-layout",
    body=AnalyzeDocumentRequest(url_source="https://example.com/form.pdf"),
    features=[DocumentAnalysisFeature.QUERY_FIELDS],
    query_fields=["VendorTaxId", "PaymentTerms"],
)
result = poller.result()
for doc in result.documents or []:
    print("VendorTaxId:", doc.fields.get("VendorTaxId"))
```

---

## 4. Quick Check Questions
1. **Before calling `prebuilt-invoice` in Azure Content Understanding for the first time on a new Foundry resource, what mandatory setup step is required?**
   - *Answer:* Configure the resource's **default model deployment mappings** (mapping your deployed GPT completion model like `gpt-4.1`/`gpt-5.2` and `text-embedding-3-large` embedding model). *(Note: `prebuilt-layout`, `prebuilt-read`, and `prebuilt-digitalParse` do NOT require LLM mappings.)*
2. **You receive single 200-page PDF packets containing mixed loan applications, bank statements, and invoices. How can Content Understanding process them in one API call?**
   - *Answer:* Create a **Classifier Analyzer** with `enable_segment=True` and `content_categories`, setting `analyzer_id` on categories to automatically split and route each segment to specialized extractors (like `prebuilt-invoice`).
3. **Why does Content Understanding return both `confidence` and `source` spans for `EXTRACT` fields?**
   - *Answer:* So applications can automatically approve high-confidence fields and route low-confidence values to **human-in-the-loop review** with exact page numbers and bounding boxes highlighted.
