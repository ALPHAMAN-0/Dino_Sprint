# 8. Crosscutting concepts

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

The key checks are plain `if` statements in `keyboard` and `gameKeyPress` in `main.cpp`.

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

Axis-aligned boxes. `rectHit` tests two rectangles. For coins, the player box is 175 to 225 in x, from `playerGetY` up 100 units. For stones, the player box is 180 to 218 in x, from `playerGetY` up 96 units. Coins use an 18-unit half-size box. Stones use a box from 92 to 110 in y. A stone hit is ignored while `hitTimer` is above zero.

## Score, lives and speed

- Coin: +1 point.
- Stone: -1 life and -2 points. The score never goes below 0. Then `hitTimer` is set to 45 ticks.
- Speed: `runSpeed` is 3 plus 0.25 times the score, capped at 8.

## Randomness

`srand(time(NULL))` runs once, on the first `resetRun`. `rand()` picks a new height for a coin that wraps around.

## Drawing and coordinates

Logical canvas 800 by 450. `init` sets an orthographic projection with `gluOrtho2D`. Shapes come from `glBegin` blocks with `GL_QUADS`, `GL_TRIANGLES`, `GL_POLYGON` and `GL_LINES`. Text uses `glutBitmapCharacter` (Helvetica 18) and `glutStrokeCharacter` (Roman).

## Platform switch

Each module starts with `#ifdef _WIN32`. It includes `windows.h` and `GL/glut.h` on Windows, and `GLUT/glut.h` elsewhere.

## Error handling, logging and persistence

- Error handling: not applicable. The program does no file, network or device I/O that could fail.
- Logging: not applicable. No logging library or print calls are used in the game path.
- Persistence: not applicable. The score is kept in memory only and resets on restart. No high scores are saved, as the lab report states.
- Validation: not applicable. The only input checks are key comparisons.

## Authentication and authorization

Not applicable: single local user, no accounts.

## Internationalisation

Not applicable: all on-screen text is English and written in the source.
