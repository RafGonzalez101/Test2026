# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**BLOCK3D** is a 3D Tetris game built as a single static file: `index.html`. There is no build step, package manager, framework, or backend — open the file directly in a browser. Three.js is the only dependency, loaded from a CDN at runtime.

## Development

```bash
open index.html                      # macOS: open directly in default browser
python3 serve.py                     # serve on http://127.0.0.1:8123 (root-relative)
```

`serve.py` is a minimal static server (it passes the script's own directory to `SimpleHTTPRequestHandler` so it works without relying on the process CWD). `.claude/launch.json` points the Claude Code preview tool at this script. There is no lint, test, or build command.

Three.js loads from a CDN, so the page needs network access on first paint even when opened via `file://`.

## Architecture

Everything lives in the `<script>` block of `index.html`, organized into four cooperating layers. Understanding the boundaries between them is the key to working here.

**Storage (`Store` object)** — All persistence is `localStorage` under a single key (`block3d.users.v1`) holding `{ users: { <lowercased-name>: {...} } }`. A user record carries `best`, `games`, `totalLines`, and a single `savedGame` slot. Usernames are keyed lowercase but display their original casing. `Store` is the only code that touches `localStorage`.

**Game logic (`TetrisGame` class)** — Pure game state with no DOM or rendering. The grid is `ROWS`×`COLS` (20×10), each cell holding either `null` or a color int. Pieces come from `PIECES`, where each tetromino defines all 4 rotation states explicitly as cell coordinate lists (no runtime rotation math) plus a color. Randomization uses a 7-bag (`_draw`/`bag`). `snapshot()`/`restore()` serialize the entire game to/from the `savedGame` slot — keep these in sync with any new state fields, or saved games will resume incorrectly. Collision/rotation includes simple wall kicks in `rotate()`. Downward motion goes through `_descend(award)`: `softDrop()` (player, `award=true`, +1 point per cell) and `gravityStep()` (automatic tick, no points) — the main loop must call `gravityStep()`, not `softDrop()`, so idle gravity never inflates the score.

**3D rendering (`Renderer3D` IIFE module)** — Owns the Three.js scene, camera, lights, and the static board frame. It is stateless about the game: `render(game)` is called every frame, rebuilds the block meshes from scratch each time, and tolerates `null` or a game-over game. `worldPos(x, y)` is the single source of truth mapping grid coordinates to centered world coordinates (note y is inverted). A `material(color)` cache and one shared `BoxGeometry` avoid per-frame allocation churn. Next/hold previews are **not** Three.js — they use the raw Canvas 2D API in `drawMini()`.

**App controller (`App` object)** — Glue layer. Owns the single `requestAnimationFrame` loop (`frame`), which both advances gravity (accumulator against `dropInterval()`) and calls `Renderer3D.render()` every frame regardless of game state. Owns all DOM/overlay state (`loginOverlay`, `homeOverlay`, `gameoverOverlay`, the in-game HUD), input, and the screen transitions between them. All gameplay input — keyboard (`onKey`) and touch (`bindTouch`: on-screen `.tp-btn` buttons plus playfield swipe/tap) — funnels through the single `action(name)` method, so there is one place that mutates game state and re-syncs the HUD. The touch pad is revealed via a `show-touch` body class (coarse pointer or first touch) and only while a `playing` body class is set. It mediates every interaction between the other three layers — game logic and rendering never call each other directly.

**Theme** — The entire dark palette is driven by CSS custom properties in `:root` (`--bg-0..3`, `--accent`, `--accent-2`, `--good`, `--bad`, etc.). Recolor the UI by editing `:root` only. Note that piece/block colors are defined separately as hex ints inside `PIECES` (consumed by both Three.js materials and `drawMini`), so the playfield palette is independent of the CSS theme.
