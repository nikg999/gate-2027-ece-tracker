# GATE 2027 ECE Tracker

## Run locally on Windows
1. Extract the ZIP.
2. Open the folder in File Explorer.
3. Double-click `index.html` to use it on the PC. Progress is stored in that browser.

## Install on Android as an app (recommended)
A Progressive Web App needs an HTTPS address to install and use its offline cache. Easiest free route:
1. Create/sign in to GitHub.
2. Create a new **public** repository, e.g. `gate-2027-ece-tracker`.
3. Upload the four files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` (upload the files themselves, not the ZIP).
4. In repository **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Open the published HTTPS URL in Chrome on Android.
6. Chrome menu ⋮ → **Install app** (or **Add to Home screen**) → Install.

## Data and backup
- Progress is stored locally in the browser on each device; it does not automatically sync between PC and phone.
- Use **Backup & settings → Download backup** on one device, then import that JSON backup on the other device to transfer progress.
- Export backups regularly. Clearing Chrome site data can erase local progress.
- After the first successful load, the app can work offline. Reopen it at least once online after updating the hosted files.

This is an independent personal tracker, not an official GATE app. Cross-check the official GATE 2027 EC syllabus at https://gate2027.iitm.ac.in/exam_papers_and_syllabus.
