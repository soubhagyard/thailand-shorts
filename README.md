# Thailand Shorts

Offline shot-list app for the Thailand trip (12–24 Dec 2026). Vanilla HTML, no backend.

## Put it on GitHub Pages
1. Create a repo `thailand-shorts` and upload every file in this folder to the repo root (keep it flat, no subfolders).
2. Settings → Pages → Deploy from branch → `main` / root.
3. Open `https://rdsoubhagyaai-sketch.github.io/thailand-shorts/` on the S25 in Chrome.

## Install on the Galaxy S25
- In Chrome: ⋮ menu → **Add to home screen → Install**, or use the **Install app** button on the Checklist tab.
- Open it once while online so it's saved for offline use, then test it in airplane mode before you fly.
- Opening `index.html` straight from the phone's storage will NOT work offline. It has to be served over https.

## Updating
Change any file → bump `CACHE` in `sw.js` (`thailand-shorts-v1` → `v2`) and `VERSION` in `index.html`, or the phone keeps the old copy.

## Your data
Ticks and notes stay on this phone only (browser storage). Use **Save backup file** on the Checklist tab every few days.
