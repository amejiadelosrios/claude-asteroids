# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in plain HTML5 Canvas and JavaScript. It deliberately has no dependencies, bundler or modules. There is no build step, linter or test suite; verify changes by playing the game in a browser.

## Running

Open `index.html` directly in a browser, or serve it:

```bash
npx serve .   # http://localhost:3000
```

`game.js` must stay a classic script (no `import`/`export`), since ES modules don't load over `file://`.

## Architecture

All game logic is in `game.js`; `index.html` only provides the canvas and loads the script.

- **Loop**: `loop()` runs `update(dt)` then `draw()` on every `requestAnimationFrame`. `dt` is in seconds, capped at 0.05.
- **State machine**: the global `state` is `'playing'`, `'dead'` (2 s respawn delay) or `'gameover'`. `update()` returns early for the last two, updating only some entities, so new per-frame logic must be added to each state where it should run.
- **Entities**: `Ship`, `Asteroid`, `Bullet`, `Particle` and `PowerUp` share an informal interface: `update(dt)`, `draw()` and a `dead` flag. Entities are marked `dead` and then filtered out of their global array (`bullets`, `asteroids`, `particles`, `powerups`) in `update()`. A new entity type needs its own array, initialized in `initGame()`, handled in `nextLevel()`, and wired into `update()` and `draw()`.
- **Input**: `keys[code]` is for held keys; `pressed(code)` is for one action per press and consumes the press when read, so read it only once per frame for each key. Both use `e.code`.
- **Asteroid sizes**: 3 (large) to 1 (small), used as the index into `RADII`, `SPEEDS` and `POINTS`; index 0 is unused.
- **`ship.reset()`** is used for both respawns and new levels, and grants 3 s of invincibility each time.

## Gotchas

- Ship drag (`DRAG`) is applied per frame, not scaled by `dt`, so ship handling depends on the refresh rate.
- Positions wrap at the edges (except particles), but `dist()` is plain Euclidean distance, so collisions are not detected across an edge.
- The canvas size is set in both `index.html` and the `W`/`H` constants in `game.js`.
- Two power-up types, triple shot and shield, are configured in `POWERUPS`. Each drops exactly once per level, from the `tripleDropAt`-th and `shieldDropAt`-th asteroid destroyed in it (always different; `schedulePowerups()` redraws them in `initGame()` and `nextLevel()`).
- `nextLevel()` deliberately doesn't clear `powerups`, and `ship.reset()` doesn't touch `tripleTimer` or `shieldTimer`, so they survive a level change; `killShip()` cancels both effects.
- Destroy asteroids through `destroyAsteroid()`, which handles score, particles, the drop count and splitting. Bullets and the shield both use it.
- An older rapid-fire power-up and the shooting star were removed in commit `13e713f`.

## Conventions

Code comments, on-screen text and the README are in Spanish; identifiers are in English.

## Testing:
Vitests = usar la skill y la informacion de: @ "Vitests": Unknow word.
