# Match & Play Adventure 🎈

A color- and size-matching balloon game for toddlers, starring a girl and her Cavalier King Charles Spaniel. Built as a single lightweight, offline-capable web app — no build step, no dependencies.

## Files

- `index.html` — the entire game (HTML/CSS/JS, artwork embedded inline)
- `manifest.json` — Web App Manifest, so it can install as a standalone app
- `icon-192.png`, `icon-512.png` — app icons (Android/Chrome)
- `apple-touch-icon.png` — app icon (iOS/Safari)

## Put it on GitHub

1. Create a new repository on GitHub (e.g. `match-and-play`).
2. Upload these files to the repo (drag-and-drop on github.com works, or via `git`):
   ```bash
   git init
   git add .
   git commit -m "Match & Play Adventure"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

## Turn on GitHub Pages (free hosting)

1. In the repo, go to **Settings → Pages**.
2. Under "Build and deployment", set **Source** to "Deploy from a branch".
3. Choose the `main` branch and `/ (root)` folder, then **Save**.
4. After a minute, your game will be live at:
   `https://<your-username>.github.io/<repo-name>/`

## Install it as an app on your phone

Once it's live on that URL (PWA installs need a real hosted URL, not a downloaded file):

**Android (Chrome):**
1. Open the URL in Chrome.
2. Tap the **⋮** menu → **Add to Home screen** (or you may see an automatic "Install app" prompt).
3. It opens full-screen with its own icon, no browser bar.

**iPhone (Safari):**
1. Open the URL in Safari.
2. Tap the **Share** icon → **Add to Home Screen**.

## Editing later

It's all in `index.html` — open it in any text editor. The girl/dog artwork is embedded as base64 image data near the top of the `<body>`, and the game logic is plain JavaScript at the bottom.
