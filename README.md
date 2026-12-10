# RCG Account Tracker

A small web app for tracking client accounts: status, next step, timeline, decisions, documents sent and open questions.

The app is plain HTML, CSS and JavaScript. It runs on GitHub Pages and can be installed as a desktop app from Microsoft Edge.

## Where the data lives

**No client data is stored in this repository or on GitHub.** All account information is saved to a data file (`RCG Accounts Data.json`) in the user's work OneDrive folder. The app reads and writes that file directly on the user's PC.

Do not commit `.json` data files to this repo. The `.gitignore` blocks them.

## Setup

1. Create a new **private** repository named `rcg-account-tracker`.
2. Upload these files: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, `.gitignore`, and the `icons` and `assets` folders.
3. Go to **Settings > Pages**. Under **Source**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute or two, the site is live at `https://<your-github-username>.github.io/rcg-account-tracker/`.

Note: GitHub Pages from a private repository requires a paid GitHub plan (Pro, Team or Enterprise). The published site itself is reachable by anyone with the link, but it holds no data.

## Install as a desktop app

1. Open the site in **Microsoft Edge**.
2. Click the **App available** icon in the address bar (or **... > Apps > Install this site as an app**).
3. Pin it to the taskbar. It opens in its own window.

## First use

1. Open the app and click **Open data file**.
2. Pick `RCG Accounts Data.json` in your OneDrive folder and click **Allow** when Edge asks.
3. The dot in the top bar turns green when it's saving.

If you don't have a data file yet, click **New data file** and save one in your OneDrive folder.

## Updating the app

Edit `index.html` and commit. The installed app picks up the new version the next time it opens. Bump `CACHE` in `sw.js` (for example `rcg-tracker-v2`) when you change the icons or manifest.

## Browser support

Microsoft Edge or Google Chrome on Windows. Firefox and Safari can't save to the data file.
