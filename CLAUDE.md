# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Games

No build step — open any HTML file directly in a browser:

```
open shooter.html
open tictactoe.html
```

## Git & GitHub Workflow

**After every meaningful change, commit and push immediately.** Never leave work uncommitted. This ensures we can always revert to a working state.

```
git add <specific files>
git commit -m "short description of change"
git push
```

Remote: `https://github.com/amadeakimmins/pixel-assault`

Commit granularity guidelines:
- After completing any feature or fix, commit before moving on
- After each distinct logical change (e.g. adding an enemy type, fixing a bug, updating UI) — that's its own commit
- Never batch unrelated changes into one commit
- Commit messages should be lowercase, imperative, and specific (e.g. `add tank enemy type with HP bar`, not `updates`)

## Project Structure

Two self-contained single-file browser games. All HTML, CSS, and JS live inline in each `.html` file — no external dependencies, no bundler, no build tooling.

**`shooter.html`** — Pixel Assault, a top-down retro shooter (800×600 canvas)

**`tictactoe.html`** — 2-player Tic Tac Toe (DOM-based, no canvas)

## shooter.html Architecture

The entire game is one `<script>` block structured as follows:

**State machine** — `gameState` is one of `MENU | PLAYING | LEVEL_COMPLETE | GAME_OVER | VICTORY`. All logic and rendering branches on this value.

**Game loop** — `requestAnimationFrame` with delta-time (`dt` in seconds, capped at 50ms). Each frame calls `update(dt)` then `render()`.

**Input** — `keys` (a `Set`) tracks held keyboard keys. `mouse.x/y` tracks cursor position scaled to canvas coordinates. `fireQueued` is a one-frame flag set on `mousedown` and consumed in `update`.

**Entity classes**: `Player`, `Enemy`, `Bullet`, `Particle`, `ScorePopup`. All have `update(dt)` and `draw()` methods.

**Enemy system** — `EDEFS` is a plain object keyed by type name (`grunt`, `runner`, `tank`, `shooter`). Each entry holds stats (`radius`, `hp`, `speed`, `score`) and a `draw(e)` function that draws the sprite using the global `ctx` with the canvas already translated to the enemy's position. To add a new enemy type, add an entry to `EDEFS` and reference it in the relevant `LEVELS` entry.

**Level data** — `LEVELS` array defines each level: total enemy count, which types can spawn, and a speed multiplier. Enemies spawn from off-screen edges in bursts of 3, spaced ~2 seconds apart.

**Collision** — circle vs. circle using `dist2(a, b)` (squared distance). All entities expose `x`, `y`, and `radius`.

**Rendering** — sprites are drawn entirely with Canvas 2D API calls (no images). Each draw function uses `ctx.save()` / `ctx.translate` / `ctx.rotate` / `ctx.restore` so coordinates are always relative to the entity's center. `roundRect(ctx, x, y, w, h, r)` is a shared helper for rounded rectangles.

**Global side-effects to be aware of**: `screenFlash` (a float, counts down, used in `render` to overlay a red tint), `tick` (global seconds elapsed, used for pulse/animation effects in UI screens).
