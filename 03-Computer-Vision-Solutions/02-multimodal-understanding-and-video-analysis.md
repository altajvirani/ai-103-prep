# 02. Multimodal Understanding & Video Analysis Workflows

> **Exam Objectives Covered:**
> - Analyze visual context, produce concise/detailed captions, and answer questions grounded in visual evidence using multimodal models.
> - Generate alt-text and extended image descriptions aligned to accessibility guidelines (WCAG).
> - Extract visual characteristics, detect objects/regions, and process video segments with **Azure Content Understanding** (single-task vs pro-mode), **Azure AI Vision**, and **Azure Video Indexer**.

---

## 1. Multimodal Vision with Foundry Models (Responses API)

Multimodal models (`gpt-4.1`, `gpt-5.x`, `gpt-4o`) accept **one or multiple images** alongside text prompts in a single `responses.create()` call via:
1. Public/SAS HTTPS URL (`"image_url": "https://..."`)
2. Inline Base64 (`"image_url": "data:image/jpeg;base64,..."`)
3. Uploaded File ID (`"file_id": file_id`)

### Visual Use Cases & Prompt Controls
- **Concise vs. Detailed Captions (Single or Multi-Image):** Instruct the model clearly (e.g., *"Provide a 1-sentence concise caption"* vs. *"Compare defects across all 3 attached product photos"*).
- **Grounded Visual Q&A:** Pair system prompt constraints (*"Answer ONLY from visual evidence in the image; if illegible or absent, state 'Not visible'"*) with low `temperature` (`0.0–0.2`).
- **Accessibility Alt-Text & Extended Descriptions (WCAG):**
  - **Alt-text:** Short (`<=125 characters`), conveys purpose/context without `"image of..."` redundancy.
  - **Extended description:** Detailed structural breakdown for complex charts, infographics, or UI screenshots (axes, trends, data labels, spatial layout).

```python
import base64, os
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

project = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)
openai = project.get_openai_client()

with open("dashboard_chart.png", "rb") as f:
    b64 = base64.b64encode(f.read()).decode("utf-8")

response = openai.responses.create(
    model="gpt-5-mini",
    temperature=0.1,
    input=[{
        "role": "user",
        "content": [
            {
                "type": "input_text",
                "text": (
                    "Generate (1) WCAG alt-text under 125 chars and "
                    "(2) an extended accessible description summarizing trends "
                    "grounded strictly in the visible numbers."
                ),
            },
            {
                "type": "input_image",
                "image_url": f"data:image/png;base64,{b64}",
                "detail": "high",  # Use 'high' for dense text/charts; 'low' for fast/cheap thumbnails
            },
        ],
    }],
)
print(response.output_text)
```

---

## 2. Azure AI Vision 4.0 vs. Content Understanding vs. Video Indexer

| Requirement | Recommended Service | Why |
| :--- | :--- | :--- |
| **Fast standard tags, bounding boxes, object detection, smart crops, OCR (`READ`)** | **Azure AI Vision 4.0** (`ImageAnalysisClient`) | Deterministic, low latency, returns pixel `bounding_polygon` coordinates for objects/people/text |
| **Custom schema extraction from images or video (e.g., defect type, shelf count, chart JSON)** | **Azure Content Understanding** (`prebuilt-image`, `prebuilt-video`, custom analyzers) | Extracts user-defined fields (`EXTRACT`/`GENERATE`/`CLASSIFY`) + RAG-ready Markdown & segment summaries |
| **Long-form video analytics (celebrity ID, speaker enumeration, shot detection, audio transcription)** | **Azure AI Video Indexer** | Specialized deep video indexing timelines across long broadcasts/meetings |
| **Open-ended visual reasoning & multi-image comparison** | **Multimodal LLM** (Responses API) | Flexible reasoning over visual evidence without creating an analyzer schema |

