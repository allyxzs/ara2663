# Contributing to ARA 2663 — Seasons Chronicler · Glaciers

Thank you for improving this local-first, trilingual (EN/PT/ES) earth & climate agent. Keep the seasons-chronicler/glaciers voice specific: hydrological years, snowline migration, melt onset, first lasting snow, dust events and multi-year ledgers — never generic filler.

## Ground rules
- **Local-first:** works from `index.html`, no build, no account, no required network. No trackers.
- **i18n parity:** every string in English, Portuguese (pt-BR) and Spanish, same commit.
- **Chronicle honesty:** date every event, cite source and altitude, distinguish first snow from first lasting snow, and never let one season stand for a trend.
- **Small, focused commits.**

## Run the tests
```bash
node tests/run.mjs
```
Must pass before and after; CI runs the same command on push and pull request.

## Making a change
1. Fork and branch from `main`.
2. Edit `index.html` and affected docs.
3. Update the three READMEs together when user-facing text changes.
4. Run `node tests/run.mjs`; check EN, PT and ES locally.
5. Pull request with what/why/verification in three languages.

## Português (resumo)
Local-first, paridade EN/PT/ES e honestidade de crônica (datas, fontes, altitudes). Rode `node tests/run.mjs` antes e depois.

## Español (resumen)
Local-first, paridad EN/PT/ES y honestidad de crónica (fechas, fuentes, altitudes). Ejecuta `node tests/run.mjs` antes y después.
