# Daily Schedule

A single-page daily routine tracker. No build step, no dependencies.

## Publish on GitHub Pages
1. Create a new public repo, e.g. `daily-schedule`.
2. Upload every file in this folder (index.html, manifest.webmanifest, sw.js, icon.svg, icon-*.png) to the repo root.
3. Repo Settings > Pages > Build and deployment: Source "Deploy from a branch", Branch `main`, folder `/ (root)`. Save.
4. After a minute the site is live at `https://<your-username>.github.io/daily-schedule/`.

## Install on your phone
- iPhone: open the link in Safari > Share > Add to Home Screen.
- Android: open in Chrome > menu > Install app / Add to Home screen.

## Notes
- Progress is saved in that browser on that device. Use Export / Import to move it.
- After you push an update, the service worker fetches the new version on the next online visit.
