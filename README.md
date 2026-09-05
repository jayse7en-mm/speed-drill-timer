# speed-drill-timer

A tiny single-file HTML interval timer for timed practice drills (built for 11+ maths speed rounds, but useful anywhere you want a repeating countdown with a per-item lap button).

## Usage

Open `Speed drill timer.html` in any modern browser (Chrome, Edge, Safari, Firefox) — no install, no build, no server. Works on Windows and Mac.

Browsers block audio until the page is interacted with, so **click Start once** at the beginning of a session to unlock sound. After that, keyboard shortcuts work fine.

## Features

- **Repeating countdown** — beeps and flashes the screen at the end of each interval, then automatically starts the next round. Drift-corrected so it stays on schedule over long sessions.
- **Interval control** — editable field with presets for 30 / 60 / 90 / 120 seconds (default 90).
- **Question complete button** — mark a question done early. Increments the counter and resets the countdown back to the full interval without waiting for the beep. Plays a soft blip for feedback.
- **Live stats** — questions completed and total elapsed time.
- **Browser tab title** shows the live countdown so you can keep the window in the background.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Start / pause |
| N | Mark question complete |
| R | Reset |

## Files

- `Speed drill timer.html` — the whole app. One file, no dependencies.
