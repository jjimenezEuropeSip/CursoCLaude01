# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Classic Tetris implemented in vanilla JavaScript (ES6+) with HTML5 Canvas and CSS. No dependencies, no build process, no package.json — three files total:

- `index.html` — DOM structure: main `#board` canvas (300×600), side panel (theme toggle/score/lines/level/next-piece preview/controls), pause/game-over overlay.
- `style.css` — dark/retro arcade visual theme (default) plus a light theme, both defined as CSS custom properties.
- `game.js` — all game logic (~300 lines).

## Running the game

There is no build/lint/test tooling. Just serve or open the static files:

```bash
start index.html          # Windows: open directly
python3 -m http.server 8000   # or: npx serve .
```

Then visit `http://localhost:8000` if using a local server. Changes to `game.js`/`style.css`/`index.html` take effect on browser refresh — no compile step.

## Architecture (`game.js`)

- **Board model**: `board` is a `ROWS × COLS` matrix; each cell is `0` (empty) or a color index `1–8` identifying the locked piece type.
- **Pieces**: defined in `PIECES` as square matrices (index 0 unused/null). Rotation is done via `rotateCW` (transpose + reverse rows), not by storing pre-rotated states. Piece 8 (`N`, nut) has a `0` in its own interior (`[[0,8,0],[8,0,8],[0,8,0]]`) — `collide`/`merge` already treat `0` as empty, so the hole passes through for free; once locked it traps a permanently unfillable board cell, since the piece's own block directly above the hole blocks any vertical approach to it.
- **Collision** (`collide`): checks board bounds and overlap with already-locked cells for a given shape/offset.
- **Wall kicks** (`tryRotate`): on rotation, tries offsets `[0, -1, 1, -2, 2]` in order and keeps the first that doesn't collide.
- **Game loop** (`loop`): driven by `requestAnimationFrame`; accumulates elapsed time in `dropAccum` and advances the piece one row once `dropInterval` is exceeded, otherwise calls `lockPiece()`.
- **Line clearing** (`clearLines`): scans bottom-to-top, splices out full rows and unshifts empty ones at the top; re-checks the same row index after a splice (`r++` inside the loop) since rows shift down.
- **Scoring**: `LINE_SCORES = [0, 100, 300, 500, 800]` multiplied by current `level`; hard drop adds 2 points per row dropped, soft drop adds 1 point per row.
- **Level/speed**: level increases every 10 cleared lines; `dropInterval = max(100, 1000 - (level-1)*90)` ms.
- **Ghost piece** (`ghostY`): projects the current piece straight down to its landing row, drawn with `globalAlpha = 0.2`.
- All game state (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, timing vars) lives in module-level `let` bindings reset by `init()` — there is no class/state container.
- Input is a single `keydown` listener mapping arrow keys/`X`/`Space`/`P` to movement, rotation, soft/hard drop, and pause; it's a no-op while `paused` or `gameOver` (except `P`, which always toggles pause).

## Tunable constants (top of `game.js`)

`COLS`, `ROWS`, `BLOCK` (cell size in px), `COLORS`, `LINE_SCORES`, initial `dropInterval`. If `COLS`/`ROWS`/`BLOCK` change, the `#board` canvas `width`/`height` in `index.html` must be updated to match (`COLS × BLOCK`, `ROWS × BLOCK`).

## Theming (dark/light toggle)

- All UI colors are CSS custom properties defined on `:root` (dark, default) and re-declared on `body.light-theme` (`style.css`). There is no separate light-theme stylesheet.
- The toggle is a checkbox (`#theme-toggle`) in the side panel (`index.html`), styled as a switch via `.switch`/`.slider` in `style.css`.
- `game.js` owns the theme state: `applyTheme(theme)` toggles the `light-theme` class on `<body>`, updates the checkbox, and persists the choice to `localStorage` (`THEME_KEY`); `initTheme()` reads the saved preference (defaulting to dark) and is called once at startup before `init()`.
- The Canvas API doesn't inherit CSS variables, so the grid line color (`drawGrid`) is read from `--grid-line` via `getComputedStyle(document.body)` and cached in the module-level `gridColor`, refreshed on every `applyTheme` call. The board/next-piece canvas backgrounds are plain CSS (`var(--board-bg)`) since nothing is drawn there. Piece colors (`COLORS`) are shared across both themes and not re-parameterized.
