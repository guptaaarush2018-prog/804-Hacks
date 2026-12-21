# Wattson

**[Open the demo →](https://guptaaarush2018-prog.github.io/804-Hacks/)**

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

- One file, [index.html](index.html): plain HTML, CSS and JavaScript, with [Leaflet](https://leafletjs.com) and OpenStreetMap for the map. Data is saved in the browser.
- [demo/Modelfile](demo/Modelfile): the `wattson` model, an open-source vision model (Qwen3-VL 8B) with Wattson's knowledge and rules built in. The app sends each question along with the person's current numbers, and does all arithmetic itself so the model never has to.
- [Documentation.md](Documentation.md): problem statement, research with sources, market, marketing plan, business model, impact math and pitch plan.
- [eval/](eval/): an accuracy test for the scanner. On 9 test documents it read 36 of 37 key fields and all 33 receipt line items correctly.
