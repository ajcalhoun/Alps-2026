# Christmas Markets 2026

AJ & Emery's Christmas-market road trip through Bavaria, Tirol and Franconia, Dec 17-24, 2026.

A single-page trip app (adapted from [Europe-2026](https://github.com/ajcalhoun/Europe-2026)):

- **Itinerary** - day-by-day plan for Dec 17-24 (Charlotte → Munich → Bad Tölz → Achensee → Hall in Tirol → Innsbruck → Neuschwanstein/Hohenschwangau → Augsburg → Rothenburg → Nuremberg → Munich → home), with live sync from the Google Sheet's "flow" tab
- **Weather** - forecasts by destination via [open-meteo.com](https://open-meteo.com) (free, no API key), with climate averages outside the 16-day forecast window

## How it connects to the sheet

The app reads the trip spreadsheet through Google's public `gviz/tq` CSV endpoint - no API key or OAuth. The sheet just needs to be shared as "Anyone with the link can view." The sheet ID lives in `index.html` as `SHEET_ID`.

## Files

- `index.html` - the whole app (React via CDN, no build step)
- `manifest.json` - installable web-app manifest
- `192 × 192 PNG.png` / `512 × 512 PNG.png` - app icons

## Running

Hosted with GitHub Pages. To run locally, just open `index.html` in a browser.
