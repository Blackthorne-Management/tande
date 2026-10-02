# Tande: Haitian Creole to English live translator for Even Realities G2

"Tande" means "listen / hear" in Kreyòl. This file is the project spec. Read it fully before writing code, and keep it updated as decisions change.

## Goal

When family members speak Haitian Creole (Kreyòl Ayisyen) near me, the G2 glasses show:
1. An English translation of what was said, within about 2 seconds of them finishing.
2. Two or three short suggested replies I can say back, in Kreyòl (with a simple pronunciation hint) or English.

The built-in Even Translate feature does not support Haitian Creole, so this is a custom Even Hub app.

## Hard facts about the platform (verify against the everything-evenhub skills and SDK docs)

- Apps are Vite + TypeScript web apps using `@evenrealities/even_hub_sdk`, running inside the Even Realities phone app's WebView.
- Mic: `bridge.audioControl(true)` turns on the G2 mic. Audio arrives through `bridge.onEvenHubEvent` as `event.audioEvent.audioPcm` (Uint8Array), PCM 16 kHz, mono, 16-bit.
- The `g2-microphone` permission must be declared in `app.json`.
- The SDK does NOT expose Even's built-in speech-to-text. We supply our own STT.
- The glasses display is small and monochrome green. Keep text short. The device holds fewer containers than the simulator shows, so test on real glasses early.
- Dev loop: `npm run dev`, then scan the QR code in the Even Realities app. Use the Even Hub simulator for desktop testing.
- Always prefer the official everything-evenhub skills (/quickstart, /template, build-and-deploy, etc.) over guessing SDK APIs.

## Architecture

```
G2 mic ──PCM──▶ Tande app (phone WebView)
                  │  voice activity detection, chunk on pauses
                  ▼
           Backend (Supabase Edge Function, holds API keys)
                  │ 1. Speech-to-text (Kreyòl)
                  │ 2. Claude: translate + suggest replies
                  ▼
           JSON result ──▶ app ──▶ glasses display + phone history
```

### Why chunked instead of true streaming (v1)
Streaming Kreyòl STT support is uncertain across providers. v1 segments audio on silence (target 3 to 10 second utterances), wraps each segment as WAV, and sends it to the backend. v2 can move to streaming if a provider proves good at Kreyòl in real time.

## Components

### 1. Glasses app (`/app`)
- Scaffold with `/template --asr tande` from everything-evenhub.
- Buffer PCM, run lightweight energy-based VAD (tunable silence threshold and min/max segment length).
- Convert segment to 16 kHz mono WAV, POST to backend with a short-lived app token.
- Glasses screens:
  - **Live**: last translation (English, wrapped, max ~3 lines) with a small "listening" indicator.
  - **Replies**: up to 3 suggested replies; scroll with R1 ring or TouchPad, tap to expand.
  - **Expanded reply**: the Kreyòl phrase plus a simple pronunciation hint.
  - Toggle: show original Kreyòl line above English (off by default).
- Phone WebView screen: scrolling history (Kreyòl original, English, replies), settings, glossary editor.
- Controls: single tap = cycle Live/Replies, double tap = pause/resume listening (confirm with SDK conventions).

### 2. Backend (`/backend`, Supabase Edge Function in TypeScript/Deno)
- Endpoint `POST /translate`: accepts WAV + recent context (last 6 turns, text only) + glossary.
- Step 1, STT: provider behind an interface so we can swap. Candidates to benchmark:
  - OpenAI Whisper / gpt-4o-transcribe with language `ht`
  - AssemblyAI (advertises Haitian Creole support)
  - ElevenLabs Scribe (check whether Haitian Creole is in its language list)
  - Self-hosted fine-tuned Whisper for Haitian (Hugging Face) as a later option
- Step 2, Claude API (Messages API). Default model `claude-haiku-4-5-20251001` for speed; allow `claude-sonnet-5` via setting for quality. Force JSON output:
  ```json
  {
    "kreyol_clean": "cleaned-up transcript",
    "english": "natural English translation",
    "confidence": "high | medium | low",
    "replies": [
      {"kreyol": "...", "pronunciation": "...", "english": "..."}
    ]
  }
  ```
- System prompt guidance for Claude:
  - The input is noisy ASR output of Haitian Creole family conversation, possibly mixed with English or French. Repair obvious ASR errors using context before translating.
  - Translate meaning and tone, not word for word. Keep idioms natural (explain briefly only if the literal meaning matters).
  - Replies: warm, respectful, short (under 8 words), appropriate for talking with family and elders.
  - Use the glossary for names, nicknames, and family terms. Never translate names.
  - If the transcript is unintelligible, return confidence "low" and English "[unclear]" rather than inventing content.
- Return total latency per stage in response headers for tuning.

### 3. Glossary / family context
- Editable list stored per user: family names and nicknames, relationships, recurring places, foods, phrases.
- Passed to STT as vocabulary hints where the provider supports it, and always to Claude.

## Non-functional requirements
- **Latency target**: under 2.5 s from end of speech to text on glasses.
- **Privacy**: no raw audio stored anywhere. Transcripts stored only on the phone by default, with a "clear history" button. A visible listening indicator on the glasses and a quick pause. Family should know when it's on.
- **Secrets**: API keys only in Supabase secrets, never in the app bundle. App authenticates to the backend with a token.
- **Cost logging**: log audio seconds and tokens per request (no content) to estimate monthly cost.
- **Failure behavior**: network error shows "offline" on glasses and keeps listening; never crash the session.

## Build phases
0. Environment: install everything-evenhub plugin, confirm simulator runs.
1. **STT benchmark first**: script in `/bench` that runs recorded family clips (in `/bench/clips`, with my own reference transcripts) through each STT provider and reports word error rate and latency. Pick the winner before building UI.
2. Backend `/translate` with provider interface + Claude step + tests using saved transcripts.
3. Glasses app: mic capture, VAD, upload, Live screen. Test in simulator with audio device, then on real G2.
4. Replies screen, expanded reply, phone history, glossary editor.
5. Tuning: VAD thresholds, prompt tweaks, model choice, latency.
6. Package with build-and-deploy for private use (Even Hub upload optional later).

## Conventions
- TypeScript strict mode. Small modules. Unit tests for VAD, WAV encoding, and response parsing.
- No em dashes in any user-facing text.
- Ask me before adding paid services or changing the architecture.
