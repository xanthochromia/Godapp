# Godot Design Map

Touch-first, offline architecture planner for sketching a Godot game's node graph.
No server, no accounts — everything lives in your browser (localStorage) and the PWA cache.

## Files
- `index.html` — the entire app (inline CSS/JS, vanilla + SVG)
- `manifest.webmanifest`, `sw.js`, `icon*.png`, `icon.svg` — PWA install + offline

## Host it on GitHub Pages (5 minutes)
1. Create a repo (any visibility) and upload **all files from this folder to the repo root**
   (or into a `/docs` folder — then set Pages source to `main` branch, `/docs` folder).
2. Repo → Settings → Pages → "Deploy from a branch" → pick branch + root → Save.
3. Wait ~1 min for `https://<user>.github.io/<repo>/` to go live.
4. On your Android phone, open that URL in **Chrome**.
5. Install: the app shows a **⬇ Install** button in its toolbar, or use Chrome's
   menu ⋮ → "Install app" / "Add to Home screen".
6. Launch it from the home-screen icon — it runs standalone and fully offline
   (the first load must be online so the service worker can cache the files).

Updating later: push a new `index.html`; bump `CACHE` in `sw.js` (e.g. `gdm-v2`)
so phones pick up the new version, then reload the installed app once.

## Notes
- Works on `file://` too as a plain page (no install/offline without a host).
- Transfer graphs between devices with Export/Import JSON — no sync by design.