# Servin' the Gains

A set-by-set training log with progression coaching. This folder is the whole app, ready for GitHub Pages.

## Put it online (about 5 minutes)
1. On github.com, create a new repository (for example `servin-the-gains`).
2. Click **Add file → Upload files**, drag in everything from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, and the `icons`, `g15` and `tour` folders; `RELEASE_NOTES.md` and `CHANGELOG.md` are optional), and commit. The `g15` folder holds 222 files; GitHub's uploader takes up to 100 at a time, so drag it in three batches if needed.
3. Open **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, and Save.
4. After about a minute your app is at `https://<your-username>.github.io/servin-the-gains/`.

## What a visitor sees
- The first visit opens a short swipe-through tour (`tour/`). **Start training** opens the app.
- After that, the link opens the app directly. Installed copies always open the app. Add `?app` to the link to skip the tour.

## Install it like an app
- **iPhone:** open the link in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open it in Chrome, then menu → **Install app**.

## Good to know
- Your workouts save on the device. They do not sync to the Claude version. Move them with Settings → Backup (export) and Restore.
- Each phone or browser keeps its own log.
- After the first visit it works offline. When you publish a new `index.html` the app updates itself the next time it is opened with a connection (close and reopen it once if you do not see the change).
- The 3D exercise guides (`g15/`) download as each exercise is opened, and the ones you have seen play offline.
- To update: replace `index.html`, `sw.js` and the `g15` and `tour` folders in the repository with the new copies and commit.
