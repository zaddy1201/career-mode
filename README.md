# Career Mode

A football career RPG (academy to legend). One self-contained HTML game wrapped as a desktop app with Electron, and also installable as a PWA.

## Run it
    npm install
    npm start

## Build an installer
Run on the OS you are targeting (Windows installers are best built on Windows).

    npm run dist:win     # NSIS installer and a portable .exe in dist/
    npm run dist:mac     # .dmg (build on a Mac)
    npm run dist:linux   # .AppImage

## Install as a web app (PWA)
Host the `app/` folder on any HTTPS site (GitHub Pages, Netlify, Vercel) or run `npm run serve` for a local test.
Open it in Chrome or Edge and use Install app. The service worker caches the game for offline play.
On Android, Chrome's Add to Home screen installs it like an app.

## Where your career is saved
Saves are in the app's local storage (autosave after each action). They stay on that device and are not shared between the desktop app and the browser version.
Use Export JSON in the Career dossier card to keep a copy of your stats.

## Project layout
- `main.js` Electron window
- `app/index.html` the whole game (HTML, CSS and JavaScript)
- `app/manifest.webmanifest`, `app/sw.js` PWA files
- `build/` icons

## GitHub
- Pushing to `main` deploys the web version to GitHub Pages (Settings, Pages, Source: GitHub Actions).
- Pushing a tag like `v1.0.0` builds the Windows, macOS and Linux apps and attaches them to a GitHub Release.
- You can also run either workflow by hand from the Actions tab.
