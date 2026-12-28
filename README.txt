BAND SYNC PWA — iPhone MASTER

FILES
- index.html: app interface
- manifest.webmanifest: PWA metadata
- sw.js: offline service worker
- icon-192.png / icon-512.png: app icons

PUBLISH
Upload all five files to the ROOT of an HTTPS static website (for example, a GitHub Pages site).
Do not rename the files or put them in different folders.

INSTALL ON IPHONE
1. Open the published HTTPS address in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. If shown, enable Open as Web App.
5. Tap Add.

IMPORTANT
- This is a PWA prototype, not a native iOS app.
- HTTPS hosting is required for installation and service worker/offline behavior.
- The app stores songs in browser localStorage on this iPhone.
- Loopy Pro/Ableton Link, remote VIEWER synchronization, server accounts, and voice recording are not implemented yet.
