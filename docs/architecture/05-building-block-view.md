# 5. Building block view

## Level 1: the multi-file build

The main build compiles five `.cpp` files. Each one includes its own header from `Header/`. The controller, `main.cpp`, is the only module that calls into the other four.

```mermaid
flowchart TD
    Main["main.cpp controller"]
    DW["DreamWorld.cpp grass scene"]
    DH["DreamHell.cpp desert scene"]
    Dino["dragon.cpp dino antagonist"]
    Player["roshni_player.cpp runner"]
    Hdr["Header folder interfaces"]
    Main -->|"calls drawBackground and backgroundAnimate"| DW
    Main -->|"calls drawDreamHell and dreamHellAnimate"| DH
    Main -->|"calls drawDino dinoChase dinoAnimate dinoReset"| Dino
    Main -->|"calls drawPlayer playerJumpStart playerAnimate"| Player
    DW -.->|"declared in"| Hdr
    DH -.->|"declared in"| Hdr
    Dino -.->|"declared in"| Hdr
    Player -.->|"declared in"| Hdr
    Main -.->|"includes"| Hdr
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Controller and GLUT wiring | Window setup, menu, key handling, game state, collisions, score and lives, HUD, timer loop. Also the shared drawing helpers `drawRect`, `drawCircle` and `drawText` | `main.cpp` |
| Grass scene (DreamWorld) | Sky, sun, clouds, mountains, bushes, tree, flowers and brick ground, all scrolling in parallax | `DreamWorld.cpp`, `Header/DreamWorld.h` |
| Desert scene (DreamHell) | Sky, sun with rotating rays, flying birds, clouds, mountains, cacti, rocks, skull and tumbleweeds | `DreamHell.cpp`, `Header/DreamHell.h` |
| Dino antagonist | Draws the dino with two leg poses. Moves it during the chase | `dragon.cpp`, `Header/dragon.h` |
| Runner (Roshni) | Draws the girl with two leg poses and a body. Jump physics and leg animation | `roshni_player.cpp`, `Header/roshni_player.h` |
| Interfaces | Function declarations for the four side modules | `Header/DreamWorld.h`, `Header/DreamHell.h`, `Header/dragon.h`, `Header/roshni_player.h` |

## Level 2: inside the controller

`main.cpp` holds five groups of code. It is one file, not split further.

```mermaid
flowchart TD
    Input["Input keyboard and gameKeyPress"]
    State["Game state gameState score lives hitTimer"]
    Anim["Animation animateGame and update"]
    Coll["Collision checkCoins checkStones rectHit"]
    Draw["Drawing display drawGame drawMenu drawGameUI"]
    Prim["Primitives drawRect drawCircle drawText drawCoin drawStone"]
    Input -->|"ENTER and SPACE"| State
    Anim -->|"moves stones and coins"| State
    Anim -->|"calls"| Coll
    Coll -->|"updates score and lives"| State
    Draw -->|"reads"| State
    Draw -->|"uses"| Prim
```

| Group in `main.cpp` | Main functions | Role |
|---------------------|----------------|------|
| Input | `keyboard`, `gameKeyPress` | Reads keys. Starts, restarts and jumps |
| Game state | `resetRun` and the `static` globals | Score, lives, hit timer, stones and coin positions, `gameState` |
| Animation | `animateGame`, `update` | Speeds, scrolls, bobs coins, runs collision checks, starts the chase |
| Collision | `checkCoins`, `checkStones`, `rectHit` | Axis-aligned box overlap tests |
| Drawing | `display`, `drawGame`, `drawGameUI`, `drawMenu` | Chooses the scene and draws the HUD and prompts |
| Primitives | `drawRect`, `drawCircle`, `drawText`, `drawStrokeText`, `drawCoin`, `drawStone` | Shapes and text |

Scenes are switched with keys 1 and 2. Pressing 1 or 2 during a run changes the scene and does not reset the run. Only ENTER resets it.

## Other sources in the repository

| Source | Status |
|--------|--------|
| `allInOne.cpp` | Single-file copy of all five modules and `main.cpp`. Some functions are renamed to avoid clashes, for example `drawHellSky`. See [ADR-0005](../adr/0005-two-build-layouts.md) |
| `roshni.cpp` and `referance.cpp` | Earlier standalone versions with their own `main`. Not part of any project. The course build guide says to leave them out of the projects |
| `dino_sprint` | A compiled macOS binary at the repository root. Not a source file |
