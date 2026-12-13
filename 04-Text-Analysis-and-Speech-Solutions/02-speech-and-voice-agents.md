# 02. Speech & Real-Time Voice Agent Solutions

> **Exam Objectives Covered:**
> - Convert Speech-to-Text (STT) and Text-to-Speech (TTS) for applications and agent interactions.
> - Integrate speech as an agent modality, including Custom Speech models and Speech MCP Server.
> - Enable multimodal reasoning directly from audio inputs (`gpt-realtime` / audio models).
> - Translate speech into other languages using Speech Translation / Live Interpreter and language models.

---

## 1. Speech & Voice Architecture Choices

| Scenario | Recommended Service / SDK | Key Advantage |
| :--- | :--- | :--- |
| **App STT / TTS, SSML, Custom Speech, Custom Neural Voice** | **Azure Speech SDK** (`azure-cognitiveservices-speech`) | Full control over `SpeechRecognizer`, `SpeechSynthesizer`, SSML prosody, phrase lists, custom acoustic/language models |
| **Batch / File Audio Transcription with Diarization** | **Azure AI Speech Transcription** (`azure-ai-transcription` `TranscriptionClient`) | Fast transcription with speaker **diarization**, multi-channel separation, word timestamps, profanity filtering |
| **Text Agent calling STT/TTS tools on audio files** | **Azure Speech MCP Server** | Connects a Foundry agent via MCP to transcribe or synthesize audio stored in **Azure Blob Storage** |
| **Low-latency conversational voice agent (barge-in, telephony)** | **Voice Live API / Foundry Voice Agents** (`azure-ai-voicelive` or `.voice_agents`) | WebSocket streaming, Server VAD/Semantic VAD, echo cancellation, deep noise suppression, built-in telephony & tracing |
| **Real-time Speech-to-Speech Translation** | **Speech Translation / Live Interpreter** (`TranslationRecognizer`) | Automatic source language detection + simultaneous spoken translation (optional **Personal Voice**) |

---

## 2. Standard STT, TTS & Custom Speech (`azure-cognitiveservices-speech`)

- **Speech-to-Text (STT):** Supports single-shot (`recognize_once()`, max ~15–30s) vs. continuous (`start_continuous_recognition()`), **Phrase Lists** (boost accuracy for product names/jargon), and **Custom Speech** (upload domain text + acoustic audio samples to fix accent/terminology errors).
- **Text-to-Speech (TTS):** Supports **Neural Voices**, **SSML** (Speech Synthesis Markup Language to tune pitch, speaking rate, pauses, pronunciation `<phoneme>`), and **Custom Neural Voice / Personal Voice** (limited access, requires consent).
- **Content Provenance:** Azure Speech TTS/Avatars support invisible audio watermarks and C2PA manifests (with optional perceptible disclosure added via text/SSML).

```python
import os
import azure.cognitiveservices.speech as speechsdk

speech_config = speechsdk.SpeechConfig(
    subscription=os.environ["SPEECH_KEY"],
    endpoint=os.environ["SPEECH_ENDPOINT"],
)
speech_config.speech_recognition_language = "en-US"
speech_config.speech_synthesis_voice_name = "en-US-AvaNeural"

# 1. Speech-to-Text from WAV file
audio_in = speechsdk.audio.AudioConfig(filename="support_call.wav")
recognizer = speechsdk.SpeechRecognizer(speech_config=speech_config, audio_config=audio_in)
stt_result = recognizer.recognize_once()
print("Transcribed:", stt_result.text)

# 2. Text-to-Speech with SSML
synthesizer = speechsdk.SpeechSynthesizer(speech_config=speech_config)
ssml = '<speak version="1.0" xml:lang="en-US"><voice name="en-US-AvaNeural"><prosody rate="-10%">Your order has shipped.</prosody></voice></speak>'
synthesizer.speak_ssml_async(ssml).get()
```

---

## 3. Voice Live & Foundry Voice Agents (Real-Time Audio)

Voice Live enables full-duplex, ultra-low-latency spoken conversations directly with Foundry models (`gpt-realtime`, `gpt-4.1`, `mai-transcribe`) or **Foundry Agents** without chaining separate STT -> LLM -> TTS HTTP calls.

```mermaid
sequenceDiagram
    participant Mic as User Audio (PCM16)
    participant VL as Voice Live / Foundry Voice Agent (WSS)
    participant Agent as LLM / Agent + Tools

    Mic->>VL: Stream PCM16 audio frames
    Note over VL: Deep Noise Suppression + Echo Cancel + Server/Semantic VAD
    VL-->>Mic: INPUT_AUDIO_BUFFER_SPEECH_STARTED (stop playback / barge-in!)
    VL->>Agent: Direct audio / transcribed turn + tool execution
    Agent-->>VL: Streamed text + audio response
    VL-->>Mic: RESPONSE_AUDIO_DELTA (real-time playback)
```

### Key Voice Live Concepts
- **Fully Managed Audio Deployment:** You don't need to separately deploy an audio model for Voice Live—Foundry manages it automatically.
- **Turn Detection (VAD):** `ServerVad(threshold, prefix_padding_ms, silence_duration_ms)` or **`AzureSemanticVadMultilingual`** (detects semantic end-of-turn across languages).
- **Audio Preprocessing:** `AudioEchoCancellation()` + `AudioNoiseReduction(type="azure_deep_noise_suppression")`.
- **Key Streaming Events:**
  - `INPUT_AUDIO_BUFFER_SPEECH_STARTED`: User interrupted (**barge-in**)—immediately stop/flush speaker playback!
  - `CONVERSATION_ITEM_INPUT_AUDIO_TRANSCRIPTION_COMPLETED`: User speech transcript.
  - `RESPONSE_AUDIO_DELTA`: Synthesized audio chunk ready for speaker playback.
