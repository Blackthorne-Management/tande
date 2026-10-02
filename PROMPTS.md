# Tande: Claude Code prompts, phase by phase

Paste these one at a time. Finish and test each phase before moving on. Put `CLAUDE.md` in the project root first so Claude Code reads it automatically.

## Setup (run in your terminal first)

```
mkdir tande && cd tande
# copy CLAUDE.md into this folder
claude
```

Inside Claude Code, install the official Even Hub plugin:

```
/plugin marketplace add even-realities/everything-evenhub
/plugin install everything-evenhub@everything-evenhub
```

## Prompt 0: Orientation

```
Read CLAUDE.md carefully. Then summarize back to me: the architecture, the build phases, and anything in the spec you think is wrong, risky, or needs verifying against the everything-evenhub skills and current SDK docs. Don't write code yet. Ask me any questions you need answered before Phase 1.
```

## Prompt 1: STT benchmark (most important step)

Before this, record 10 to 20 short clips of family speaking Kreyòl (with their OK), mix of clean and noisy, and write what was actually said in a matching .txt file.

```
Phase 1. Build the STT benchmark in /bench.
- Input: /bench/clips/*.wav (or .m4a, convert to 16 kHz mono WAV with ffmpeg) with matching reference transcripts in .txt.
- Implement a provider interface and adapters for OpenAI (Whisper and gpt-4o-transcribe, language "ht"), AssemblyAI, and ElevenLabs Scribe. First check each provider's docs to confirm Haitian Creole support and the correct language code; skip and report any that don't support it.
- Output a table: provider, average WER, WER on noisy clips, average latency, estimated cost per hour.
- Also run each transcript through the Claude translate step from CLAUDE.md and save the English output next to it so I can judge translation quality myself.
- Read API keys from .env. Add .env to .gitignore.
Tell me which keys I need before running.
```

## Prompt 2: Backend

```
Phase 2. Build the Supabase Edge Function /translate per CLAUDE.md using the STT provider I picked: [PROVIDER].
- Keep the provider interface so I can swap later.
- Implement the Claude step with the system prompt guidance in CLAUDE.md and strict JSON parsing with a retry on malformed output.
- Token auth from the app, keys in Supabase secrets, per-stage latency in response headers, cost logging without content.
- Write tests using the saved transcripts from /bench.
- Give me exact commands to deploy with the Supabase CLI and set secrets.
```

## Prompt 3: Glasses app, live translation

```
Phase 3. Scaffold the glasses app in /app using /template --asr, named tande.
- Declare the g2-microphone permission.
- Capture PCM from the G2 mic, implement energy-based VAD with tunable settings, encode segments as 16 kHz mono WAV, POST to /translate.
- Live screen on glasses: English translation, max 3 lines, plus a listening indicator. Double tap pauses and resumes.
- Show "offline" on network errors and keep listening.
- Unit tests for VAD and WAV encoding.
- Get it running in the Even Hub simulator with my laptop mic, then give me the steps to load it on my real G2 via QR code.
```

## Prompt 4: Replies, history, glossary

```
Phase 4. Add:
- Replies screen on the glasses (up to 3), navigable with the R1 ring and TouchPad, tap to expand into the Kreyòl phrase plus pronunciation hint.
- Optional toggle to show the original Kreyòl line above the English.
- Phone WebView: scrolling history, clear-history button, settings (model choice, VAD sensitivity, show-original toggle), and a glossary editor for family names, nicknames, and common phrases. Store locally on the phone.
- Send the glossary and last 6 turns of context with each request.
Check the display constraints skill and test on real glasses, since the device fits less than the simulator.
```

## Prompt 5: Tuning

```
Phase 5. Help me tune. Add a debug overlay (phone only) showing per-stage latency and segment length. Then walk me through adjusting VAD thresholds and comparing Haiku vs Sonnet on 10 real conversations for speed vs translation quality. Suggest prompt changes based on the errors I report.
```

## Prompt 6: Package

```
Phase 6. Use build-and-deploy to package Tande for private use on my glasses. Don't publish publicly. Tell me what's required if I later want to share it on Even Hub.
```

## Tips while working with Claude Code

- If it guesses an SDK function name, tell it: "Check the everything-evenhub skill for this instead of guessing."
- After each phase, ask: "Run the tests and show me what's still unverified."
- Keep sessions focused on one phase; start fresh with `/clear` between phases so CLAUDE.md stays the source of truth.
