# Underway: iPhone app plan

For when the Mac is available. The web version keeps working until then, and its data moves over with a backup file.

## Approach

Wrap the existing web app in a native shell with **Capacitor**. Most of the code stays the same. The native layer adds what a web app can't do:

| Feature | Web version now | iPhone app |
|---|---|---|
| Steps, exercise minutes, calories, distance, stairs | Shortcut + Paste | Read from Apple Health automatically when the app opens |
| Hikes (AllTrails, Apple Watch) | Tap "Hike" and type it in | Imported as workouts: time, distance, calories, and elevation/route if AllTrails saves them |
| Duplicate workouts (Watch + AllTrails recording the same hike) | n/a | Merge workouts that overlap in time |
| Pill reminder | Health app → Medications, or an alarm | Daily notification at a set time, with "Taken" right in the notification |
| Weight | Typed in | Also read from Apple Health if a smart scale saves there (optional) |
| Data | Stored in Safari, on the phone | Stored in the app, on the phone. Restore a web backup on first launch |

## What's needed on the Mac

1. **Xcode** from the Mac App Store, about 10 GB, so start the download early.
2. Sign in to Xcode with the Apple ID on the developer account (Xcode → Settings → Accounts).
3. **Node.js** (nodejs.org, LTS version).
4. The project folder, copied from this computer, or pulled from GitHub if it's published there.

Claude does the rest from a Claude Code session on the Mac: sets up Capacitor, adds Apple Health and notifications, builds it, and installs it on your iPhone. You'll approve the Health permissions on the phone.

## Build steps (for Claude)

1. `npm init`, then add `@capacitor/core`, `@capacitor/cli`, `@capacitor/ios`, `@capacitor/local-notifications`, plus a HealthKit plugin. Check what's current and maintained at build time.
2. Move `index.html`, the icons and the manifest into `www/`. Turn off the service worker inside the native shell.
3. Add the HealthKit capability and the `NSHealthShareUsageDescription` text in Xcode. Read-only access: steps, active energy, exercise time, walking/running distance, flights climbed, workouts (with routes), body mass.
4. Replace `doPaste()`/`handleSync()` with a native fetch for the viewed date. Pull today plus any missed days since the last sync. Keep the paste path as a fallback.
5. Workouts become `acts` with `src: 'health'`, plus `dist`, `min`, `kcal`, `elev`. Dedupe by time overlap. Prompt for a trail name on new hikes.
6. Schedule a daily local notification for the pill, and skip placebo days using `pillInfo()`.
7. First launch: offer "Restore a backup from the web version".
8. Install on the phone directly from Xcode first, then TestFlight if a home-screen build that lasts longer is wanted.
