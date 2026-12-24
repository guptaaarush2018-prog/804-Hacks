# Wattson

**[Open the demo →](https://guptaaarush2018-prog.github.io/804-Hacks/)**

![Wattson after scanning the sample electric bill: a Resource Score of 51 and fixes ranked by yearly savings](docs/screenshot-scan.png)

*Shown with the built-in sample bill, not real household data.*

Utility bills are full of useful numbers that nobody reads. Wattson reads them for you. Take a photo of an electric, water or gas bill, or a grocery receipt, and it tells you how you compare with similar homes and which fixes would save you the most money.

The AI runs **on your own computer**, so your bills never leave it.

Built at 804 Hacks in Richmond, VA, for the "Build a Sustainable Future" track.

## What you get

- **A Resource Score** for energy, water and food, compared with a typical home your size
- **Fixes ranked by dollars saved**, with the biggest ones worked out from your own bill and rate
- **Reminders and a weekly routine**, so the fixes actually happen
- **Pantry alerts** for food about to spoil, with a meal idea that uses it
- **A history chart** to see whether any of it worked
- **Ask Wattson**, a private assistant that knows your numbers
- **Grid Sync**, which suggests cleaner, cheaper hours to run big appliances
- **Wattson City**, an opt-in map of anonymous block totals that shows leaks, grid strain and food waste
- **A small business mode** that reads demand charges and scores how evenly you use power

## Run it

1. Install [Ollama](https://ollama.com) and open it.
2. Build Wattson's model (downloads the ~6 GB `qwen3-vl:8b-instruct` vision model the first time):
   ```
   ollama create wattson -f demo/Modelfile
   ```
3. From this folder, serve the app and open http://localhost:8804:
   ```
   python3 -m http.server 8804
   ```

You'll see **AI on this laptop** in the header when the model is ready. If you skip Ollama, the sample bills, History demo, Grid Sync, Wattson City and Impact all still work.

## What's real and what's simulated

This was a hackathon project, so some of the city-wide data is made up for the demo:

| Real | Simulated for the demo |
|---|---|
| Reading bills and receipts with on-device AI | Hour-by-hour grid cleanliness and time-of-use prices (Grid Sync) |
| Scores, fixes, pantry alerts, history, Ask Wattson | Other neighborhoods' hot spots and homes on the city map |
| Your own block's signals on the city map (when sharing is on) | |
| Impact estimates (from sourced assumptions) | |

## How it's built

- One file, [index.html](index.html): plain HTML, CSS and JavaScript, with [Leaflet](https://leafletjs.com) and OpenStreetMap for the map. Data is saved in the browser. It's one file because there's no build step: GitHub Pages or `python3 -m http.server` serves it as is, and the eval reads the scanner's prompt and output format straight out of it, so there's only one copy to keep in sync.
- [demo/Modelfile](demo/Modelfile): the `wattson` model, an open-source vision model (Qwen3-VL 8B) with Wattson's knowledge and rules built in. The app sends each question along with the person's current numbers, and does all arithmetic itself so the model never has to.
- [Documentation.md](Documentation.md): problem statement, research with sources, market, marketing plan, business model, impact math and pitch plan.
- [eval/](eval/): an accuracy test for the scanner. On 9 test documents it read 36 of 37 key fields and all 33 receipt line items correctly.
- [docs/Wattson.pptx](docs/Wattson.pptx): the pitch deck.

## Error analysis

The one miss in 37 fields is the demand charge on the business bill ([eval/results.json](eval/results.json)): the model returned $31.90 instead of $489.28.
That $31.90 is the bill's basic customer charge, the line just above the three per-kW demand lines it should have added up.
Every other field on that bill was right, including the 56 kW peak demand, so the model found the charges table but took the wrong row.
At $0.57 per kW the value is below the app's $2–30 sanity range, so the app drops it and estimates 56 kW × $8.737 (Dominion's GS-2 summer rates) = $489.27.
That check only catches misreads outside the range, and a later local run got $389.33 on the same field, so this read isn't stable between runs.

## Design decisions & key technical takeaways

The AI runs on the user's laptop, not on a server. Bills show a person's address and habits, so [index.html](index.html) sends scans and chat questions only to a local Ollama server (`http://localhost:11434`) and keeps the results in the browser's `localStorage`. The cost is that the hosted copy can't read photos, so it says so on the page and offers sample bills instead.

The model reads and explains, and the app's own code does the math. The app sends the person's current numbers with each question (see [demo/Modelfile](demo/Modelfile)), so a small 8B model never has to do arithmetic.

We tested the scanner and fixed what the test found. [eval/run_eval.mjs](eval/run_eval.mjs) runs 9 documents and writes [eval/results.json](eval/results.json), and the commit "Add scanner accuracy test and fix the errors it found" came out of it. The one remaining miss is explained under Error analysis above.

Sample data stays separate from real data. The sample buttons turn on a yellow banner with a "Back to my data" button, so trying a demo bill can't change someone's real history (commit "Keep sample bills separate from real data with a sample mode").

Small businesses were added later as a second market (commit "Add small business mode"). Their bills have a demand charge, a fee per kW of the month's highest load, so the app scores load factor and uses Dominion's GS-2 rates, as described in [Documentation.md](Documentation.md).
