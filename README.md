# Planet Simulator: home-screen app

This folder is the whole game, set up to install on an iPhone (or Android) home screen like a real app. It gets its own icon, opens full screen, works offline once it has loaded, and autosaves your planet so you can close it and pick up later.

## 1. Put it online (free)

The folder just needs to be served over HTTPS from any static host. Two easy options:

**GitHub Pages**
1. Create a new public repository, for example `planet-sim`.
2. Upload everything in this folder (keep the `icons` and `fonts` folders) to the root of the repo.
3. Go to Settings → Pages, set the source to "Deploy from a branch", and pick `main` and `/ (root)`.
4. After a minute your game is at `https://YOUR-USERNAME.github.io/planet-sim/`.

**Netlify or Cloudflare Pages**
Sign up for a free account, create a new site, and drag this whole folder onto the upload area. You get a URL right away.

## 2. Install it on your iPhone

1. Open the URL in **Safari** (not Chrome; on iPhone only Safari can add web apps to the home screen).
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Launch it from the new Planets icon. It opens full screen with no browser bars.

Open it once while online so it can cache itself. After that it works in airplane mode.

## Good to know

- **Saves live on the phone.** Your current planet, past planets and achievements are stored on that device. Deleting the app's icon from the home screen also deletes its saves.
- **Sound:** tap Sound in the game. If you hear nothing, check that the phone's silent switch is off.
- **Updating:** if you change `index.html` and upload it again, also change `VERSION` at the top of `sw.js` (for example to `planets-v2`). The app picks up the new version the next time you open it, or the time after that.
- **Files:** `index.html` is the game, `manifest.webmanifest` and `icons/` give it its app name and icon, `sw.js` makes it work offline, and `fonts/` holds the two typefaces so nothing loads from the internet.