### Python: Azure AI Vision 4.0 (Object Detection, Captions, OCR)
```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.vision.imageanalysis import ImageAnalysisClient
from azure.ai.vision.imageanalysis.models import VisualFeatures

client = ImageAnalysisClient(
    endpoint=os.environ["VISION_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

result = client.analyze_from_url(
    image_url="https://example.com/warehouse_shelf.jpg",
    visual_features=[
        VisualFeatures.CAPTION,
        VisualFeatures.DENSE_CAPTIONS,
        VisualFeatures.OBJECTS,
        VisualFeatures.TAGS,
        VisualFeatures.READ,
    ],
    gender_neutral_caption=True,
)

print("Caption:", result.caption.text)
for obj in result.objects.list:
    print(f"Object: {obj.tags[0].name} -> Box: {obj.bounding_box}")
```

---

## 3. Content Understanding: Image & Video Pipelines (Standard vs. Pro Mode)

```mermaid
flowchart LR
    Media["Image or Video Input"] --> CU["Content Understanding Analyzer"]
    CU --> ImgOut["Image: Description, Chart Fields, Defects"]
    CU --> VidOut["Video: Scene Segments + Transcripts + Keyframe URLs"]
```

### Prebuilt & Custom Visual Analyzers (`azure-ai-contentunderstanding`)
- **`prebuilt-imageSearch`**: Outputs a 1-paragraph visual description optimized for search/RAG.
- **`prebuilt-videoSearch`**: Automatically splits video into **meaningful scene segments**, extracts **speaker-aware transcripts**, downloads **keyframe URLs** (`result.contents[].frames[]`), and generates per-segment descriptions.
- **Custom Image / Video Analyzers:** Inherit from `prebuilt-image` or `prebuilt-video`, define typed `ContentFieldSchema` fields (`EXTRACT`, `GENERATE`, `CLASSIFY`)—for example, classifying `ChartType` (`bar`/`line`/`pie`) or extracting an array of video `Segments` with `Sentiment`.

### Single-Task (`standard`) vs. Pro Mode (`pro`)
| Feature | **Standard Mode (Single-Task)** *(Default)* | **Pro Mode** *(Preview)* |
| :--- | :--- | :--- |
| **Supported Modalities** | Documents, **Images, Audio, Video** | **Documents only** (`.pdf`, `.tiff`, images; max 100 MB / 150 pages) |
| **Input Scope** | Single file per task | **Multiple input files** simultaneously with cross-file reasoning |
| **External Knowledge** | Not supported | Connects an **external knowledge base** for linking, enrichment, and cross-document validation |
| **Project Requirement** | Foundry resource | Requires Hub-based project in supported Global/Data Zone regions (UI) |

```python
# Content Understanding: Video analysis extracting segments & keyframes
from azure.ai.contentunderstanding import ContentUnderstandingClient
from azure.ai.contentunderstanding.models import AnalysisInput
from azure.identity import DefaultAzureCredential

cu = ContentUnderstandingClient(
    endpoint=os.environ["CONTENTUNDERSTANDING_ENDPOINT"],
    credential=DefaultAzureCredential(),
)
poller = cu.begin_analyze(
    analyzer_id="prebuilt-videoSearch",
    inputs=[AnalysisInput(url="https://example.com/product_demo.mp4")],
)
result = poller.result()
print(result.contents[0].markdown)  # Segment summaries, timestamps & transcripts
```

---

## 4. Quick Check Questions
1. **When analyzing a complex financial bar chart with a multimodal model, which `input_image` setting ensures small axis labels aren't blurred or missed?**
   - *Answer:* Set `"detail": "high"` (use `"low"` only for coarse classification/thumbnails to save tokens).
2. **You need to automatically segment a 10-minute product training video into scenes, extract transcripts with timestamps, and retrieve keyframes for a RAG index. Which prebuilt analyzer should you use?**
   - *Answer:* **`prebuilt-videoSearch`** in **Azure Content Understanding**.
3. **Why would you choose Azure AI Vision 4.0 (`ImageAnalysisClient`) over Content Understanding for simple warehouse pallet counting?**
   - *Answer:* Azure AI Vision 4.0 provides fast, deterministic object detection with exact pixel `bounding_box` coordinates without needing generative LLM calls or custom analyzer schemas.
