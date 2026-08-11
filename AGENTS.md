# AGENTS.md — Ghost Dictation

## Project Overview
Ghost Dictation is a Windows-only Python dictation tool. Hold a hotkey, speak,
release — your speech is transcribed via Groq's Whisper API and pasted at the
cursor. An optional AI mode proofreads the Slovak transcript through an LLM
cascade before pasting.

- **Repo:** https://github.com/MilJav11/ghost-dictation
- **Platform:** Windows only (uses `winsound`, `keyboard`, `pyautogui`)
- **Python:** 3.14
- **Entry point:** `main.py`

## Architecture

### Recording Flow (polling loop)
1. Loop polls `keyboard.is_pressed(HOTKEY)` / `is_pressed(AI_HOTKEY)` every 10ms.
2. On press: `sounddevice.InputStream` starts at 16kHz mono int16; `winsound.Beep(1000, 150)` signals start.
3. While held: audio chunks accumulate in a global list via `audio_callback`.
4. On release: stream stops, `winsound.Beep(500, 150)` signals stop, audio written to a temp `.wav`.
5. Recordings shorter than 0.3s are silently ignored (noise gate).

### Transcription
- Audio sent to **Groq** `whisper-large-v3-turbo`, language `sk`.
- A Slovak prompt string biases Whisper toward Slovak diacritics.

### AI Proofreading Cascade (ALT+F8 only)
Models tried in order; on failure or Czech contamination, fall through:

| Step | Provider    | Model                       |
|------|-------------|-----------------------------|
| 1    | Groq        | llama-3.3-70b-versatile     |
| 2    | Groq        | llama-3.1-8b-instant        |
| 3    | OpenRouter  | google/gemma-3-27b-it       |

- Step 3 is only available if `OPENROUTER_API_KEY` is set in `.env`.
- **Czech contamination guard:** Output is checked for Czech characters (`ě`,`ů`)
  and words (`moc`, `díky`, `není`, `jenom`, `taky`, `vůbec`, `říkám`).
  If detected, the next model in the cascade is tried.
- On total cascade failure: 3 low beeps (400Hz), original text used as-is.

### Text Output
- Corrected text is placed on the clipboard via `pyperclip`, then pasted with
  `pyautogui.hotkey('ctrl', 'v')`.

## Configuration

### `config.json`
```json
{ "HOTKEY": "f8", "AI_HOTKEY": "alt+f8", "SAMPLE_RATE": 16000, "CHANNELS": 1, "LANGUAGE": "sk" }
```

### `.env` (gitignored)
| Variable             | Required | Purpose                              |
|----------------------|----------|--------------------------------------|
| `GROQ_API_KEY`       | **Yes**  | Groq API — transcription + LLM steps |
| `OPENROUTER_API_KEY` | No       | OpenRouter — cascade step 3 fallback |

If `GROQ_API_KEY` is missing, the script exits with an error.

## Dependencies
| Package         | Purpose                                      |
|-----------------|----------------------------------------------|
| `groq`          | Groq SDK — Whisper transcription + Llama LLM |
| `sounddevice`   | Audio capture from microphone                |
| `numpy`         | Audio buffer concatenation                   |
| `scipy`         | Writing `.wav` files                         |
| `keyboard`      | Global hotkey detection (polling loop)        |
| `pyautogui`     | Simulating Ctrl+V paste                      |
| `pyperclip`     | Clipboard access for Unicode text            |
| `python-dotenv` | Loading `.env` secrets                       |
| `openai`        | OpenRouter-compatible client (OpenAI SDK)     |
| `winsound`      | Audio feedback beeps (Windows built-in)       |

## Logging
- Module-level: `INFO` level, format: `HH:MM:SS  LEVEL       message`.

## Constraints
- **Do not** split `main.py` into modules without explicit approval.
- **Do not** add type hints without explicit approval.
- **Do not** change the LLM cascade fallback order without a documented reason.
- **Do not** hardcode secrets; always use `.env`.
- This is a **Windows-only** project — do not introduce cross-platform
  abstractions or remove Windows-specific dependencies.
- **Do not** commit, tag, release, or push without explicit approval.
