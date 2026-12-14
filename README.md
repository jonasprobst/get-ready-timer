# Get-Ready Timer

A countdown timer for getting kids out the door. Music builds slowly while the timer runs and ends with a big finale at zero. You can set any length.

**Open it:** https://jonasprobst.github.io/get-ready-timer/

## Features

- **Any length:** quick picks for 1, 2, 3, 5, 10 and 15 minutes, or type any length from 0.5 to 90 minutes.
- **Music that builds:** the browser generates it as it plays (no audio files). It starts quiet, adds layers as time passes, builds up over the last 10 seconds and lands its finale exactly on 0:00.
- **Four styles:** Epic, Playful, Arcade and Big drums. *Surprise me* picks a random style and key.
- **Visual clock:** a gold disc that shrinks as time passes, like a Time Timer, with big numbers in the middle.
- **Seconds ticking:** clock or musical ticks, on the beat. You can turn them off.
- **Minute markers:** *Count* plays 3 dings when 3 minutes are left. *Bell* plays one bell. You can turn them off.
- **Keeps the screen awake** while the timer runs, in browsers that support it.
- **Remembers your settings** for next time.
- **Installable app (PWA):** install it on your phone and it works offline.

## Tips

- Open it in Chrome or Safari. Some in-app previews block sound and can't keep the screen awake.
- **Install on Android:** open the page in Chrome, tap ⋮ → **Install app** (or **Add to Home screen**).
- **Install on iPhone:** open the page in Safari, tap Share → **Add to Home Screen**.
- On iPhone, check that the silent switch isn't muting the sound.

## How it works

The whole app is in `index.html`, with no dependencies and no build step. The Web Audio API generates the music, and the browser's Screen Wake Lock API keeps the screen on. `manifest.webmanifest`, `sw.js` (the offline cache) and `icons/` make it installable. To host your own copy, put these files on any static host served over https, such as GitHub Pages.
