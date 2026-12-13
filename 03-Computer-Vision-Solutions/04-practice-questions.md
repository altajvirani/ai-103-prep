# 04. Module 03 Practice Questions (Computer Vision)

Test your mastery of Domain 3 (10–15% of Exam AI-103).

---

### Question 1
You are building a product design tool where users upload a photo of a living room and highlight a sofa to replace it with a leather armchair using `gpt-image-1.5`. What must you pass to `client.images.edit()`?
- A. Two video IDs from `videos.remix`
- B. The original image file and a same-dimension PNG `mask` whose transparent region marks the sofa to replace
- C. Only `background="transparent"`
- D. `VisualFeatures.SMART_CROPS`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Mask-based inpainting via `images.edit` uses the source `image` plus a same-size `mask` PNG where transparent alpha pixels mark the region to modify according to the `prompt`.

</details>

---

### Question 2
A creative agency wants to generate an 8-second `1280x720` video using Sora 2 starting from an existing product hero photo (`hero.png`), and later tweak only the weather to rainy without altering camera movement. Which sequence of API calls should they use?
- A. `images.generate()` followed by `images.edit()`
- B. `videos.create(..., input_reference=open("hero.png", "rb"), size="1280x720", seconds=8)` -> poll & download -> `videos.remix(video_id=..., prompt="Add light rain...")`
- C. `prebuilt-videoSearch` followed by `videos.delete()`
- D. `responses.create()` with `detail="high"`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Sora 2 uses `videos.create()` with `input_reference` (matching size) for image-to-video generation, and `videos.remix()` for targeted single-change edits preserving motion and layout.

</details>

---

### Question 3
Your team generated 10 videos overnight with Sora 2 and scheduled a batch job to download them 36 hours later, which fails with Not Found. Why?
- A. Sora 2 videos require `GlobalBatch` SKU to download.
- B. Generated Sora 2 video jobs expire and are only available for download for 24 hours after creation.
- C. `1280x720` does not support downloading MP4 files.
- D. Only `variant="audio"` can be downloaded after 12 hours.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Sora 2 video jobs remain available for **24 hours** after creation; applications must download the MP4 before expiration.

</details>

---

### Question 4
A publishing platform needs to automatically generate both short WCAG-compliant alt-text (under 125 characters) and rich extended descriptions explaining data trends inside complex financial charts. Which approach fits best?
- A. Azure AI Vision `VisualFeatures.TAGS`
- B. A multimodal LLM via `responses.create()` with `input_image` (`"detail": "high"`) and accessibility formatting instructions
- C. `gpt-image-1-mini`
- D. `prebuilt-receipt`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Multimodal LLMs with `"detail": "high"` can read dense chart text/trends and generate both concise WCAG alt-text and structured extended descriptions grounded in visual evidence.

</details>

---

### Question 5
You need to build a search index over 500 marketing training videos so employees can query specific scenes, spoken quotes, and view corresponding frame thumbnails. Which Azure Content Understanding analyzer is purpose-built for this?
- A. `prebuilt-read`
- B. `prebuilt-videoSearch`
- C. `prebuilt-image`
- D. `prebuilt-invoice`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
`prebuilt-videoSearch` segments videos by scene/topic, transcribes audio, summarizes visual/spoken events per segment, and outputs keyframe URLs optimized for RAG search indexes.

</details>

---

### Question 6
You want to extract custom structured JSON (`defect_found: bool`, `defect_category: enum`) from factory floor inspection photos without training a custom object-detection neural network from scratch. Which service should you use?
- A. Azure Content Understanding custom image analyzer (`base_analyzer_id="prebuilt-image"`)
- B. Azure Translator `2026-06-06`
- C. Sora 2 `videos.remix`
- D. Azure AI Vision `SMART_CROPS`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
Azure Content Understanding lets you define a custom `ContentFieldSchema` on top of `prebuilt-image` to extract or classify custom domain fields like defects into structured JSON.

</details>

---

### Question 7
A customer submits a photograph of a human celebrity and asks Sora 2 to generate a realistic video of them endorsing a product. What happens?
- A. Sora 2 generates it with a warning flag.
- B. Sora 2 blocks the request because built-in Responsible AI safeguards block IP-protected and photorealistic human content.
- C. Sora 2 switches to `gpt-image-1-mini`.
- D. Sora 2 allows it if `quality="low"` is set.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Sora 2 enforces strict built-in Responsible AI protections that **block IP-protected and photorealistic content**.

</details>

---

### Question 8
An insurance claims portal accepts user-uploaded repair photos and passes them to a multimodal agent that has write access to a payout tool. How should you defend against indirect prompt injection (XPIA) hidden as tiny text inside uploaded images?
- A. Set `background="transparent"`
- B. Extract embedded text via OCR and scan it with Prompt Shields (`documents`), isolate image inputs via Spotlighting/prompt boundaries, and require human approval for payout tools
- C. Rely exclusively on C2PA Content Credentials
- D. Resize images to `480x480`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Combining **OCR extraction + Prompt Shields (Indirect Attack)** catches embedded malicious instructions in images before the LLM acts, reinforced by tool approval gates.

</details>

---

### Question 9
What information is stored inside the C2PA Content Credentials manifest automatically attached to `gpt-image-1` outputs?
- A. The user's Azure Subscription ID and secret key
- B. Tamper-evident signed provenance metadata including `"description": "AI Generated Image"`, `"softwareAgent"`, and `"when"` timestamp
- C. Bounding boxes of every object in the image
- D. The full Prompt Shields severity report

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Azure OpenAI image models automatically sign and embed a **C2PA** manifest containing `description`, `softwareAgent`, and `when`, verifiable at `contentcredentials.org/verify` or `ai.azure.com/nextgen/validate`.

</details>

---

### Question 10
A retail app needs fast, deterministic bounding boxes (`x, y, w, h`) for standard objects and people plus automated thumbnail crop coordinates across 10,000 catalog photos per hour at lowest cost. Which service fits best?
- A. Azure AI Vision 4.0 (`ImageAnalysisClient` with `OBJECTS`, `PEOPLE`, `SMART_CROPS`)
- B. Sora 2
- C. Content Understanding Pro Mode
- D. Azure Video Indexer

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
**Azure AI Vision 4.0** (`ImageAnalysisClient`) is purpose-built for fast, deterministic bounding-box detection (`OBJECTS`, `PEOPLE`), `READ` OCR, and `SMART_CROPS` thumbnail coordinates.

</details>
