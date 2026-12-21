# Contributing to ARA 3004 — Fantasy Guide

Thanks for helping guide travellers. This is a small, local-first, trilingual (EN/PT/ES) dreams & fantasy agent: one static `index.html`, no build step, no backend, no accounts.

## Ground rules
- **Local-first, always.** Routes, crossroads answers, tolls and travel journals must stay in the browser (local storage) until the user exports them. Never add analytics, trackers or any network call carrying user content.
- **i18n parity.** Every user-visible string exists in English, Português (Brasil) and Español. Change a crossroads question, route prompt or label in one language and update the other two in the same commit; keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Imagination, not diagnosis.** The Fantasy Guide is a creative companion. Do not add medical or psychological claims, and keep the gentle disclaimer intact in all three languages.
- **Accessibility.** Journals and route choices must stay usable by keyboard and screen reader, with visible focus and sufficient contrast in every language.

## Making a change
1. Fork and branch from `main`, e.g. `feat/crossroads-questions` or `fix/pt-toll-label`.
2. Edit `index.html` directly and open it in a browser to try your change; there is nothing to install.
3. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   They check page structure, the three language dictionaries, the READMEs, the banner and the workflows. CI runs the same command on push and pull request.
4. Keep commits small and specific, and update `CHANGELOG.md` under Unreleased.
5. Open a pull request explaining what changed and how you tested it; a sample guided journey in EN/PT/ES shows a guiding change best.

## Good first contributions
- New crossroads questions, impossible tools or toll ideas, translated into all three languages.
- Better arrival reflections ("what is different now?").
- Export polish that keeps the journal on the device.

## Reporting issues
Describe expected vs. actual behaviour, browser and selected language. Never paste a real private dream journal into an issue — invent a harmless example.
