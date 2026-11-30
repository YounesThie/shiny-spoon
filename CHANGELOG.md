# Changelog

All notable changes to Heavy Duty. Newest first.

## v2.2 · Train smarter
*30 Nov 2026*

### New
- **Today card.** The Train screen now shows what's on for today: the next day of your plan with its exercises and a Start button, a rest day note, or "done for today". Below it, your week from Monday to Sunday and tiles for this week's sets, volume and new bests.
- **Session summary.** Finishing a session shows duration, working sets, volume, new bests and how it compares to the last time you did that day.
- **Share card.** Turn any finished session into a story-sized image and share or save it.
- **Edit a logged set.** Tap a set to change its weight, reps, type, RPE or failure, or delete it. Changes can be undone.
- **Rest timer starts by itself** after each set, using your plan's rest time (60 seconds after a warm-up). Turn it off in More, Settings.
- **Body tracking.** Progress has a new Body tab for weight, waist, shoulders, chest and arms, with a chart per measurement and your V-taper ratio (shoulders divided by waist).
- **Sets per muscle.** A Muscles tab counts this week's hard sets for every muscle group next to last week.
- **Drop sets and supersets** are new set types (DS and SS) and count as hard sets.
- **Share plans.** Send a plan as a link or a file. Opening the link or importing the file shows a preview before it's added.

### Changed
- Refined app icon: a loaded barbell with stepped plates, collars and depth.
- Volume shows a lowercase unit (5,2 t instead of 5,2 T).
- Backups now include body measurements.

## v2.1 · Your own plans
*29 Nov 2026*

### New
- **Custom plans.** The Routines tab is now Plans. Build your own plan with days, exercises, sets, reps, rest and notes, or start from a template: blank, the 3-Day V-Taper & Chest split, or a copy of any Mike Mentzer program.
- **Start any plan day in one tap.** The app suggests the next exercise, stays on it until its planned sets are done, and shows the target while you log ("Plan: 3 × 8-10 · rest 2-2.5 min").
- **Rest timer follows your plan.** It starts at the plan's rest time for the exercise you just did. New presets: 10 s, 1:30, 2:00, 3:00 and 5:00.
- **Time cap per plan.** Your plan's cap (for example 60 minutes) drives the session clock instead of the fixed 45.
- **Every term explained.** Under the set type buttons, a line says what the selected type means. "What do W, WU, RP, FR and RPE mean?" opens all terms right in the log sheet, and More has a full Training terms page.
- New exercises from a plan are added to your list automatically, with a sensible muscle group.
- Plans are included in backups.

### Fixed
- Error messages next to fields in a row (like weight, reps and RPE) covered the field. They now show below the row.

## v2.0 · Rebuilt
*29 Nov 2026*

Heavy Duty was rebuilt from the ground up. Your existing sessions, sets and exercises carry over automatically.

### New
- **New design.** Heavy Duty's black and red identity with glass controls: big Bebas Neue titles, solid cards, a floating tab bar that slims down while you scroll, and floating sheets.
- **Focus mode for workouts.** A live clock ring counts toward the 45 minute rule, sets are grouped by exercise, and a floating action bar keeps Log set, Pre-ex and Rest one tap away.
- **Beat last time.** Logging a set shows what you did last time and the target to beat it. A new best gets called out.
- **Start from a routine.** Every routine session has a Start button. Its exercises are offered first when you log sets.
- **Progress chart** for every exercise, showing your best working set session by session.
- **Smarter stall warnings.** Progress now counts more reps at the same weight, not just more weight.
- **Finish a session** to save how long it took.
- **Rest timer** keeps counting in the action bar when you close it, and vibrates when it's time to go.
- **Undo** after deleting a set, a session or an exercise.
- **Backup and restore** in More.
- **Welcome and feature tour** on first launch.
- **New app icon,** with proper icons for iPhone, Android and the browser tab.

### Fixed
- Delete buttons in the exercise list showed raw code instead of a button.
- Weights and sleep typed with a comma, like 82,5, were saved as 82.
- Sessions started shortly after midnight got yesterday's date.
- Names could run code, and a name with quotes broke deleting.
- Adding an exercise that already exists failed silently.
- Negative weights, 0 reps, RPE above 10 or 30 hours of sleep were accepted. Every field now has sensible limits and a clear message.
- Installed apps never updated. New versions now arrive the next time you open the app.
- The fonts needed internet. They're now part of the app, so it looks right offline.
- The app icons were missing.

## v1.0 · First release

- Sessions with readiness (sleep, stress, energy), set logging with set types, RPE and failure, pre-exhaust pairs, rest timer, progress history, personal records, overload warnings and Mike Mentzer's routines.
