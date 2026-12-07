# v36.2: Analyze in tabs, block goals, PR crowns, a new colour theme and a new avatar

Everything since v30.13 (2026-11-20). The app is the same single page; replace `index.html` and `sw.js` in your repository to update.

## A new look
- **Each tab has its own colour,** like iPhone apps: Home graphite, Program orange, Analyze blue, History purple, Exercises teal, Settings grey. Light and dark mode both get it, and the app opens straight in the right colour.
- **Fixed colours for meaning.** Muscle volume (heat map, radar) is always blue and conditioning magenta; green, yellow and red always mean on target, a little off and far off; delete buttons are outlined in red with a trash icon. Workout types (push, pull, legs, core, conditioning…) have their own colour family, with striped colours for mixed days.
- **Inter font** everywhere, with numbers that line up.
- **New avatar head** on the body map: short black curls, a mustache and a red headband with the knot at the back. Shoe soles match the band.
- The App colour and Conditioning colour settings are gone (the theme sets them).

## Logging a workout
- **Pause** a workout from its header; the clock, pace and rest timer stand still, and logging a set resumes it.
- **"N of M sets"** in the header, counting down to "2 sets left" at the end, and a **Next set** button that scrolls to the next open set and opens the number pad on its weight.
- **All sets done:** ticking the last set asks Keep going or Finish workout. A saved workout now ends at its last set, not when you tap Finish.
- **A Finish workout button** at the bottom of the workout, and **footers that scroll with the page** so they can no longer float over content.
- **Gold PR crowns** on the set that earned the record, live as you tick: heaviest weight or best estimated 1RM, and most reps on bodyweight lifts.
- **Workout done screen** after saving: time, sets and volume, this session's radar and body map, and your records and goals hit.

## Analyze
- **Tabs:** Muscles · Split · Progress · Time · Conditioning · Body, pinned while you scroll and remembered.
- **Muscles:** radar and body map side by side on a phone (tap ⤢ to enlarge either), a bigger ring-style radar, a one-bar heat scale, how often each muscle is trained, which muscles are behind or ahead of plan, and a week-by-week trend for the selected muscle.
- **Split:** push : pull and upper : lower over time, movement patterns, rep zones and equipment mix, with percentages.
- **Progress:** strength trend per lift with a dashed trend line, block change, ready / stalled / watch over time, and PRs.
- **Time:** session length against your target with a rolling average, ranges 1M to All, adherence to the plan, when you train, where the time goes and rest overruns. One rule everywhere: within 5% of the target is on time, 5–15% off is yellow, more than 15% off (over or under) is red.
- **Conditioning:** minutes by kind, cardio pace trend and scores for repeated blocks.
- **Body:** 7-entry average line, rate of change, strength relative to bodyweight and recent entries.
- **Consistency:** a month calendar and 2–3 month grid coloured by workout type; a day with two different workouts is split in both colours.

## Goals
- **Block goals:** set an estimated-1RM or reps goal on a lift (up to three per routine) in Block settings, or from Home, Progress and the lift's Overview. Each goal shows where you stand, a projected date, whether you're on track, and the working set that keeps you on pace this week.
- **Projections follow the trend,** not your last session: the average of your last 4 sessions, a rate from the last 12 weeks that one off day barely moves, and gains that slow down the further ahead it looks. A dip (say a heavier set with fewer reps) gets a plain note instead of wrecking the date.

## Home, History and Exercises
- **Simpler Home:** a Goals card; Coaching and Block volume are off by default (turn them back on in Settings › Home).
- **History:** week headers, filter chips (routine, program, type, PRs only), PR and time-on-target badges, and only the last 10 workouts' months open.
- **Exercise sheet Overview:** status in plain words with the next step (ready to add load, stalled, watch, building), estimated 1RM, last PR, sessions a week, trend chart, PRs and rep zones. The Exercises list sorts by A–Z, most trained, recent or needs attention, with status badges.
- **Reports** (workout, routine, program and builder) show the radar and body map side by side.

## Easier to read and tap
- All text is at least 11 px, legends sit on one line, the radar key and heat scale line up, and small info buttons have a full-size tap area.

## Fixes
- Next set opened the pad on reps instead of weight.
- Discarding a workout from the bottom now lands at the top of the tab.
- Chart labels made by one helper were blank (Session time target and dates).
- Analyze › Muscles squashed the charts in Both mode.
- The Adherence chart's plan line never showed.

## Update notes
- Your log, programs and settings carry over unchanged. Settings saved for the removed colour options are ignored.
- The theme font loads from Google Fonts; offline before the first load the app uses the system font.
