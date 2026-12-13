# Module 04: Implement Text Analysis & Speech Solutions (10–15%)

> **Exam Weight:** 10–15% of Exam AI-103
> **Focus:** Language model text analysis vs. Azure Language in Foundry Tools (NER, PII, Sentiment/Tone, Language MCP), Text Translation (Azure Translator NMT/LLM & LLM flows), Domain customization, Speech-to-Text / Text-to-Speech, Speech MCP Server, Custom Speech/Voice, Voice Live & Foundry Voice Agents, multimodal audio reasoning, and Speech Translation / Live Interpreter.

---

## Text & Speech Service Selection Map

```mermaid
flowchart TD
    T["Text or Audio Workload?"] --> Text["Text Analysis & Translation"]
    T --> Audio["Speech & Real-Time Voice"]

    Text -->|PII Redaction / Custom NER / Health| AzLang["Azure Language (Core) / Language MCP"]
    Text -->|Custom JSON / Domain Summary / Tone| LLMText["Foundry LLM (Structured Outputs)"]
    Text -->|High-volume 100+ lang translation| Trans["Azure Translator (NMT + 2026 LLM mode)"]

    Audio -->|Batch/File Transcription + Diarization| TransClient["Speech TranscriptionClient / SDK"]
    Audio -->|Agent calling STT/TTS tools over Blob| SpMCP["Azure Speech MCP Server"]
    Audio -->|Low-latency conversational voice agent| VoiceLive["Voice Live / Foundry Voice Agents"]
    Audio -->|Real-time spoken translation| LiveInt["Speech Translation / Live Interpreter"]
```

---

## Files in This Module

| File | Topic Coverage | Official Study Guide Mapping |
| :--- | :--- | :--- |
| [01-language-model-text-analysis.md](./01-language-model-text-analysis.md) | Generative JSON extraction vs. Azure Language (`TextAnalyticsClient`), PII redaction, Language MCP, Azure Translator (`2026-06-06` NMT/LLM), domain customization | Apply language model text analysis |
| [02-speech-and-voice-agents.md](./02-speech-and-voice-agents.md) | Speech SDK & `TranscriptionClient`, Custom Speech/Voice, Speech MCP Server, Voice Live & Foundry Voice Agents, audio reasoning, Live Interpreter speech translation | Implement speech solutions |
| [03-practice-questions.md](./03-practice-questions.md) | 10 scenario-based exam questions with explanations | Full Domain 4 knowledge check |
