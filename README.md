# Steady Reset — 7-week planner

A mobile-first vegetarian meal, workout and habit planner for 7 Dec 2026–24 Jan 2027. It is a static site: progress is stored in the browser's local storage and can be exported/imported as JSON.

## Fastest way to use on an iPhone

1. Open the hosted page in Safari (not a Private Browsing tab).
2. Tap Share → Add to Home Screen.
3. Turn on “Open as Web App” if Safari offers it, then tap Add.
4. Use the same Home Screen icon / Safari profile for future visits.
5. In the planner, use the download-backup control occasionally. Import a backup after changing devices or browsers.

## Host with GitHub Pages (recommended over opening the HTML file directly)

1. Create a new public GitHub repository, e.g. `steady-reset`.
2. Upload **all files in this folder** to the repository root (`index.html`, `manifest.webmanifest`, `sw.js`, both PNG icons and this README).
3. In the repository, open Settings → Pages.
4. Under “Build and deployment”, choose “Deploy from a branch”, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site and open the URL it gives you in Safari. The URL is usually `https://YOUR-USERNAME.github.io/steady-reset/`.
6. Add that page to your iPhone Home Screen using Safari's Share menu.

## What is retained?

- GitHub Pages is hosting only; it does **not** store your personal progress.
- The planner stores progress in Safari on that iPhone for that site address. Returning to the same URL in the same Safari profile should retain it.
- Local storage does not automatically sync to another phone/computer. Use Export backup / Import backup to move your data manually.
- Clearing Safari website data, switching browser profiles, using Private Browsing, or changing the GitHub Pages URL may make previous data unavailable. Export backups regularly.
- For automatic multi-device cloud sync, a separate backend and sign-in (for example, Supabase or Firebase) would be needed; this version intentionally has no account or external tracking.

## Medical note

Supplement brand names are examples for discussion with a clinician, not dosing instructions. See the in-page links to NICE/NHS/NIH and manufacturer product information. Use the actual lab values and clinician's advice to select dose and duration.
