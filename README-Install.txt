OFFLINE FACTORY AUDIT MANAGER — PWA PACKAGE

This package must be hosted on an HTTPS website before installation.
Opening index.html directly from the Files app will NOT enable PWA installation
or the service worker.

FILES
- index.html: audit application
- manifest.webmanifest: installable app metadata
- sw.js: offline application cache
- icons/: app icons

QUICK DEPLOYMENT (GitHub Pages)
1. Sign in to GitHub and create a new public repository, e.g. factory-audit-app.
2. Upload all files and folders in this package to the repository root.
3. In repository Settings -> Pages, choose Deploy from a branch.
4. Select the main branch and root folder, then Save.
5. Wait for GitHub Pages to publish the HTTPS website.
6. Open the published URL in Chrome on Android.
7. In Chrome menu, choose "Install app" or "Add to Home screen".
8. Launch the installed Factory Audit app from its home-screen icon.
9. Open it once while online so the app shell is cached. Then test offline.

IMPORTANT DATA NOTES
- Audit records are stored on the same device and same browser/app installation.
- Do not clear Chrome/site storage or uninstall the PWA unless you have exported a JSON backup.
- Export JSON backups regularly and keep them somewhere separate.
- Existing data saved under the old file:// context will not automatically migrate into the
  HTTPS-installed PWA. Use the old version's JSON Backup export, then import that JSON
  into the installed PWA.
