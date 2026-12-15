# 🦥 Score Board

A lightweight, single-file board game score keeper. Built as one `index.html` with no dependencies, no build step, and no backend — open it in a browser and start scoring.

**Live app:** https://eeedaam.github.io/Scoreboard/

## Features

- **Player setup** — add up to 20 players, pick the first player and turn direction (down/up the list).
- **Fast score entry** — the active player is shown large at the top; type a score and press Enter (or Go on mobile) to advance to the next player automatically.
- **Quick scores** — +1 / +5 / +10 / -1 buttons apply instantly to the active player without opening the keyboard.
- **Tap-to-correct** — tap any player in the list to edit their most recent score; Enter overwrites it.
- **Live totals** — the table updates after every entry, highlights the active player, and crowns the leader(s), including ties.
- **Undo / redo** — every entry, quick tap, and correction is reversible, one action at a time (capped at 200).
- **Turn timer** — optional timer with a default of 1:00, editable before start, +10s/+30s quick buttons, pause/continue/end, and a prominent red at-time state with an emoji burst at 0:00.
- **End screen** — final rankings with tie detection, plus a back button in case End Game was a mis-tap.
- **Auto-save** — the game is stored in the browser's local storage and survives refreshes or accidental closure.

## Using it on a phone

1. Open the live URL in Safari (iOS) or Chrome (Android).
2. Use **Share → Add to Home Screen** (iOS) or **⋮ → Add to Home screen** (Android).
3. It opens full screen like a native app; scores are kept per device.

## Limits

| Item | Limit |
| --- | --- |
| Players | 2 – 20 |
| Score range | -1,000,000 to 1,000,000 |
| Decimals | 2 places max |
| Player names | English letters and spaces, max 20 characters |
| Timer | 0:00 to 6 hours |
| Undo/redo history | 200 actions |

## Running locally

No build required. Either open `index.html` directly in a browser (mobile Quick Look previews don't run JavaScript — use a real browser), or serve the folder:

```
python3 -m http.server 8000
```

## Deployment

The site is served by GitHub Pages from the `main` branch (Settings → Pages). Any commit to `main` redeploys automatically.

## Privacy

Everything runs and stays in your browser. No accounts, no tracking, no data leaves the device.
