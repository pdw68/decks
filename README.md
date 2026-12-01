# Decks

Shuffle and draw from your own card decks (PNG or JPEG images in folders).

Your card images never go to GitHub. You import them from iCloud Drive inside the app, and each device keeps its own copy in the browser's storage.

## Files

- `index.html` – the whole app
- `manifest.webmanifest` – name and icons for installing it as an app
- `sw.js` – lets the app open offline
- `icons/` – the home-screen and Dock icons

## Updating

After you upload a changed `index.html`, open `sw.js` and change `decks-v1` to `decks-v2` (then v3, and so on). This makes installed copies pick up the new version.
