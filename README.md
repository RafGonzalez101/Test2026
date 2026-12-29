# BLOCK3D — 3D Tetris

A 3D Tetris game rendered with [Three.js](https://threejs.org/), built as a single static HTML file. No build step, no framework, no backend.

## ▶️ Play it now

**[rafgonzalez101.github.io/Design-Portfolio-2027](https://rafgonzalez101.github.io/Design-Portfolio-2027/)**

Runs entirely in the browser — nothing to install.

## Controls

| Key | Action |
|-----|--------|
| **← →** | Move left / right |
| **↓** | Soft drop |
| **↑** or **X** | Rotate clockwise |
| **Z** | Rotate counter-clockwise |
| **Space** | Hard drop |
| **C** | Hold piece |
| **P** | Pause |

## Features

- **3D playfield** rendered with Three.js
- **7-bag randomizer** for fair piece distribution
- **Hold** and **next** piece previews
- **Per-user profiles** with best score, games played, and total lines — saved to `localStorage`
- **Save & resume** a game in progress
- Wall-kick rotation

## Run locally

Clone the repo, then either open the file directly or serve it:

```bash
# Open directly in your default browser (macOS)
open index.html

# …or serve it on http://127.0.0.1:8123
python3 serve.py
```

> Three.js loads from a CDN at runtime, so the page needs an internet connection on first load even when opened from disk.

## Project structure

| File | Purpose |
|------|---------|
| `index.html` | The entire game — HTML, CSS, and JS in one file |
| `serve.py` | Minimal static server for local development |
| `CLAUDE.md` | Architecture notes |

## License

No license specified — all rights reserved by default.
