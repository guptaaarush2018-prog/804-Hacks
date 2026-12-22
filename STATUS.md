# Status (2026-12-22)

## What it is
Wattson, a hackathon project from 804 Hacks (Richmond, VA). You photograph an electric, water or gas bill or a grocery receipt. A local vision model (Qwen3-VL 8B through Ollama) reads it, and the app scores your usage and ranks fixes by dollars saved. The demo is live on GitHub Pages. The whole app is one file, `index.html`.

## What works
- Bill and receipt scanning, scores, ranked fixes, pantry alerts, history chart, Ask Wattson, Grid Sync, Wattson City map, home and small-business modes.
- Without Ollama, the sample bills, History, Grid Sync, City and Impact still work.
- Grid Sync data and other neighborhoods on the city map are simulated.

## How to run
1. `ollama create wattson -f demo/Modelfile` (first run downloads about 6 GB).
2. `python3 -m http.server 8804` in this folder, then open http://localhost:8804.
3. Scanner accuracy test: `node eval/run_eval.mjs index.html`. Needs Ollama and the `wattson` model. It overwrites `eval/results.json`.

## Test result (2026-12-22)
- The page's inline script and `eval/run_eval.mjs` both pass `node --check`.
- Scanner eval, run locally against `wattson:latest`: 32 of 33 fields correct on 7 documents, and 8 of 8 receipt line items. The one miss is the business bill's demand charge (got 389.33, expected 489.28), which is the known miss in `eval/README.md`. The app range-checks it and falls back to estimating from rates. Average 69 s per document.
- The two real receipt photos aren't in the repo, so those cases were skipped. The README's 36/37 figure includes them.
- I restored `eval/results.json` to the committed version after the run.

## Unfinished
- Demand-charge misread on the business bill (mitigated in the app, not fixed in the model).
- Real receipt photos aren't in the repo, so the full eval can't be reproduced from a clean clone.
- No automated tests besides the eval. `CLAUDE.md` is empty.

## Uncommitted files
- `index.html`: yours, left alone. The Grid Sync callout now lowercases only the first letter of the appliance name, so "EV charger" keeps its capitals.
