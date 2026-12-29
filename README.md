# Ghost Dictation

Push-to-talk voice dictation for Windows, tuned for Slovak. Hold a key, speak, release, and the text is pasted at the cursor.

> **Status: archived, no longer maintained.**
> I built this before I knew about [Handy](https://github.com/cjpais/Handy), a free, open-source app that does the same job offline. I use Handy now and recommend it instead.
>
> Groq shut down both Llama models used by the grammar correction mode on 16 August 2026. That mode now works only if you set `OPENROUTER_API_KEY`; without it, the original transcript is pasted unchanged.

## How it works

| Hotkey | What happens |
|---|---|
| Hold `F8` | Speech is transcribed by Whisper (`whisper-large-v3-turbo` on Groq) and pasted |
| Hold `Alt+F8` | Same, but an LLM corrects the Slovak grammar before pasting |

Correction tries these models in order and moves on when one fails:

1. `llama-3.3-70b-versatile` on Groq (shut down)
2. `google/gemma-3-27b-it` on OpenRouter (optional)
3. `llama-3.1-8b-instant` on Groq (shut down)

If every model fails, you hear three low beeps and get the uncorrected transcript.

## The Slovak part

General-purpose models tend to drop Slovak diacritics or drift into Czech, which is a closely related language. Two things in `main.py` deal with that:

- **Prompt hint for Whisper:** a short Slovak sentence full of diacritics (`žĺtok`, `mäkčeň`, `vôľa`) steers the transcription towards correct spelling.
- **Output check for the LLM:** a correction that contains the Czech letters `ě`, `ů` or `ř`, or has no diacritics at all, is rejected and the next model is tried.

The check is a simple heuristic. It misses Czech text without those three letters, and it wrongly rejects Slovak text that mentions a Czech name such as Jiří.

## Installation

Requires Windows and a [Groq API key](https://console.groq.com/keys).

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python main.py
```

Put your keys in `.env` before the last step. Hotkeys and language are set in `config.json`.

## Privacy and limitations

- Audio is sent to Groq. With `Alt+F8`, the transcript also goes to Groq and, if configured, OpenRouter. Their own data policies apply.
- Recognized text is printed to the console.
- Pasting replaces whatever was in the clipboard.
- The Whisper hint and the correction prompt are written for Slovak, so changing `LANGUAGE` alone is not enough for other languages.
- There are no automated tests.
