# Contributing to ARA 2639 — Landscape Guide · Snow

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions that help guides keep groups warm, informed and together in snowy landscapes — in everyone's language — are especially welcome.

## Ground rules
- **Local-first, always.** A single `index.html`, no build step, no account, no tracking, no network calls and no participant data collection. Do not add analytics, CDNs, web fonts or remote APIs; it must work at a trailhead with no signal.
- **Trilingual parity (i18n).** Every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning and placeholders, including briefing vocabulary (exposure, layers, crossing, turnaround). A safety phrase that is softer in one language is a bug. Update all three in the same commit.
- **Guiding honesty.** Estimates support judgement; they never replace an official forecast, local knowledge or guide training. Keep assumptions (exposed skin, walking pace, assumed density) and the “not avalanche advice” notes visible in all languages.
- **Small, specific commits.** One concern per commit, message stating what changed (for example, `Clarify photo-stop guidance in PT and ES`).

## Running the tests
Node 20, from the repository root:

```sh
node tests/run.mjs
```

The suite checks trilingual strings, the snow tools (`data-tool` hooks), the banner reference and structure. It must pass before and after your change; if you intentionally change a checked string, update the test in the same commit and say why.

## Making a change
1. Open `index.html` in a browser, network disabled, and preview offline.
2. Switch through EN, PT and ES; confirm no label overflows or falls back — briefings are read aloud from this screen.
3. Try edge inputs: calm wind, extreme cold, zero depth, fresh vs wet density. Results must stay finite and plainly worded for a mixed-ability group.
4. Update `docs/guide.md` and `examples/scenarios.md` when wording or behaviour changes, in all three languages.
5. Run `node tests/run.mjs`, then open a pull request describing the change, languages touched and verification.

## Style
- Warm, clear briefing language; short result sentences a guide can say out loud.
- Metric units first (°C, km/h, cm, mm).
- No new dependencies; vanilla HTML, CSS and JavaScript.
- Keep the Snow theme and Landscape Guide voice: groups, stops, crossings, shared decisions.

## Reporting issues
Include language selected, exact inputs, result shown, result expected and browser. For translation issues, quote the current string and propose the correction.
