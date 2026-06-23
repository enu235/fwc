# FWC — World Cup 2026 Sticker Tracker

A single-page web app for tracking your FIFA World Cup 2026 Panini sticker collection.
Mark which stickers you have, see your completion progress, manage doubles/swaps, and
export your collection — all in the browser.

**Live site:** https://enu235.github.io/fwc/

## Features

- Track owned stickers and overall completion progress
- Manage doubles / swaps
- Excel export (via [ExcelJS](https://github.com/exceljs/exceljs))
- Works offline-friendly and mobile-first (installable, safe-area aware)

## How your data is stored

This is a **fully static, client-side app**. There is no server, account, or database.
Your collection is saved locally in your browser using `localStorage` and `indexedDB`,
so your data stays on your device. Clearing your browser storage will reset it — use the
in-app export to back up.

## Running locally

It's a single `index.html` file. Open it directly in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Hosting

Hosted as a static site on **GitHub Pages** from the `main` branch root. Because the app
is fully client-side, static hosting is all it needs.

## License

Personal project. Panini and FIFA World Cup are trademarks of their respective owners;
this is an unofficial fan-made tracker.
