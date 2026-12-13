# Module 03: Implement Computer Vision Solutions (10–15%)

> **Exam Weight:** 10–15% of Exam AI-103
> **Focus:** Image generation & editing (`gpt-image-*`, `DALL-E 3`), Video generation & remixing (`Sora 2`), Multimodal visual understanding (Responses API `input_image`, `Azure Vision`, `Content Understanding`, `Video Indexer`), accessibility alt-text, and Multimodal Responsible AI (visual content safety, indirect prompt injection via embedded text in images, C2PA Content Credentials & watermarks).

---

## Vision Service Selection Map

```mermaid
flowchart TD
    V["What is your visual task?"] --> Gen{"Generate / edit media?"}
    V --> Anal{"Analyze / understand media?"}
    V --> Safe{"Enforce safety / provenance?"}

    Gen -->|Images| ImgGen["GPT-Image-1 / 1.5 / 2 / 2.5 or DALL-E 3"]
    Gen -->|Videos| VidGen["Sora 2 (text/image/video -> video + remix)"]

    Anal -->|Visual Q&A / complex reasoning| MM["Multimodal LLM (Responses API input_image)"]
    Anal -->|Standard OCR / tags / objects / crops| AzVis["Azure AI Vision 4.0 (ImageAnalysisClient)"]
    Anal -->|Custom JSON schema from image/video| CU["Azure Content Understanding (prebuilt / custom)"]
    Anal -->|Long-form video speakers/celebs| VI["Azure AI Video Indexer"]

    Safe -->|Harmful visual / embedded XPIA| CS["Content Safety + OCR + Prompt Shields"]
    Safe -->|Provenance / AI disclosure| C2PA["C2PA Content Credentials & Watermarks"]
```

---

## Files in This Module

| File | Topic Coverage | Official Study Guide Mapping |
| :--- | :--- | :--- |
| [01-image-and-video-generation.md](./01-image-and-video-generation.md) | `GPT-Image-*` & `DALL-E 3` generation, inpainting/mask edits, `Sora 2` video generation & `remix` controls | Design and implement image- and video-generation solutions |
| [02-multimodal-understanding-and-video-analysis.md](./02-multimodal-understanding-and-video-analysis.md) | Multimodal `input_image` chat, captions, visual Q&A, WCAG alt-text, Content Understanding (image/video, single-task vs pro-mode), Azure AI Vision & Video Indexer | Design and implement multimodal understanding workflows |
| [03-multimodal-responsible-ai.md](./03-multimodal-responsible-ai.md) | Unsafe image filtering, indirect prompt injection via embedded text in images, visual policy rules, C2PA Content Credentials, watermarks | Implement responsible AI for multimodal content |
| [04-practice-questions.md](./04-practice-questions.md) | 10 scenario-based exam questions with explanations | Full Domain 3 knowledge check |
