# Kino v17.7 — PWA Package

This package contains the full offline-ready Progressive Web App for **Kino**:

- `Kino-v17_7.html` — Main app with matched header buttons (`Wrapped`, `Export`, `Import`), embedded fallback icon data URIs, and service worker registration.
- `manifest.webmanifest` — Installable PWA manifest with `any` and `maskable` icons.
- `sw.js` — Cache-first app-shell service worker with versioned cleanup.
- `icons/icon-192.png` — 192×192 squircle icon (Dune Play Monolith + rating arc + ledger ticks).
- `icons/icon-512.png` — 512×512 master squircle icon.
- `icons/icon-512-maskable.png` — 512×512 full-bleed maskable icon for Android adaptive masks.
- `icons/kino-icon.svg` — Vector source SVG.

## Hosting & Installation
1. Serve the folder over HTTPS or `localhost` (for example, GitHub Pages, Netlify, or `npx serve .`).
2. Open `Kino-v17_7.html` in Chrome/Edge on Android or Safari on iOS.
3. Choose **Add to Home screen** / **Install app**.
