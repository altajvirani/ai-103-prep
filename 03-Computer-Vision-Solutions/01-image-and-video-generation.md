# 01. Image & Video Generation Solutions

> **Exam Objectives Covered:**
> - Generate images from text prompts and reference media.
> - Configure image-editing workflows (inpainting, mask-based edits, prompt-driven modifications).
> - Generate and edit videos from text prompts and reference media (`Sora 2` & `remix`).
> - Select and apply appropriate generation/editing controls (`quality`, `size`, `background`, `seconds`, `variants`).

---

## 1. Image Generation Models & Capabilities

Foundry provides the **GPT-Image** family (`gpt-image-1-mini`, `gpt-image-1`, `gpt-image-1.5`, `gpt-image-2`, `gpt-image-2.5-flare/sunburst`) alongside `DALL-E 3` and partner models (like FLUX).

| Model | Quality Options | Inpainting / Mask Edits | Face Preservation | Best Used For |
| :--- | :--- | :---: | :---: | :--- |
| `gpt-image-2.5-sunburst` | `low`, `medium`, `high`, `xhigh`, `max`, `auto` | Yes | Yes | Highest fidelity & maximum editing precision |
| `gpt-image-2.5-flare` | `low`, `medium`, `high`, `xhigh`, `max`, `auto` | Yes | Yes | Fast, cost-effective everyday generation |
| `gpt-image-1.5` / `gpt-image-2` | `low`, `medium`, `high` | Yes | Yes | High realism with better speed/latency than 1.0 |
| `gpt-image-1` | `low`, `medium`, `high` (default `high`) | Yes | Yes | Supports `background="transparent"` (PNG); returns `b64_json` |
| `gpt-image-1-mini` | `low`, `medium`, `high` (default `medium`) | Yes | **No** | High-volume, low-cost non-portrait / creative graphics |

### Key Image Parameters & Controls
- **`n`**: `1–10` images per request.
- **`size`**: e.g., `1024x1024`, `1536x1024`, `1024x1536`.
- **`quality`**: Controls detail vs. latency/cost (`low` -> `high`/`max`).
- **`output_format`**: `png`, `jpeg`, `webp`; **`output_compression`**: `0–100` (JPEG/WebP).
- **`background`**: `"transparent"` or `"auto"` (`gpt-image-1+` with `png`/`webp`).
- **Editing & Inpainting (`images.edit`):** Supply a source `image` + optional transparent PNG **`mask`** (same pixel dimensions; transparent alpha region tells the model *where* to regenerate according to the `prompt`) + reference media for prompt-driven edits or variations.

### Python: Image Generation & Mask-Based Inpainting
```python
import base64, os
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)
client = OpenAI(
    base_url=f"https://{os.environ['FOUNDRY_RESOURCE']}.openai.azure.com/openai/v1/",
    api_key=token_provider,
)

# 1. Text-to-Image generation (transparent PNG supported on gpt-image-1+)
gen = client.images.generate(
    model="gpt-image-1.5",
    prompt="Minimalist flat vector icon of an Azure cloud shield",
    n=1,
    size="1024x1024",
    quality="high",
    output_format="png",
    background="transparent",
)
with open("icon.png", "wb") as f:
    f.write(base64.b64decode(gen.data[0].b64_json))

# 2. Mask-based inpainting edit (transparent regions in mask.png get replaced)
with open("room.png", "rb") as img, open("mask.png", "rb") as msk:
    edited = client.images.edit(
        model="gpt-image-1.5",
        image=img,
        mask=msk,
        prompt="Replace the masked area with a modern oak bookshelf",
        size="1024x1024",
    )
with open("room_edited.png", "wb") as f:
    f.write(base64.b64decode(edited.data[0].b64_json))
```

---

## 2. Video Generation & Editing with Sora 2

**Sora 2** (`sora-2` on Azure OpenAI `/openai/v1`) generates videos (with synchronized **audio**) from text prompts, reference images, or existing generated videos, and supports targeted editing via **Remix**.

```mermaid
flowchart LR
    Req["1. videos.create / remix"] --> Queue["2. Async Job (queued -> in_progress)"]
    Queue --> Poll["3. Poll videos.retrieve(id)"]
    Poll -->|completed| DL["4. videos.download_content(id)"]
```

### Sora 2 Controls, Capabilities & Technical Limits
| Control / Limit | Supported Values & Exam Rules |
| :--- | :--- |
| **Modalities** | Text -> Video, Image -> Video (up to **2 input reference images** matching target size), Video -> Video (1 input video up to 5s) |
| **Resolutions (`size`)** | `480x480`, `480x854`, `854x480`, `720x720`, `720x1280` *(default)*, `1280x720`, `1080x1080`, `1080x1920`, `1920x1080` |
| **Duration (`seconds`)** | `4`, `8`, `12` *(default `4`)*; up to `1–20` seconds total |
| **Variants per Job** | `1080p`: disabled (1 max); `720p`: max 2 variants; lower resolutions: max 4 variants |
| **Concurrency & Retention** | Max **2 concurrent creation jobs**; completed jobs stored for **24 hours** (download promptly!) |
| **Audio** | Native synchronized audio generation supported |
| **Editing (`videos.remix`)** | Pass `video_id` of a completed job + prompt for targeted adjustment (e.g., lighting/color shift). **Best practice:** change **one thing at a time** to prevent artifacts |
| **Safety Guardrails** | Sora 2 automatically **blocks IP-protected content and photorealistic human faces/content** |

### Python: Sora 2 Generate, Poll, Download & Remix
```python
import os, time
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)
client = OpenAI(
    base_url=f"https://{os.environ['FOUNDRY_RESOURCE']}.openai.azure.com/openai/v1/",
    api_key=token_provider,
)

# 1. Generate video anchored to a reference first-frame image
with open("first_frame.png", "rb") as ref:
    job = client.videos.create(
        model="sora-2",
        prompt="Slow dolly zoom into a sunlit minimalist cafe with soft morning breeze.",
        size="1280x720",
        seconds=8,
        input_reference=ref,
    )

# 2. Poll until terminal state (or use create_and_poll async)
while job.status not in ("completed", "failed", "cancelled"):
    time.sleep(15)
    job = client.videos.retrieve(job.id)

# 3. Download MP4 (available for 24 hours)
if job.status == "completed":
    client.videos.download_content(job.id, variant="video").write_to_file("cafe.mp4")

    # 4. Targeted video edit via Remix (preserve layout/motion, change palette)
    remix_job = client.videos.remix(
        video_id=job.id,
        prompt="Shift the lighting to golden sunset with warm amber shadows.",
    )
```

---

## 3. Quick Check Questions
1. **You need to generate 5,000 low-cost, non-portrait product background graphics quickly, and face consistency is irrelevant. Which GPT-Image model is optimal?**
   - *Answer:* **`gpt-image-1-mini`** (lowest cost/latency, optimized for non-portrait graphics without dedicated face preservation).
2. **In image inpainting with `images.edit`, how does the model know which pixels in the original image to preserve vs. regenerate?**
   - *Answer:* Via a **mask image** (PNG with matching dimensions) whose **transparent alpha areas** indicate regions to edit/regenerate according to the prompt.
3. **A Sora 2 video captures the exact motion you need, but the lighting is too cool. How should you modify it without regenerating the entire scene from scratch?**
   - *Answer:* Call **`client.videos.remix(video_id=..., prompt=...)`** specifying a single targeted lighting adjustment.
