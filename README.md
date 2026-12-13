# Gym Log

A personal strength training log for your phone. Start a push, pull or legs session, see what you lifted last time for each exercise, and time your rest between sets. It's an installable web app with a frosted "liquid glass" design, it works offline, and it needs no account or server.

## Features

- **Push / Pull / Legs sessions**, each with its own accent colour (orange, blue and green)
- **Last time at a glance:** when you start a session, every exercise you've done before for that workout type is listed with its most recent date and sets, so you know what to aim for
- **One exercise at a time:** tapping an exercise opens a focused page showing only that exercise's last results, your sets so far, and the weight and reps inputs
- **Session timer** that starts with the workout, plus a **rest timer** that starts on your first set and restarts every time you add another
- **Bodyweight exercises:** leave the weight blank and only reps are recorded
- **kg / lb switching** that converts all of your past entries (weights are stored in kg internally, so switching back and forth never loses accuracy)
- **Light, dark or system** appearance
- **History** of past workouts, with full set details when you tap one
- **Backup:** export your data to a JSON file and import it back at any time
- **Installable and offline:** add it to your home screen and use it without a connection

## Using the app

1. Tap **Push**, **Pull** or **Legs** on the home screen to start a session.
2. Pick a previous exercise to start it, or type a new one.
3. Enter weight and reps and tap **Add set**. The boxes are pre-filled from your last set.
4. Tap **Finish exercise** to return to the session page, then move on to the next exercise.
5. Tap **Finish** when you're done to save the workout to your history.

Open the **☰ menu** (top right) to change units, appearance, or to export and import your data.

## Hosting on GitHub Pages

1. Create a public repository and upload all five files in this project to the top level (not inside a folder).
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. After a minute or two the app will be live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Installing on your phone

- **Android (Chrome):** open the link, then use the ⋮ menu and choose **Install app** or **Add to Home screen**.
- **iPhone (Safari):** open the link, tap Share, then **Add to Home Screen**.

## Updating

Upload the changed file(s) to the repo with the same filenames (**Add file → Upload files**) and commit. GitHub Pages rebuilds automatically. Close and reopen the app to pick up the new version. Your logged workouts are not affected.

## Your data

Everything is stored locally in your browser on your device. Nothing is sent anywhere, and there is no sync between devices. Clearing the site's data, or removing the app in some browsers, can erase it, so use **Export** in the ☰ menu now and then to keep a backup.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (layout, styling and logic) |
| `manifest.json` | Lets the app be installed, with its name, icons and colours |
| `sw.js` | Service worker that caches the app for offline use |
| `icon-192.png`, `icon-512.png` | App icons |

## Tech

Plain HTML, CSS and JavaScript in a single file, with no frameworks, build step or dependencies.
