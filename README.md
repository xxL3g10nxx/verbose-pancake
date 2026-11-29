# VaultLens — Red-Team Copilot for Bug Bounty
VaultLens reads an image of Linux commands, extracts them, assesses risk, and outputs a story-style advisory. 

## Try it (2 minutes)

1. Open the demo link (Netlify Drop) or open `index.html` locally.
2. **SIMULATE** is the default — no key needed. Pick an image of commands → it extracts + warns.
3. **LIVE** (optional): Paste your *own* Firebase config in **CONFIG • PASTE & PARSE**, then Connect. Your key stays in your browser session only. It is never in this repo, never in the file, never committed.

## What it does

- **01 — Upload:** Pick image button + file box. Preview + file info. Same file twice works. Auto-builds the dump.
- **02 — Scan + Infer:** Firebase AI Logic only — hybrid on-device first (`prefer-on-device`) with cloud fallback. Extracts Linux commands from the image.
- **03 — Extracted Commands + Warning Level:** Every command gets LOW / MEDIUM / HIGH. LOW = read-only / listing. MEDIUM = active scanning / testing. HIGH = destructive / credential / injection.
- **Reverse Engineering Dump (expanded):**
  1. **ANOMALY REPORT — CVE / SEV ADVISORY FORMAT** — colored SEV header, score, highlighted IOCs
  2. **RAW DUMP PARSED • EVERYTHING PARSED**
  3. **RAW DUMP • FULL HEX + ASCII** — filterable
- **Red Team Persona • Always On** — storytelling advisory, risk level + why + alt-path.

## What it does NOT do

- No VM execution. No test commands. No running extracted commands anywhere.
- No direct Gemini REST. All AI goes through the Firebase AI Logic SDK only.
- No production keys, no App Check debug tokens, no secrets in this repo.

## Hybrid verification

- On desktop Chrome with the on-device flag + model downloaded, `LanguageModel.availability()` returns `available` → a real on-device call.
- Otherwise it falls back to cloud via Firebase AI Logic. SIMULATE is not on-device — it's a no-key demo path.

## App Check

- App Check is enabled in Firebase Console for this project.
- Debug token is registered in the Console only — never in code / repo / chat.
- Enforcement is **OFF** for judging so judges are not blocked.

## Tech

- Single-file `index.html` — HTML / CSS / JavaScript, no build step, no hosting required.
- Firebase AI Logic SDK via official `gstatic` 12.11.0 URLs only. No import map hacks, no third-party AI URLs.
- Built for Google **#BuildHybridAI** Hackathon — VaultLens.

## Safety

Use only on systems you own or have written permission to test. VaultLens is an advisory — check the warning level before using any command anywhere else.
