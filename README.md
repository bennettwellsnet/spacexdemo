# SpaceX live launch board

Live 2027 SpaceX launch counter, plus the final 2026 archive, for [bennettwells.net/spacexdemo](https://bennettwells.net/spacexdemo).

Launch rows come from [Launch Library 2](https://thespacedevs.com). A GitHub Action refreshes `launches.json` once a day. The pages are static HTML plus `board.js`.

## Local

```bash
python3 scripts/fetch_launches.py
python3 -m http.server 8080
# open http://127.0.0.1:8080/
```

## Data

- `scripts/fetch_launches.py`: paginates LL2 for the live year, 2027 (including suborbital Starship)
- `launches.json`: live-year snapshot used by `index.html` and the `*-2027.html` pages
- `launches-2026.json`: frozen final 2026 snapshot used by `2026.html` and the `*-2026.html` pages
- Each page sets its year and data file on `<body>` (`data-year`, `data-src`, `data-final`); `board.js` reads them
- Payload mass uses Launch Library 2 `payload_flights` when a mass is published; Starlink and other gaps still use class estimates (not telemetry)
- SpaceXAI brief: set repo secret `XAI_API_KEY` (from [console.x.ai](https://console.x.ai)). The refresh Action writes a 2–3 sentence snapshot brief into `launches.json`. Local: `XAI_API_KEY=... python3 scripts/fetch_launches.py`

## Deploy

Pushes to `main` copy `*.html`, `board.js`, and `launches.json` into `bennettwellsnet/bennettwells-website` via `.github/workflows/sync-to-website.yml`.
