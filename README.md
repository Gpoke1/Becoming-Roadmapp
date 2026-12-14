# Becoming — Personal Growth Roadmap

Responsive, installable Progressive Web App (PWA). Includes baseline ratings/reflections, up to three goals, weekly action plan, daily anchors, attention boundaries, weekly habit tracker, review, automatic saving, JSON export, and print/PDF.

## Run locally
From this folder run `python3 -m http.server 8000`, then open `http://localhost:8000`. A local server is required to test service-worker/offline installation.

## Publish
Upload all files in this folder to any static HTTPS host (GitHub Pages, Netlify, Cloudflare Pages, etc.). No build step, server, database, or account system is required. After deployment, open the HTTPS address on a phone and choose the browser's Add to Home Screen / Install option.

## Data & privacy
Entries are stored in browser localStorage on the current device/browser profile. No account, analytics, or backend is included. Clearing browser data can erase saved entries. Use Export my data for a JSON backup; the file contains personal information and should be stored carefully.

## Native app stores
This is publish-ready as a static PWA. App Store / Play Store native submissions require a wrapper/build and developer account submission process; they are not included in this web release.

## Customize
Edit `styles.css` for visual design, `index.html` for content, `app.js` for behavior, `manifest.webmanifest` for install metadata, `sw.js` for offline caching, and `icon.svg` for the app icon.
