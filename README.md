# Apex Stackline — installable PWA

This folder turns the app into a real installable Android app (a Progressive
Web App) with an icon, a splash/theme color, and offline support.

## Important: your data storage changed

Inside Claude.ai, the app saved to Claude's built-in artifact storage. That
API doesn't exist outside Claude.ai, so this version saves to your browser's
**localStorage** instead. That means:

- Your data lives on **one device, in one browser** — it won't sync between
  your phone and a laptop, and won't carry over from what you had in Claude.
- Clearing your browser's site data/cache for this app will erase it.
- If you want cross-device sync later, that needs a real backend (e.g.
  Firebase, Supabase) — say the word and I can wire that in.

## Why you need to host it (can't just open the file)

Android/Chrome will only offer "Add to Home screen → Install" for a page
served over **HTTPS** with a valid manifest + service worker. Opening
`index.html` directly from your file system won't trigger the install
prompt. You need to put these files on a real HTTPS host. Two free, easy
options:

### Option A — Netlify (fastest, no account needed to try)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You'll get a live HTTPS URL in seconds (e.g. `random-name.netlify.app`).

### Option B — GitHub Pages
1. Create a new GitHub repo and upload all the files in this folder
   (`index.html`, `manifest.json`, `sw.js`, the 4 icon PNGs).
2. Repo Settings → Pages → set source to the `main` branch, root folder.
3. GitHub gives you a URL like `https://yourname.github.io/reponame/`.

Either way, keep all files in the same folder — the manifest, service
worker, and icons are referenced with relative paths.

## Installing on Android

1. Open the hosted URL in **Chrome** on your Android phone.
2. Tap the **⋮** menu → **Install app** (or you may see an automatic
   "Add Apex Stackline to Home screen" banner — tap it).
3. It installs like a native app: home screen icon, its own window (no
   browser address bar), and works offline after the first load.

## Files in this folder
- `index.html` — the app itself
- `manifest.json` — tells Android the app name, icon, and colors
- `sw.js` — service worker; caches the app shell for offline use
- `icon-192.png` / `icon-512.png` — home screen + app-list icons
- `icon-maskable-192.png` / `icon-maskable-512.png` — versions with extra
  padding so Android can safely crop them to a circle/squircle
