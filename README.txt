7oda study - Android/PWA web package

Contents:
- index.html: complete app page
- style.css and script.js: original app styles and behavior
- manifest.webmanifest: installable app metadata
- service-worker.js: basic offline cache
- icons/: app icons

To install as an app, upload this folder to an HTTPS static host, open its URL in Chrome on Android, then use the browser menu > Install app / Add to Home screen.
For an Android APK, the hosted HTTPS URL can then be packaged using PWABuilder (Android package).
