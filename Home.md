# Overview: EMP (Enterprise Management Portal)

EMP hocche ekta modern management platform jeta organization-er operational efficiency baranor jonno design kora hoyeche. Eta bibhinno workflow automate kore ebong real-time data analytics-er maddhome decision making-ke shohoj kore.

## Agent Voice Response (AVR) Integration
Agent Voice Response (AVR) hocche EMP-r ekta key feature jeta AI-driven voice interaction-er maddhome traditional IVR system-ke replace kore. Eta caller-der kotha transcribe kore, LLM use kore response generate kore, ebong sheta punoray voice-e convert kore shonay.

### Key Capabilities
EMP-r moddhe AVR Docker-based deployment support kore, ja niche dewa technology-gulo integrate korte pare:
* **ASR (Automatic Speech Recognition):** Google, Deepgram, Vosk.
* **LLM (Large Language Model):** OpenAI, Anthropic, Ollama (Local).
* **TTS (Text-to-Speech):** Kokoro TTS, CoquiTTS.

---

## Architecture Overview
EMP-r architecture emon bhabe toiri kora hoyeche jeta cloud ebong local/open-source provider-er shathe flexible bhabe kaj korte pare.

### Intelligent Audio Handling
1.  **Voice Activity Detection (VAD):** User jokhon kotha bole, agent sheta bujhte pare ebong smoothly interrupt kora jay.
2.  **Noise Handling:** Background noise manage kore natural conversation environment toiri kore.
3.  **STS (Speech-to-Speech):** Khub kom somoye direct voice interaction nishchit kore.

---

## Page Contents (Navigation)

* **Getting Started**
    * [How EMP Works](#)
    * [Recommended Infrastructure](#)
    * [Release Notes](#)
* **Setup & Configuration**
    * [External Asterisk PBX Integration](#)
    * [Running Local AI Providers](#)
    * [Administration Panel Guide](#)
* **Developer Guide**
    * [Understanding Core Logic](#)
    * [Function Calls & API](#)
    * [Custom STS Implementation](#)

---

## Examples of Supported Providers
| Category | Provider Name |
| :--- | :--- |
| **Cloud Services** | Google, OpenAI, Anthropic |
| **Local/Open-source** | Vosk ASR, Kokoro TTS, Ollama LLM |

---

> **Note:** Last edited by Administrator on 01/28/2026. For further assistance, visit the [Discussion](#) tab.