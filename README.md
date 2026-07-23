# The Plant Journal — installable app package

This folder is a complete, installable web app (PWA). Once hosted online,
you can install it to your Android phone's home screen and it will behave
like a real app — its own icon, full-screen, and works offline for anything
you've saved (records, attached/camera photos).

## What's inside
- `index.html` — the app itself
- `manifest.json` — tells the phone how to install it (name, icon, colors)
- `service-worker.js` — caches the app so it opens without internet
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — app icons

## Step 1 — Host it (pick one, all free)
The app needs to be served over **https** for install/offline features to work
(opening the file directly with `file://` won't enable those).

**Easiest — GitHub Pages:**
1. Create a new GitHub repository.
2. Upload all files in this folder to it.
3. Go to Settings → Pages → set source to your main branch → Save.
4. GitHub gives you a URL like `https://yourname.github.io/repo-name/`.

**Also easy — Netlify Drop:**
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You get an instant live URL — no account required for a quick test link.

## Step 2 — Install on your Android phone
1. Open your hosted URL in **Chrome** on your phone.
2. Tap the **⋮** menu → **Add to Home screen** (or you'll see an automatic
   "Install app" banner/button).
3. Confirm. The Plant Journal now appears as a normal app icon.

Opening it from that icon runs it full-screen, offline-capable, with your
own local data — separate from the browser tab.

## Step 3 (optional) — Turn it into a real installable APK
If you want an actual `.apk` file (to sideload or publish to the Play Store):
1. Go to https://www.pwabuilder.com
2. Paste your hosted URL (from Step 1) and click "Start."
3. Choose **Android**, then download the generated package.
No coding or Android Studio required for this path.

## Notes
- Data (your specimen records and any attached/camera photos) is stored
  **on-device only**, in the browser's local storage. It does not sync
  between devices and isn't backed up anywhere automatically — so avoid
  clearing your browser's site data for this app, and consider periodically
  exporting/backing up if you add a lot of entries.
- The "Research & autofill" button and any 🌐-linked reference photos still
  require an internet connection, since they call out to search the web.
  Your own attached/camera photos and saved fields work fully offline.
