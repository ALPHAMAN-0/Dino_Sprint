# 5. Building block view

This section shows the code split into its building blocks. The diagrams are in the C4 model: [Level 2](../03-c4-model/02-container.md) for the program and [Level 3](../03-c4-model/03-component.md) for its modules.

## Level 1: the whole system

The main build compiles five `.cpp` files. Each one includes its own header from `Header/`. The controller, `main.cpp`, is the only module that calls into the other four.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Game Controller | Window setup, menu, key handling, game state, collisions, score and lives, HUD, timer loop. Also the shared drawing helpers `drawRect`, `drawCircle` and `drawText` | `main.cpp` |
| DreamWorld Scene | Sky, sun, clouds, mountains, bushes, tree, flowers and brick ground, all scrolling in parallax | `DreamWorld.cpp`, `Header/DreamWorld.h` |
| DreamHell Scene | Sky, sun with rotating rays, flying birds, clouds, mountains, cacti, rocks, a skull and tumbleweeds | `DreamHell.cpp`, `Header/DreamHell.h` |
| Dino | Draws the dino with two leg poses. Moves it during the chase | `dragon.cpp`, `Header/dragon.h` |
| Runner Roshni | Draws the girl with two leg poses and a body. Jump physics and leg animation | `roshni_player.cpp`, `Header/roshni_player.h` |

## Level 2: inside the controller

`main.cpp` holds six groups of code. It is one file and is not split further.

| Group in `main.cpp` | Main functions | Role |
|---------------------|----------------|------|
| Input | `keyboard`, `gameKeyPress` | Reads keys. Starts, restarts and jumps |
| Game state | `resetRun` and the `static` globals | Score, lives, hit timer, stone and coin positions, `gameState` |
| Animation | `animateGame`, `update` | Speeds, scrolls, bobs coins, runs collision checks, starts the chase |
| Collision | `checkCoins`, `checkStones`, `rectHit` | Axis-aligned box overlap tests |
| Drawing | `display`, `drawGame`, `drawGameUI`, `drawMenu` | Chooses the scene and draws the HUD and prompts |
| Primitives | `drawRect`, `drawCircle`, `drawText`, `drawStrokeText`, `drawTextCentered`, `drawCoin`, `drawStone` | Shapes and text |

Scenes are switched with keys 1 and 2. Pressing 1 or 2 during a run changes the scene and does not reset the run. Only ENTER resets it.

## Important interfaces

- Each side module exposes only the functions in its header. For example, `Header/dragon.h` declares `drawDino`, `dinoGetX`, `dinoAnimate`, `dinoChase` and `dinoReset`.
- The game controller passes only values into the modules, such as the run speed to `playerAnimate`. The modules return positions (`dinoGetX`, `playerGetY`) and flags (`dinoChase`, `playerIsJumping`).

## Other sources in the repository

| Source | Status |
|--------|--------|
| `allInOne.cpp` | Single-file copy of all five modules and `main.cpp`. Some functions are renamed to avoid clashes, for example `drawHellSky`. See [ADR-0005](../04-adr/0005-two-build-layouts.md) |
| `roshni.cpp` and `referance.cpp` | Earlier standalone versions with their own `main`. Not part of any project. The course build guide says to leave them out of the projects |
| `dino_sprint` | A compiled macOS binary at the repository root. Not a source file. See [section 11](11-risks-and-technical-debt.md) |

**Evidence:** `main.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp`, `Header/`, `allInOne.cpp`, `roshni.cpp`, `referance.cpp`
