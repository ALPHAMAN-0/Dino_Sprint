# 8. Crosscutting concepts

This section covers the ideas that apply to more than one module: input, game states, timing, collisions, score, speed and randomness.

## Input

Keyboard only. GLUT calls `keyboard` for every key press. There is no key-release handler and no mouse handler. Key codes used:

| Key | Code | Effect |
|-----|------|--------|
| 1 | `'1'` | Scene DreamWorld |
| 2 | `'2'` | Scene DreamHell |
| ENTER | 13 | Start or restart a run in states 0 or 2 |
| SPACE | `' '` | Jump, only in state 1 |
| M | `'m'` or `'M'` | Back to the menu |
| ESC | 27 | `exit(0)` |

The key checks are plain `if` statements in `keyboard` and `gameKeyPress` in `main.cpp`. Keys 3 and 4 are not handled (see [section 11](11-risks-and-technical-debt.md), R-01).

## Game state

`gameState` is an `int` in `main.cpp`. Its values are:

| Value | Meaning | Entered by |
|-------|---------|------------|
| 0 | Start prompt | `resetRun` |
| 1 | Playing | ENTER in state 0 or 2 |
| 2 | Game over | Dino reaches x 200 in state 3 |
| 3 | Caught | Lives reach 0 in `checkStones` |

## Timing

A GLUT timer fires every 16 ms and calls `update`. All movement is per tick, not per second. A slow tick therefore slows the game. The code does not measure frame time.

## Collision

Axis-aligned boxes. `rectHit` tests two rectangles. For coins, the player box is 175 to 225 in x, from `playerGetY` up 100 units. Coins use an 18-unit half-size box. For stones, the player box is 180 to 218 in x, from `playerGetY` up 96 units. Stones use a box from 92 to 110 in y, and x from `stoneX - 20` to `stoneX + 18`. A stone hit is ignored while `hitTimer` is above zero.

The collision boxes do not include the 18-unit `groundOffset` that the desert scene applies when drawing (see R-03).

## Score, lives and speed

- Coin: +1 point.
- Stone: -1 life and -2 points. The score never goes below 0. Then `hitTimer` is set to 45 ticks.
- Speed: `runSpeed` is 3 plus 0.25 times the score, capped at 8. It sets how fast the stones and coins move, and it sets the leg-animation delay of the runner and the dino.
- Lives start at 3.

## Randomness

`srand(time(NULL))` runs once, on the first `resetRun`. `rand()` picks a new height for a coin that leaves the screen on the left and comes back on the right.

## Drawing and coordinates

The logical canvas is 800 by 450 units. `init` sets an orthographic projection with `gluOrtho2D`. Shapes come from `glBegin` blocks with `GL_QUADS`, `GL_TRIANGLES`, `GL_POLYGON` and `GL_LINES`. Text uses `glutBitmapCharacter` (Helvetica 18) and `glutStrokeCharacter` (Roman).

## Platform switch

Each module starts with `#ifdef _WIN32`. It includes `windows.h` and `GL/glut.h` on Windows, and `GLUT/glut.h` elsewhere.

## Error handling, logging and persistence

- Error handling: not applicable. The program does no file, network or device I/O that could fail.
- Logging: not applicable. No logging library or print calls are used in the game path.
- Persistence: not applicable. The score is kept in memory only and resets on restart. No high scores are saved, as the lab report states.
- Validation: not applicable. The only input checks are key comparisons.

## Authentication and authorisation

Not applicable: single local user, no accounts.

## Internationalisation

Not applicable: all on-screen text is English and written in the source.

**Evidence:** `main.cpp` (`keyboard`, `gameKeyPress`, `checkCoins`, `checkStones`, `animateGame`, `resetRun`, `init`), `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp`
