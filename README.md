# AB Buy & Sell iPhone Web App (PWA)

This is the iPhone-only installation route. It is a web app that can be added to the iPhone Home Screen from Safari. It is not an App Store IPA.

## Files
- `index.html`: responsive business manager
- `manifest.json`: installable web app metadata
- `sw.js`: offline app shell cache
- `icon-192.png`, `icon-512.png`: app icons

## Features
Inventory, stock counts, sales recording with automatic stock deduction, expenses, customers, dashboard, CSV export, JSON backup and restore.

## Publish from an iPhone
The app must be hosted at an HTTPS website for service worker/offline support and the Home Screen app experience.

One route is GitHub Pages:
1. In Safari, sign in or create a GitHub account at https://github.com.
2. Create a new public repository named `ab-buy-sell-app`.
3. Use **Add file → Upload files** and upload all files from this folder (not the ZIP itself).
4. Commit the files.
5. Open repository **Settings → Pages**.
6. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your URL will look like `https://YOUR-USERNAME.github.io/ab-buy-sell-app/`.

GitHub's mobile interface may vary. If uploading multiple files from iPhone is awkward, use GitHub's browser desktop mode or a hosted code workspace.

## Add to iPhone Home Screen
1. Open the published HTTPS URL in Safari (not an in-app browser).
2. Tap Share.
3. Choose **Add to Home Screen**.
4. Enable **Open as Web App** if shown.
5. Tap Add.

Apple's instructions: https://support.apple.com/guide/iphone/turn-a-website-into-an-app-in-safari-iphea86e5236/ios

## Important data warning
Records are saved in browser localStorage on this iPhone. This is not cloud synchronization. Export JSON backups regularly and keep them somewhere safe. Clearing Safari website data may remove records. Do not use this as your only accounting record until you have tested backups and restore.

For customer privacy, secure the iPhone with a passcode and avoid storing unnecessary sensitive information.
