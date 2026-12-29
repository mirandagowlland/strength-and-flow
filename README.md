# Strength & Flow

A personal, Pilates-informed strength training tracker. [Launch the app](https://mirandagowlland.github.io/strength-and-flow/).

## Training programme
Two full-body sessions per week, approximately 60 minutes each. Workout A (yellow): goblet squat, seated cable row, seated hamstring curl, neutral-grip dumbbell chest press, cable face pull, hammer curls, shoulder bridge, dead bug and side-lying clam. Workout B (blue): leg press, dumbbell step-ups, neutral-grip lat pulldown, neutral-grip dumbbell shoulder press, pec deck, band external rotation, single-leg glute bridge, Pilates toe taps and side-lying leg lifts. Both include warm-up and cool-down guidance.

## Features
- Home dashboard with weekly two-session target and lifetime session count.
- Colour-coded workout headers and completion indicators.
- One exercise at a time, previous/next controls and direct exercise selector with status.
- Suggested sets and reps, previous performance, weight/repetition entry, band and bodyweight logging.
- Add/remove sets, log or undo individual sets, skip exercises and select machine alternatives.
- Automatic 75-second rest timer with pause, resume, skip and +15 seconds.
- Optional difficulty rating (1–5) and free-text notes. Historical quality/comfort data is retained but not displayed as difficulty.
- Exercise library with setup and technique instructions, machine alternatives and on-demand photo references.
- Workout completion summary, session history, historical set editing and deletion.
- Exercise progress bars showing weight or repetitions and difficulty ratings.
- JSON backup export and restore.
- Installable progressive web app (PWA) with offline app shell.

## Photography
On-demand wger exercise catalogue integration attempts to match exercise names and filter photographic imagery, with credits and local caching. Coverage, licensing metadata mapping and live API compatibility have not been fully verified. External image search links remain available. First-time photo retrieval requires internet access.

## Install and update
Open the app in Chrome on Android and choose Install app or Add to Home screen. Desktop use is supported in a browser. Updates are deployed through GitHub Pages. Existing installed icons may take time to refresh.

## Data and privacy
Workout logs and unfinished sessions are stored in browser localStorage (sfLogs and sfDraft). No account, server-side workout database or cross-device sync. Export backups regularly, especially before clearing browser data or changing devices. The public repository contains application code, not local workout logs. External photo requests go to third-party services.

## Design
Typography: Lato (400, 700, 900), loaded from Google Fonts with a system sans-serif fallback when unavailable.
Dark Coffee #251605, Vanilla Custard #F2F3AE, Deep Sky Blue #30C5FF, Celadon #89CE94 and Pale Slate #B8B3BE. Yellow identifies A, blue identifies B, green indicates completed sets, dark coffee identifies rest timer; Celadon is used for the header and bottom navigation.

## Technical structure
- index.html: interface, workout definitions and application logic.
- manifest.json: installation metadata.
- sw.js: offline caching.
- icon.svg, favicon.svg and PNG icons: branding.

## Remaining work and testing
- Verify complete A/B sessions, interrupted sessions, navigation, timer background behaviour, history editing, backup/restore and offline operation on Android.
- Improve photo coverage/layout and warm-up/stretch visuals.
- Expand substitute-specific technique instructions.
- Remember timer duration and improve longitudinal progress charts.
- Consider personal bests, training calendar, carried-forward notes, session duration and quick weight controls after real-world use.

JavaScript syntax checks have been performed on recent changes; full end-to-end browser testing remains outstanding.
