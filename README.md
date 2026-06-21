# Jarvis: Autonomous Desktop AI & Voice Automation Agent

A production-grade, asynchronous *Desktop AI Assistant* built in Python. Jarvis integrates advanced Speech-to-Text (STT), Text-to-Speech (TTS), and modular system execution layers to automate desktop operations, handle system inquiries, and process native workflows through natural language commands.

## 🛠️ Tech Stack & Architecture Toolkit
* *Core Runtime:* Python 3.12+
* *Speech Recognition:* SpeechRecognition Framework (Google Web API Client)
* *Audio Engine (TTS):* Pyttsx3 (Offline Multi-Platform Native Engine)
* *System Automation:* OS Module, Subprocess Abstraction, Webbrowser Framework
* *Thread Management:* Asynchronous Event Execution Loop

---

## 🏗️ Core Architectural Modules

### 1. Perceptual Processing Layer (Voice Ingestion)
* Implements background ambient noise calibration using dynamic energy thresholds.
* Orchestrates asynchronous microphone inputs to extract clean raw acoustic buffers.
* Converts voice waveforms into structural text blocks utilizing scalable cloud/local STT endpoints.

### 2. Behavioral Command Routing (Cognitive Core)
* Deploys a deterministic text-parsing engine to map semantic intents to executable native sub-routines.
* Features custom keyword triggers (e.g., "Jarvis", "Wake Up") to minimize computational overhead during idle routines.
* Handles runtime fallback states smoothly when processing unmapped or ambiguous system intents.

### 3. Native Operating System Ingestion (Execution Engine)
* *Web Automation:* Injects parameters dynamically into system default browsers for zero-click cross-platform searching.
* *App Process Control:* Spawns isolated shell threads using native OS abstractions to initialize hardware/software tools safely.
* *Dynamic Auditory Feedback:* Leverages offline, low-latency TTS synthesis vectors to stream structural status responses back to the operator.

---

## 🏃‍♂️ Sample Operational Workflow

```text
[SYSTEM INTERACTION LOG] [AUDIT] Listening for wake word stimuli... [INGEST] Audio Buffer Ingested: "Jarvis, launch college repository grid" [ROUTER] Intent Parsed: SYSTEM_LAUNCH_BROWSER | Target: GitHub [EXECUTE] Spawning subprocess grid for default system browser. [FEEDBACK] Audio
