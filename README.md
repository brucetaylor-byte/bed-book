# Bed Book: GitHub Pages setup

Files in this folder: index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png

## Publish it
1. On GitHub, create a new **public** repository (for example `bed-book`).
2. Click **Add file, Upload files**, drag in all five files (not the zip), and commit.
3. Go to **Settings, Pages**. Under Build and deployment choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
4. After a minute or two the page is live at `https://YOUR-USERNAME.github.io/bed-book/`.

## Install on Anna's Samsung
Open the link in Chrome, tap the three dots, then **Install app** (or **Add to Home screen**). Open it once with signal so it can save itself for offline use.

## Updating later
Upload the changed files over the old ones. The app loads the newest version when there is signal.

## Notes
- Address lookup uses OpenStreetMap Nominatim, then Open-Meteo place search. Climate and forecast use Open-Meteo. Both are free with no key, and both need a signal.
- Anna's records live in her phone's browser. Backup is in Settings.
- Do not change the repository name after sharing the link, or the link breaks.
