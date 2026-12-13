# 03. Module 04 Practice Questions (Text Analysis & Speech)

Test your mastery of Domain 4 (10–15% of Exam AI-103).

---

### Question 1
You are designing a customer feedback pipeline that must redact customer phone numbers, emails, and credit card numbers before storing transcripts in a data lake, and also output a strict JSON summary categorizing each complaint into internal department codes. What is the optimal architecture?
- A. Use Azure Language `recognize_pii_entities` first for deterministic PII redaction, then pass `redacted_text` to a Foundry LLM (`responses.create`) with `text={"format": {"type": "json_schema", "strict": True, ...}}` for domain categorization.
- B. Use `TranslationRecognizer` followed by `ImageAnalysisClient`.
- C. Use classic Language Studio Summarization and Sentiment APIs only.
- D. Use `GlobalBatch` with `Sora 2`.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
**Azure Language PII Detection** is a core, deterministic compliance capability for redacting sensitive entities before downstream processing, while **Foundry LLMs with strict JSON Schema** handle custom domain summaries and classification cleanly (and avoid classic summarization APIs retiring in 2029).

</details>

---

### Question 2
A pharmaceutical company needs to extract medication names, dosages, and whether a condition is negated/hypothetical from clinical physician notes, mapping entities to standard medical ontologies (like SNOMED-CT / RxNorm). Which service is purpose-built for this?
- A. Azure Translator
- B. Text Analytics for Health (in Azure Language)
- C. Azure Speech MCP Server
- D. `prebuilt-invoice`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Text Analytics for Health** (a core Azure Language capability) extracts clinical entities, asserts negation/certainty, and links terms to standard ontologies like UMLS, RxNorm, and SNOMED-CT.

</details>

---

### Question 3
A team is building a multilingual customer support workflow that translates English messages into French and Spanish while dynamically adjusting between formal (`vous`) and informal (`tu`) tone and gender-aware phrasing. Which capability should they use?
- A. Azure Translator `2026-06-06` with LLM translation mode (or a Foundry LLM translation flow)
- B. Azure Speech `recognize_once()`
- C. `prebuilt-read`
- D. Content Safety `analyze_text`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
Azure Translator (`2026-06-06`) supports selecting **LLM deployments** alongside standard NMT specifically to produce adaptive **tone-specific** and **gender-aware** translations.

</details>

---

### Question 4
How does the **Azure Speech MCP Server** exchange audio files when invoked by a Microsoft Foundry text agent?
- A. It embeds raw 100 MB WAV binaries inside JSON tool parameters.
- B. It reads input audio and writes synthesized output audio via **Azure Blob Storage** connections/URLs.
- C. It requires `GlobalBatch` SKU.
- D. It uses `ImageData(content=...)`.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
The **Azure Speech MCP server** uses **Azure Blob Storage** for input/output audio files so agents can invoke STT and TTS operations cleanly via URLs/references.

</details>

---

### Question 5
You are developing a real-time spoken returns assistant using the Voice Live SDK (`azure-ai-voicelive`) in a noisy call-center environment where users speak multiple languages and often interrupt the bot mid-sentence. Which settings should you configure in `RequestSession`?
- A. `recognize_once()` and `GlobalBatch`
- B. `AudioEchoCancellation()`, `AudioNoiseReduction(type="azure_deep_noise_suppression")`, `AzureSemanticVadMultilingual()`, and flush playback on `INPUT_AUDIO_BUFFER_SPEECH_STARTED`
- C. `SpeechTranslationConfig` via REST API
- D. `enable_ocr=True` and `Strict=True`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
Voice Live's `RequestSession` provides built-in `AudioEchoCancellation`, `azure_deep_noise_suppression`, `AzureSemanticVadMultilingual` for multilingual turn detection, and `INPUT_AUDIO_BUFFER_SPEECH_STARTED` events for natural barge-in.

</details>

---

### Question 6
You want to transcribe 2-hour conference recordings stored in WAV format, identify who spoke each sentence (`Speaker 1`, `Speaker 2`), and mask profanity. Which Python client and capabilities should you use?
- A. `TextTranslationClient` with `toScript="latn"`
- B. `TranscriptionClient` (`azure-ai-transcription`) with **diarization** and **profanity filtering** enabled
- C. `ContentSafetyClient` with `shieldPrompt`
- D. `ImageAnalysisClient` with `VisualFeatures.READ`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
`TranscriptionClient` (`azure-ai-transcription`) supports fast file/URL transcription with **speaker diarization**, channel separation, custom models, phrase lists, and profanity filtering (`None`, `Removed`, `Tags`, `Masked`).

</details>

---

### Question 7
A developer tries to invoke Azure Speech **speech translation** using the Speech REST API (`curl`) because they want to avoid installing the Speech SDK. Why does this fail?
- A. Speech Translation requires `GlobalProvisionedManaged`.
- B. Speech Translation is streaming/session-based and **not supported on the Speech REST API**—the Speech SDK (`TranslationRecognizer`) is required.
- C. REST API only translates Spanish.
- D. Speech Translation requires `ContentUnderstandingClient`.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
MS Learn explicitly notes that the **Speech REST API does not support speech translation**; use the **Azure Speech SDK** (`SpeechTranslationConfig` / `TranslationRecognizer`) or multimodal audio models.

</details>

---

### Question 8
Which Voice Live feature eliminates the need to manually deploy and manage an audio-capable LLM in your Foundry resource before starting voice sessions?
- A. Voice Live is a fully managed service that automatically provisions/manages supported audio models behind the scenes.
- B. You must always deploy `sora-2` first.
- C. You must deploy `text-embedding-3-large` on `Developer` SKU.
- D. Voice Live runs offline on the client CPU.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
Voice Live is fully managed—you don't need to manually deploy a separate audio model in your Foundry resource to establish Voice Live sessions.

</details>

---

### Question 9
During a global town hall, speakers switch dynamically between English, German, and Mandarin within the same meeting, and attendees need translated audio synthesized in real time preserving speaker voice style. Which Speech SDK configuration supports this?
- A. `SpeechConfig` with `recognize_once()`
- B. `TranslationRecognizer` with **Live Interpreter** (`voice_name="personal-voice"`), `AutoDetectSourceLanguageConfig()`, and `LanguageIdMode="Continuous"`
- C. `TextAnalyticsClient.detect_language()`
- D. `FileSearchTool`

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: B**
**Live Interpreter** in Azure Speech combines `TranslationRecognizer`, `AutoDetectSourceLanguageConfig` (with `Continuous` mode for mid-stream language switches), and `personal-voice` for real-time speech-to-speech translation.

</details>

---

### Question 10
You need to integrate Azure Language NLP capabilities (NER, PII redaction, Language Detection) into a Foundry agent as tools without writing custom Python function wrappers for each endpoint. What is the cleanest approach?
- A. Connect the agent via `MCPTool` to the **Azure Language MCP server** endpoint in Foundry.
- B. Use `CodeInterpreterTool` to run `regex` scripts.
- C. Use `Sora 2` to render text as video frames.
- D. Train a `DPO` fine-tuned model.

<details>
<summary><strong>Show Answer</strong></summary>

**Correct Answer: A**
The **Azure Language MCP server** (remote in Foundry Tool Catalog or self-hosted locally) exposes Azure Language NLP features directly as MCP tools for Foundry agents.

</details>
