# Swish Ladder

A basketball shooting game: climb 41 shots, from a layup on the court to the stands, the stadium roof and rooftops across the city. Hold to fill the meter and let go in the green.

**Play:** https://alcherfas.github.io/game-swish-ladder/

## Install on your phone or iPad

- **iPhone / iPad (Safari):** open the link → Share → **Add to Home Screen**
- **Android (Chrome):** open the link → ⋮ → **Install app** (or **Add to Home screen**)

It opens full screen and works offline after the first visit. Progress and settings save on the device.

## How it plays

- Press and hold anywhere (or Space); the meter on the right sweeps up and down. Let go in the green.
- **Green = automatic make.** Outside the green, the chance is 50% at the edge, dropping to 1% at the ends of the meter.
- Make enough shots to unlock the next level. Extra makes earn up to 3 stars.
- Settings: music, sound effects and crowd/city volume, mute all, vibration.
- All music and sound effects are synthesized in the browser (no recordings).

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game (HTML, CSS, JS in one file) |
| `vendor/three.min.js` | three.js r128 (MIT), bundled so the game works offline |
| `manifest.webmanifest` | App name, icons, full-screen settings |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/` | Home-screen and app icons |

When you change the game, bump `CACHE` in `sw.js` (e.g. `swish-ladder-v2`) so installed copies pick up the update.

## Hosting

Served by GitHub Pages from the `main` branch root (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).
