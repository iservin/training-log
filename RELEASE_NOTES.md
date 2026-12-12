# v37.3: 3D exercise guides and a swipe-through tour

Everything since v36.2 (2026-12-06). The bundle now has two folders next to the page: `g15/` (the exercise guides) and `tour/` (the start page). Upload the whole folder.

## 3D exercise guides
- **The About tab shows an animated 3D guide** for 379 exercises (74 movements), in place of the 2D drawing. The phase name under the guide follows the motion.
- **Tap the guide to pause or play.** With Reduce Motion on, you see a still with the phases listed.
- **The exercise picker shows a small still** next to each exercise that has a guide.
- **Guides start loading as soon as you open an exercise** and play 1.15× faster than before.
- **When a workout is open, its guides download in the background.** Any guide you have seen once plays offline.
- **Every guide uses the same scale** in a square tile; the bigger barbell lifts shrink to fit. The files are 28% smaller than the first version.
- Exercises without a 3D guide keep the 2D drawing.

## A tour as the start page
- **A first visit opens a short swipe-through tour:** eight screens from a sample log, each with a plain-words caption and a note for experienced lifters. It ends with the avatar doing a one-arm push-up.
- **Swipe, or use Back and Next.** Skip or Start training opens the app.
- **The tour shows only once.** It is also skipped when the app is installed on the home screen or when this browser already has a log. Add `?app` to the address to go straight to the app.

## A shorter first run
- **The welcome is two screens:** choose units, then a program. Sex and bodyweight are set in Settings when you want them.
- **The tour of the app's screens has three stops** instead of six.
- **The first-workout tip is two lines.**

## Fixes
- **"1 set" instead of "1 sets"** in History, the live workout, and the Strong import screens.

## Updating your repository
- Upload everything: `index.html`, `sw.js`, `manifest.webmanifest`, and the `g15/`, `tour/` and `icons/` folders.
- The service worker now clears only its own caches. The guide cache the app keeps for offline use stays.
