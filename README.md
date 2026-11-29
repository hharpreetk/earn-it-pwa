# Earn It (PWA)

Your money-goals app as an installable web app. Your data never leaves your phone.

## Put it on GitHub Pages
1. On github.com create a new **public** repository (for example `earn-it`).
2. Upload ALL of these files to the top level of the repo (Add file > Upload files):
   index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png
3. Repo **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
4. After a minute your app is at `https://YOUR-USERNAME.github.io/earn-it/`.

## Install on your phone
- **iPhone (Safari):** open the link, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the link, tap the menu, then **Install app** (or Add to Home screen).

## Move your existing data over
Your data is stored in the browser where you used the app, so the new home-screen app starts empty.
1. In the OLD app: tap the gear, then **Copy backup**.
2. In the NEW app: tap the gear, paste into **Restore from backup**, tap **Restore**.

## Updating later
Replace the files in the repo. If the app doesn't refresh, change `VERSION` in sw.js (for example to `earnit-v2`).
