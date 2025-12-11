# AI Voice Assistant

A lightweight, extensible voice assistant built with OpenAI and Python. This project demonstrates how to convert speech-to-text, generate AI responses, and synthesize speech — enabling a natural voice-driven interface for applications, scripts, or prototypes.

---

## Table of Contents

* [Demo](#demo)
* [Features](#features)
* [Tech Stack](#tech-stack)
* [Architecture Overview](#architecture-overview)
* [Installation](#installation)
* [Configuration](#configuration)
* [Usage](#usage)
* [Examples](#examples)
* [Development](#development)
* [Testing](#testing)
* [Troubleshooting](#troubleshooting)
* [Contributing](#contributing)
* [License](#license)

---

## Demo

> Quick demo (concept):

1. Press the `Listen` button or run `python assistant.py --listen`.
2. Speak your question ("What's the weather?").
3. Assistant transcribes your voice, sends it to the OpenAI model, then speaks the response aloud.

---

## Features

* Real-time speech-to-text (microphone input)
* Conversational prompts forwarded to OpenAI (chat or instruction models)
* Text-to-speech playback of AI responses
* Session-based conversation memory (short-term)
* Pluggable backends: swap STT/TTS providers or local models
* Command handling for basic system interactions (open apps, search, timers)

---

## Tech Stack

* Python 3.10+ (works on Windows/macOS/Linux)
* OpenAI API (ChatCompletion or Responses)
* Speech-to-Text: OpenAI Whisper, VOSK, or cloud STT providers (configurable)
* Text-to-Speech: pyttsx3, Google TTS, or cloud TTS (configurable)
* Optional: `sounddevice`/`pyaudio` for microphone I/O

---

## Architecture Overview

1. **Capture**: Record audio from microphone.
2. **Transcribe**: Convert audio→text using STT.
3. **Generate**: Send user text to OpenAI; receive response.
4. **Synthesize**: Convert AI text→speech and play audio.
5. **Loop**: Maintain context for follow-up turns.

---

## Installation

```bash
# clone
git clone https://github.com/yourname/ai-voice-assistant.git
cd ai-voice-assistant

# create virtual environment
python -m venv venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# install requirements
pip install -r requirements.txt
```

`requirements.txt` should include (example):

```
openai
sounddevice
pydub
whisper   # optional; or vosk
pyttsx3
python-dotenv
requests
```

---

## Configuration

Create a `.env` file in the repo root with the following variables:

```ini
OPENAI_API_KEY=your_openai_api_key
STT_PROVIDER=whisper     # or vosk, google
TTS_PROVIDER=pyttsx3     # or google
VOICE=alloy              # provider-specific
LANG=en
```

### Notes

* If using local Whisper, ensure the model files are available and the `whisper` package is installed.
* For cloud STT/TTS providers, set their credentials as additional env vars.

---

## Usage

### Run the assistant in interactive mode

```bash
python assistant.py
```

### CLI flags (examples)

```
--listen      Start microphone listen loop
--file FILE   Transcribe a single audio file
--no-tts      Don't play responses (print only)
--model NAME  Use specific OpenAI model (default: gpt-4o-mini)
```

---

## Examples

### Minimal example (pseudo)

```python
from assistant import VoiceAssistant

assistant = VoiceAssistant()
assistant.listen_and_respond()
```

### Programmatic query

```python
response = assistant.ask("Summarize this paragraph")
print(response)
```

---

## Development

* Modular structure: `stt/`, `tts/`, `core/`, `utils/`
* Add a new provider by implementing `Transcriber` or `Synthesizer` interfaces.
* Keep prompts in `prompts/` and system messages configurable.

---

## Testing

* Unit tests for prompt formatting, converters, and provider adapters.
* Integration tests: mock OpenAI responses and audio I/O.

---

## Troubleshooting

* **No microphone input**: Ensure microphone permissions and correct default device.
* **Audio playback distorted**: Try `pydub` to normalize sample rates.
* **Authentication errors**: Confirm `OPENAI_API_KEY` in `.env` and restart.

---

## Contributing

Contributions welcome! Please open an issue or PR. Follow the repo's code style and include tests for new features.

---

## License

MIT License — see `LICENSE` file for details.

---

## Acknowledgements

Built with ❤️ using OpenAI and open-source speech/audio libraries.
