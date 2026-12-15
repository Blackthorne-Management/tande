# CLAUDE.md: Tande (Haitian Creole to English for Even Realities G2)

Every Claude session reads this first, on the computer or in the cloud (claude.ai/code). Then read `SPEC.md` (the full product spec) and `PROMPTS.md` (the phase-by-phase build prompts).

## The owner
- Not a developer.
- Use plain language. Skip jargon, or explain it in a few words.
- End every task with a short recap: what changed, and what (if anything) they need to do.
- They usually work from their phone, so keep answers short and easy to scan.

## Status
- **On hold (since December 2026).** The owner has put Tande on the back burner. Nothing is needed from them right now, so don't ask for clips, keys or decisions, and don't bring up open questions, unless they restart the project.
- **Current phase:** 0 (setup). No app or backend code exists yet.
- **When it resumes:** Phase 1, the speech-to-text benchmark. It will need recorded family clips and API keys from the owner at that point.
- Update this section at the end of each phase.

## Where things live
- **Source of truth:** GitHub, `Blackthorne-Management/tande`, branch `main`. The repo is private.
- **Backups:** the owner's computer pulls a nightly copy to `D:\Blackthorne Management\Backups\Tande (Kreyol)\repo`. It only reads from GitHub and never pushes. Don't work in that folder.
- **Glasses app (`/app`, not built yet):**
  - It does not auto-deploy.
  - During development it runs with `npm run dev` on the computer, and the owner scans the QR code in the Even Realities phone app.
  - For daily use it is packaged as an `.ehpk` file with the everything-evenhub `build-and-deploy` skill, for **private use only**.
  - **Never publish it to Even Hub** unless the owner says so.
- **Backend (`/backend`, not built yet):**
  - Planned as a Supabase Edge Function (`/translate`). **No Supabase project exists for Tande yet.**
  - The owner's free Supabase account already holds two projects (The Shadow Routine and the RSVP app). A Tande project may need a paid plan or a different host. **Ask before creating anything.**
  - When a host is chosen, record the project ID and the deploy method here. Rule: if the host auto-deploys from GitHub, never deploy from the command line.
- **Other services (planned, none set up yet):**
  - Anthropic (Claude API) for translation and replies.
  - A speech-to-text provider, chosen in Phase 1.
  - Their keys go in the backend's secrets, never in the app.

## Not on GitHub, on purpose
These live only in `D:\Blackthorne Management\Backups\Tande (Kreyol)\local-only`:
- `.env` (API keys for the benchmark and local testing).
- `bench/clips/`: recordings of family speaking Kreyòl, plus their reference transcripts. **These are private family voices. Never commit them, even by accident.**
- Build output: `.ehpk` packages, `dist/`, `node_modules/`.

`.gitignore` must cover all of the above. Check `git status` before every commit.

## How a change ships
1. **Sync first:** `git pull --rebase origin main`. A phone or computer session may have pushed.
2. Make the change.
3. **Run the checks** for every package you touched. All must pass:
   - `npx tsc --noEmit` (TypeScript strict mode)
   - `npm test` (unit tests: pause detection, WAV encoding, response parsing)
   - `npm run build`
   - Keep this list up to date as packages are added.
4. Check `git status`: no `.env`, clips, or build files staged.
5. **Commit to `main` and push**, unless the owner asks for a branch or PR.
   - Write the commit message in plain English with a bullet list.
   - End it with `Co-Authored-By: Claude <noreply@anthropic.com>`, using your actual model name.
6. If the owner says "don't push until I approve", wait for an explicit yes.

## Hard rules
1. **Ask before adding paid services or changing the architecture.**
2. **API keys never go in the app bundle.** They live only in the backend's secrets. The app authenticates to the backend with a token.
3. **Privacy:**
   - No raw audio is stored anywhere we control.
   - Transcripts are stored only on the phone, with a "clear history" button.
   - The glasses always show a visible listening indicator, and listening can be paused quickly. Family should know when it's on.
   - Cost logging records audio seconds and tokens only, never content.
4. **No em dashes in any user-facing text** (glasses, phone screens, error messages).
5. **Never guess Even Hub SDK APIs.** Use the everything-evenhub skills (`sdk-reference`, `handle-input`, `glasses-ui`, `design-guidelines`, and so on). If the skills aren't available, say so and check the SDK docs instead of guessing.
6. **Never touch the owner's other Supabase projects** or other repos.
7. **"Don't build yet" or "feedback only" means no code changes, commits or pushes.**

## Product decisions that must not be undone
- **v1 works in chunks, not live streaming:** audio is split at pauses (3 to 10 second clips), sent as 16 kHz mono WAV, then transcribed and translated.
- **Speed target:** under 2.5 seconds from when someone stops talking to text appearing on the glasses.
- **Claude model:** Haiku 4.5 (`claude-haiku-4-5-20251001`) by default for speed. Sonnet 5 (`claude-sonnet-5`) is an optional setting for better quality.
- **Claude returns JSON** with `kreyol_clean`, `english`, `confidence` (high / medium / low), and `replies` (each with `kreyol`, `pronunciation`, `english`).
- **Translation style:**
  - Translate meaning and tone, not word for word.
  - Never translate names. Use the family glossary.
  - If speech is unintelligible, return confidence "low" and "[unclear]". Never invent content.
- **Replies:**
  - At most 3.
  - Each under 8 words.
  - Warm and respectful, suitable for elders.
  - In Kreyòl with a simple pronunciation hint, or in English.
- **Glasses screens:**
  - Live: the last translation, max about 3 lines, plus a listening indicator.
  - Replies, and an expanded reply.
  - Showing the original Kreyòl is a toggle, off by default.
- **Controls:** single tap switches between Live and Replies; double tap pauses and resumes listening. Confirm these against the `handle-input` skill.
- **On a network error:** show "offline" on the glasses and keep listening. Never crash the session.
- **Glossary and history** are stored on the phone. Every request sends the glossary and the last 6 turns as text.

## Cloud sessions (claude.ai/code)
A cloud session has no `.env`, no family clips, no Even Hub simulator, no QR dev loop, and no glasses. Instead:
- **Code and tests:** run `npm ci`, then the checks above. Unit tests must not need API keys. Use saved transcripts or fake data.
- **Benchmark (Phase 1):** you can write and test the code, but you can't run it on the real clips. Tell the owner to run it from a computer session, and give the exact command.
- **Glasses UI:** you can't see it. Say so and rely on tests. Tell the owner what to check in the simulator or on the glasses next time they're at the computer.
- **Backend deploys and secrets:** only with the Supabase connector, once a project exists. Otherwise commit the code and tell the owner it is **not live yet**. Don't push app code that depends on an undeployed backend change.
- **everything-evenhub skills:** if they aren't installed in the cloud session, don't guess SDK calls. Leave SDK-dependent work for a computer session, or check the published SDK docs.
- Write scratch files outside the repo (for example `/tmp`), never in the project folder.

## Open questions (mention briefly at wrap-up, don't nag; skip them while the project is on hold)
- **The G2 mic may not pick up other people's voices well.** Test this with real family speech early.
- **Should the app skip the owner's own voice?** Not decided yet.
- **Backend host and auth token method:** not decided yet. A simple secret per device is the likely choice for private use.
