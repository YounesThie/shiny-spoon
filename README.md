<p align="center">
  <img src="logo-1024.png" width="112" alt="Heavy Duty logo"/>
</p>

<h1 align="center">Heavy Duty</h1>

<p align="center">
  <strong>Train hard. Train brief. Train rarely.</strong><br>
  A gym tracker built for Mike Mentzer's Heavy Duty method: one all-out set, logged in seconds, progress you can see.
</p>

<p align="center">
  <a href="https://younesthie.github.io/shiny-spoon/"><strong>Open the app</strong></a> ·
  <a href="#install">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

## Why Heavy Duty?

- **Built for the method.** Working sets to failure, rest-pause, forced reps, pre-exhaust pairs and the 45 minute rule are part of the app, not an afterthought.
- **Private.** No account, no ads, no tracking. Your workouts never leave your device.
- **Works offline.** Once opened, it runs without internet, so it works in any gym basement.
- **Free.**

## Features

### Train
- Start a free session or any routine session in one tap
- Log how you feel before you start: sleep, stress, energy
- A live clock ring counts toward the 45 minute limit
- Log sets with weight, reps, RPE, set type (working, warm-up, rest-pause, forced reps) and failure
- See what you did last time and the target to beat it
- Log pre-exhaust pairs together, with the classic Heavy Duty pairs built in
- Rest timer with 10 second, 3 minute and 5 minute presets that keeps counting while you log
- Finish a session to save its length, and undo any delete

### Progress and records
- A chart of your best working set for every exercise
- Session-by-session history with up and down arrows
- Personal records by muscle group
- Stall warnings when an exercise hasn't improved in 3 weeks, with what to try next

### Routines
- Beginner, Intermediate and Ideal Routine programs
- Core protocols: tempo, warm-ups, rest, rest-pause and forced reps
- The pre-exhaust pair list

### Your data
- Add your own exercises
- Download a backup and restore it on any device

## Install

Heavy Duty is a Progressive Web App. Open **[younesthie.github.io/shiny-spoon](https://younesthie.github.io/shiny-spoon/)** and install it straight from the browser.

**iPhone (Safari):** open the app, tap Share, then *Add to Home Screen*.

**Android (Chrome):** open the app, tap the three-dot menu, then *Add to Home screen* or *Install app*.

> Your workouts live in your browser's storage on that device. Use **More → Download backup** before switching phones or clearing browser data.

## Tech

- Vanilla JavaScript, HTML and CSS. No frameworks, no build step.
- IndexedDB for your workouts, a service worker for offline use.
- Fonts (Bebas Neue, Barlow, JetBrains Mono) are bundled under the SIL Open Font License.

## License

MIT.
