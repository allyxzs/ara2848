# Contributing to ARA 2848 — Time Chronicler · Revolutions

Thank you for improving this local-first, trilingual (EN/PT/ES) history & heritage agent.

## Principles
- **Local-first:** `index.html` must work by opening it in a browser — no build step, no account, no tracking, no network dependency for core use.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Never add a feature in one language only; keep README.md, README.pt-BR.md and README.es.md in sync.
- **Evidence first:** dates need calendar and source; mark uncertainty instead of smoothing it over.

## Before you commit
1. Run the test suite: `node tests/run.mjs` — it must pass.
2. Open `index.html` locally and switch EN/PT/ES to check layout and parity.
3. Keep commits small and descriptive (one topic per commit).

## Pull requests
Describe what changed, which languages were touched, and paste the `node tests/run.mjs` result. Screenshots help for visual changes.

## Português
Mantenha o projeto local-first (sem build, conta ou rastreamento), a paridade EN/PT/ES em toda string e nos três READMEs, e rode `node tests/run.mjs` antes de enviar. Commits pequenos e descritivos.

## Español
Mantén el proyecto local-first (sin build, cuenta ni rastreo), la paridad EN/PT/ES en cada texto y en los tres README, y ejecuta `node tests/run.mjs` antes de enviar. Commits pequeños y descriptivos.
