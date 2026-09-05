# speed-drill-timer

Two tiny practice timers in one single-file HTML page. Built for 11+ maths preparation but useful anywhere.

## Usage

Open `Speed drill timer.html` in any modern browser (Chrome, Edge, Safari, Firefox) — no install, no build, no server. Works on Windows and Mac. Tabs at the top switch between the two timers.

Browsers block audio and speech until the page is interacted with, so **click Start once** at the beginning of a session to unlock sound. After that, everything works normally.

## Speed drill

A repeating interval timer for rapid-fire question practice.

- Beeps and flashes at the end of each interval, then automatically starts the next round (drift-corrected).
- Editable interval with presets for **30 / 60 / 90 / 120 seconds** (default 90).
- **Question complete** button (or **N** key) marks a question done ahead of the beep — increments the counter and restarts the countdown from full. Plays a soft blip for feedback.
- Live counters for questions completed and total elapsed time.

**Shortcuts:** Space start/pause · N question complete · R reset

## Exam timer

A single long-form countdown for full mock papers.

- Editable duration with presets for **30 / 45 / 60 / 90 / 120 minutes** (default 60). Does not auto-restart.
- **Spoken warnings** at 30, 5, and 1 minute remaining (browser speech synthesis).
- Final three-tone alert and screen flash at zero, plus a spoken "time is up, pens down".
- Start / Pause / Reset controls.

## Files

- `Speed drill timer.html` — the whole app. One file, no dependencies.