- **Foundry Voice Agents (GA in `azure-ai-projects`):** `.voice_agents.realtime` (WebSocket) and `.voice_agents.telephony` provide native voice-pipeline tracing and persisted audio/transcripts via `.voice_agents.conversations`.

```python
import asyncio, os
from azure.identity.aio import DefaultAzureCredential
from azure.ai.voicelive.aio import connect, AgentSessionConfig
from azure.ai.voicelive.models import (
    AudioEchoCancellation, AudioNoiseReduction, AzureStandardVoice,
    InputAudioFormat, OutputAudioFormat, Modality, RequestSession, ServerVad, ServerEventType
)

async def run_voice_agent():
    agent_cfg: AgentSessionConfig = {
        "agent_name": "returns-voice-agent",
        "project_name": os.environ["FOUNDRY_PROJECT_NAME"],
    }
    async with connect(
        endpoint=os.environ["FOUNDRY_ENDPOINT"],
        credential=DefaultAzureCredential(),
        agent_config=agent_cfg,
    ) as conn:
        await conn.session.update(session=RequestSession(
            modalities=[Modality.TEXT, Modality.AUDIO],
            voice=AzureStandardVoice(name="en-US-Ava:DragonHDLatestNeural"),
            input_audio_format=InputAudioFormat.PCM16,
            output_audio_format=OutputAudioFormat.PCM16,
            turn_detection=ServerVad(),
            input_audio_echo_cancellation=AudioEchoCancellation(),
            input_audio_noise_reduction=AudioNoiseReduction(type="azure_deep_noise_suppression"),
        ))
        async for evt in conn:
            if evt.type == ServerEventType.RESPONSE_AUDIO_DELTA:
                pass  # Play audio delta bytes
            elif evt.type == ServerEventType.RESPONSE_DONE:
                break
```

---

## 4. Multimodal Audio Reasoning & Speech Translation

### A. Multimodal Reasoning from Audio Inputs
- Native audio-capable LLMs (`gpt-4o-audio-preview`, `gpt-realtime`) reason directly over raw audio (not just transcripts)—capturing **vocal tone, emotion, sarcasm, pauses, and background cues** in addition to spoken words.
- For file-based workflows, **Azure Content Understanding** (`prebuilt-audioSearch` or custom `prebuilt-audio` analyzers) combines speaker diarization with LLM field extraction (e.g., extracting sentiment, summary, and action items from call center recordings).

### B. Speech Translation & Live Interpreter
- **Azure Speech `TranslationRecognizer`** (`SpeechTranslationConfig`):
  - Recognizes spoken audio (`en-US`), translates to one or multiple target text languages (`de`, `fr`, `zh-Hans`), and optionally synthesizes translated speech!
  - **Auto Language ID (`AutoDetectSourceLanguageConfig`):** Detects the spoken source language (`AtStart` or `Continuous` mode across conversations).
  - **Live Interpreter:** Real-time speech-to-speech translation with open-range language detection and optional `voice_name="personal-voice"` (preserves speaker voice characteristics across languages!).
- *Note:* Speech Translation is **not** supported via the standard Speech REST API—use the **Speech SDK** (or multimodal LLM speech translation).

```python
import os, azure.cognitiveservices.speech as speechsdk

trans_cfg = speechsdk.translation.SpeechTranslationConfig(
    subscription=os.environ["SPEECH_KEY"],
    endpoint=os.environ["SPEECH_ENDPOINT"],
)
trans_cfg.add_target_language("fr")
trans_cfg.voice_name = "personal-voice"  # Live Interpreter voice preservation

auto_detect = speechsdk.languageconfig.AutoDetectSourceLanguageConfig()
audio_cfg = speechsdk.audio.AudioConfig(filename="meeting.wav")

recognizer = speechsdk.translation.TranslationRecognizer(
    translation_config=trans_cfg,
    auto_detect_source_language_config=auto_detect,
    audio_config=audio_cfg,
)
result = recognizer.recognize_once()
print("Source text:", result.text, "-> FR:", result.translations.get("fr"))
```

---

## 5. Quick Check Questions
1. **A voice agent using Voice Live receives `INPUT_AUDIO_BUFFER_SPEECH_STARTED` while the agent is mid-sentence playing audio. What should the client application immediately do?**
   - *Answer:* Stop and clear any queued playback audio to support natural human **barge-in / interruption**.
2. **A hospital app transcribes doctor dictation containing rare drug names that standard STT frequently misspells. What two Azure Speech features improve recognition accuracy?**
   - *Answer:* **Phrase Lists** (runtime vocabulary boost) and **Custom Speech** models (trained on domain text transcripts and audio).
3. **Why would you choose a multimodal audio model (`gpt-realtime` / `gpt-4o-audio`) over a plain STT + text-LLM pipeline when evaluating call-center escalation?**
   - *Answer:* Direct audio reasoning captures acoustic cues like **frustrated tone, hesitation, and vocal urgency** that are lost when converting speech to plain text first.
