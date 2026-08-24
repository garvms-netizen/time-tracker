# Time Management App

A day tracker that runs entirely in your browser. Log what you did between two
times, pick a category, and see the day against your targets.

**No account, no server, no network.** Everything you log is stored by your own
browser on your own device. This repository contains the program only — none of
your logged data is here, and none of it is ever sent anywhere.

## Put it on your phone

1. Create a new **public** repository on GitHub.
2. Upload every file from this folder into it (`index.html`, `manifest.webmanifest`,
   `sw.js` and the four `.png` icons) at the top level.
3. Repo **Settings** -> **Pages** -> under *Build and deployment*, set
   *Source* to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. Wait a minute, then open `https://YOUR-USERNAME.github.io/YOUR-REPO/` in Chrome
   on your phone.
5. Chrome will offer **Install** — or use the **Install the app** button on the
   More tab, or the browser menu's *Add to Home screen*.

It then opens full screen with its own icon, and works with no signal.

## Your data

Stored in this browser's local storage, under the address above. It stays there
until you clear the browser's site data.

- **More -> Data -> Back up** writes a small JSON file. *Send* opens the Android
  share sheet, so it can go straight into Google Drive.
- **Restore** takes that file back, on this phone or a new one.
- **Export CSV** gives one row per day and 24 hourly columns, for a spreadsheet.

Back up now and then. Clearing Chrome's browsing data erases the app's storage,
and a backup is the only way back.

## Privacy

Publishing this repository publishes the program, not your day. Anyone who opens
the page gets an empty app that fills up with their own data on their own device.
