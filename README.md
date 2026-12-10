# Imole_TCL mobile website (PWA)

This is a mobile-first, installable web app with the checklist, BUY/SELL and SHIFT/CHoCH selection, risk selection, local trade journal, win/loss/breakeven outcome tracking, P/L field, CSV export, app icons and offline cache.

## Publish it so Android can install it
A Progressive Web App must be served from an HTTPS website; opening index.html directly from Files will not enable installation.

### Free publishing with GitHub Pages
1. Sign in at https://github.com and create a new **public** repository named `imole-tcl`.
2. Extract this ZIP on a computer (or extract it using a file manager that supports ZIP files).
3. Upload the *contents* of this folder to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`.
4. Open repository **Settings → Pages**.
5. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The address will be `https://YOUR-USERNAME.github.io/imole-tcl/`.
7. On your Android phone, open that HTTPS address in Chrome.
8. Tap Chrome's three-dot menu → **Install app** or **Add to Home screen** → confirm.

## Data
Journal records are stored locally in the browser on that phone. They do not sync to other devices. Clearing site data may erase them. Export the journal regularly using the CSV button.

The app does not connect to a broker, place trades, issue trading signals, calculate lot size, or guarantee results. Risk percentage is recorded as a setting only. Use your own position sizing and risk controls.
