# My Gym Coach

A personal workout app for working towards a first pull-up. It's used one-handed on a phone, mid-workout, added to the home screen.

## Layout

A static site with no build step and no dependencies to install. Plain `<script>` tags (not modules) load in order and share top-level names, so keep that order: three.js, `figure3d.js`, `exercises.js`, `app.js`.

- **`index.html`**: the page shell: meta tags, the `#app` container and the script tags. The local CSS and JS links carry `?v=<date>` so phones fetch fresh copies: whenever you change `styles.css` or a `.js` file, set every `?v=` on those four links to today's date (add `-2`, `-3` for more releases that day).
- **`styles.css`**: theme tokens on `:root`, with the dark theme repeated under `prefers-color-scheme` and `[data-theme="dark"]`. Change both dark blocks together.
- **`figure3d.js`**: `View3D`, the three.js (r128, loaded from cdnjs) figure. Each animation in `E` has camera settings, keyframe poses (limbs solved with 2-bone IK) and a `muscles` map that colours body parts with `--m1` (primary) or `--m2` (secondary).
- **`exercises.js`**: `STEPS`, the workout in order. Each exercise has a name, the animation key `anim`, reps (`big` + `unit`), `sets`, `rest` seconds, the muscle key labels `mpl`/`msl`, `tips` (how to do it) and `mistakes` (`[mistake, fix]` pairs). The tips sheet renders both lists, so every exercise needs both. Keep `mpl`/`msl` in step with the animation's `muscles` map (`msl` is optional, for when nothing is coloured `m2`), and keep one tip or mistake per line.
- **`app.js`**: state and rendering. `S` is today's session, saved to localStorage under `pullup-coach-v1`; session history lives under `pullup-coach-history`, hang practice days under `pullup-coach-hangs`, the avatar under `pullup-coach-avatar`. `render()` rebuilds the whole screen as an HTML string on every change: welcome, workout, finished or hang practice.
- **`manifest.webmanifest`** and the PNG icons: the home-screen app.

## Workout screen

- **The exercise card** is two short rows: the name with the info button, then big reps on the left and the "Set 2/3" chip on the right. Nothing else: form notes ("3–5 sec down", "clean reps") belong in the tips, and `unit` stays a word or two ("reps", "hold", "each way"). Keeping the card short is what leaves room for a big Done button.
- **Every set** uses the same layout (`.focus`): the card is only as tall as its content, a tall Done button sits below it, and the demo takes the remaining height (at least 100px). While resting, a big rest ring sits inside the card with just +15 s and Skip below it; the set chip is hidden.
- **Set 1** (`.first`) also shows the muscle key at the bottom of the demo.
- **Done** logs the set and starts the rest timer.
- **Timed holds** (`timed:true`, the dead hang): the button reads Start first. Start gives a 5 s get-ready with "3, 2, 1, hang", then the big reps show the time held and the voice calls out every 10 seconds ("10 seconds", "20 seconds"…). Done, tapped on letting go, logs the set as usual. The `hold` object lives in memory only.
- **Voice:** `say()` speaks via speechSynthesis: what's next when a rest ends (`nextLine()`: the name and reps for a new exercise, nothing for later sets of the same one, so music isn't interrupted), and a line at the finish. 10 seconds before a rest ends there are two beeps (`beep(2)`); the rest ending gets three. `spoken()` turns `big`/`unit` into speakable text, so check it when adding new rep formats. iOS needs `unlockAudio()` (called on taps) to prime speech.

## Hang practice

A second home-screen button runs easy grip hangs on their own, any day: `HANG` sets 10 rounds of 10 s hanging and 20 s resting, after an 8 s get-ready. The `hang` object holds the running session in memory only (not saved), and the voice counts down "3, 2, 1" into each hang. A small pause button sits top right; paused, the screen offers Resume and End. Finishing, or ending after `HANG_MIN` rounds, logs the day in `hangs`. The calendar marks those days with a dot, separate from workout days, and they don't count towards the week.

## Design rules

The owner has set these. Keep to them unless asked otherwise.
- **Colour:** black and white only, via `--accent` (black in light mode, white in dark). The only colours are the muscle highlights (`--m1`, `--m2`), the confetti that reuses them, and the resistance band (`--band`).
- **Separation:** no borders on cards, chips, pills or icon buttons. Separate things by fill colour (`--surface` on `--bg`). Buttons need `border:0`, or the browser default border shows.
- **Labels:** no small decorative labels; the owner doesn't read them. Prefer short forms like "3/9" and "Set 2/3".
- **Counts:** build "n/total" with `frac()` so screen readers hear "n of total", and build set chips with `chip()`.
- **Layout:** design for a phone in portrait, including short screens (568px tall). Check light and dark mode. Every screen fits the window and the page itself never scrolls (`overflow:hidden` on `html,body`, plus a scroll-to-top on resize, because turning an iPhone sideways and back can leave it scrolled down). Anything that needs scrolling scrolls inside its own box, like the calendar and the tips sheet.

## Checking changes

There are no tests. Serve the folder and screenshot it with Playwright:

```sh
python3 -m http.server 8765   # then open http://localhost:8765/index.html
```

In cloud sessions, cdnjs is blocked, so the 3D demo shows a "needs a connection" message instead of the figure. That's fine for layout checks.

## Git

Work on a branch, not `main`. Commit messages are a short imperative summary ("Show the set number as a chip above the reps"), with a body when the reason isn't obvious.
