# G0620 — Hydra Astrolabe

A single-screen 2D strategy game built with HTML5 Canvas and vanilla JavaScript.

## Run

Open `index.html` in a modern browser. No build step, dependencies, server, or external assets are required.

## Objective

Align altitude rings to the target star bearings before dawn. Each move spends one move from the budget. An exact alignment refunds one move (up to the level cap). Silted floodgate locks are hazards: they cannot be selected and they penalize careless route planning.

## Levels

- **Level 1 — Calm Confluence:** guided single-target tutorial with a generous move budget.
- **Level 2 — Split Lanes:** two targets, tighter dawn timer, narrower move budget, and more floodgate locks.

## Controls

- Click a ring, then use the on-screen rotate controls or arrow keys.
- `A` / `D`: rotate the selected ring.
- `Enter` / `Space`: confirm a bearing when all required rings are aligned.
- `1` / `2`: select a level.
- `R`: restart the current level.
- `Esc`: close the help overlay.

## Implementation

Canvas rendering, deterministic level data, keyboard and pointer input, collision/lock checks, move-budget logic, dawn timer, HUD, win/lose states, and restart are implemented without third-party libraries.
