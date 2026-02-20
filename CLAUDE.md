# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Chinese New Year (Year of the Horse) lucky spinning wheel (幸运大转盘) game. Single-page HTML application with no build system or dependencies beyond Google Fonts CDN. Deployed at https://spinner-ashy-two.vercel.app

## Architecture

Everything lives in `index.html` — a self-contained file with inline CSS and JavaScript:

- **CSS**: Custom properties for pastel/kawaii theming (pink/gold palette), particle canvas, ambient orbs, responsive layout via `clamp()` and `min()`
- **Canvas**: The wheel is drawn programmatically on a `<canvas>` element via `drawWheel()`, using 2x pixel ratio for HiDPI. Canvas draws colored segments only — text labels are DOM overlays (`#wheelLabels`) for crisp Chinese text rendering
- **Spin logic**: CSS transition (`transform` with cubic-bezier easing) handles the rotation animation; prize selection is random from available (non-exhausted) indices only
- **State**: `currentRotation`, `isSpinning`, `remainingSpins`, `wonPrizeIndices` (Set), `prizeRemainingQty` (array), `history`
- **Session flow**: Welcome screen → Spinning screen → End screen (all same page, toggled via CSS classes)
- **Particle system**: Canvas-based sakura petals + sparkles via `class Particle` and `animateParticles()` RAF loop

## Development

Open `index.html` directly in a browser, or serve locally:

```
python3 -m http.server 8080
```

Deploy to Vercel:

```
npx vercel --prod --yes
```

## Prize Configuration

The `prizes` array at the top of the `<script>` block (around line 1500) defines all 8 wheel segments:

```js
{ name: '奖品名', desc: '祝福语', qty: 1, emoji: '🎁', prize: '具体奖品' }
```

| Field | Purpose |
|-------|---------|
| `name` | Text shown on the wheel segment |
| `desc` | Subtitle/blessing shown in win modal |
| `qty` | Number of available units — prizes with qty > 1 can be won multiple times before greying out |
| `emoji` | Emoji shown on segment and in modal |
| `prize` | Actual physical prize shown in win modal and history (e.g. "华为充电宝") |

`MAX_SPINS` (default 10) controls total spin chances per session.

## Key Implementation Notes

- **qty tracking**: `prizeRemainingQty[]` mirrors each prize's remaining count. A prize is added to `wonPrizeIndices` (and greyed out on wheel) only when its qty reaches 0. `getAvailableIndices()` filters by `prizeRemainingQty[i] > 0`
- **Wheel labels**: DOM elements positioned via `rotate(angleDeg) translate(dist) rotate(90deg)` — text is radially oriented, horizontal when segment is at the top pointer
- **CSS animation override pattern**: Welcome screen elements use combined animation syntax (`animation: entrance ..., ongoing ...`) to avoid opacity:0 being stuck when multiple animation rules conflict
- **Animal mascots**: `horse-mascot.png` (main mascot), `pikachu-deco.png`, `eevee-deco.png`, `jigglypuff-deco.png` — generated via nanobanana/Gemini API, stored in project root
