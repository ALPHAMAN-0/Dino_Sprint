# C4 Level 3: Components, Stone Runner Program

This diagram zooms into the program container. It shows the five code modules and how they call each other. It is for developers. The program has no separate backend or frontend, so one section covers the whole container.

## Stone Runner Program

```mermaid
flowchart TB
    player(["<b>Player</b><br/>[Person]"])
    glut["<b>GLUT or freeglut</b><br/>[External System]"]
    gl["<b>OpenGL</b><br/>[External System]"]
    clock["<b>System Clock</b><br/>[External System]"]
    subgraph program ["Stone Runner Program [Container: C++]"]
        ctrl["<b>Game Controller</b><br/>[Component: main.cpp]<br/>Window, keys, game state, coins, stones, score, lives and HUD"]
        dw["<b>DreamWorld Scene</b><br/>[Component: DreamWorld.cpp]<br/>Grass scene with parallax layers"]
        dh["<b>DreamHell Scene</b><br/>[Component: DreamHell.cpp]<br/>Desert scene with cacti, birds and tumbleweeds"]
        dino["<b>Dino</b><br/>[Component: dragon.cpp]<br/>Draws the dino and runs the chase"]
        roshni["<b>Runner Roshni</b><br/>[Component: roshni_player.cpp]<br/>Draws the runner, her jump and her leg animation"]
    end

    player -->|"Presses keys<br/>[keyboard]"| ctrl
    glut -->|"Calls display, keyboard and update<br/>[callbacks]"| ctrl
    ctrl -->|"Calls drawBackground and backgroundAnimate<br/>[C call]"| dw
    ctrl -->|"Calls drawDreamHell and dreamHellAnimate<br/>[C call]"| dh
    ctrl -->|"Calls drawDino, dinoAnimate, dinoChase and dinoReset<br/>[C call]"| dino
    ctrl -->|"Calls drawPlayer, playerJumpStart, playerAnimate and playerReset<br/>[C call]"| roshni
    ctrl -->|"Creates the window and registers callbacks<br/>[C calls]"| glut
    ctrl -->|"Seeds random numbers with<br/>[time call]"| clock
    ctrl -->|"Draws shapes and text using<br/>[glBegin / glEnd]"| gl
    dw -->|"Draws polygons using<br/>[glBegin / glEnd]"| gl
    dh -->|"Draws polygons using<br/>[glBegin / glEnd]"| gl
    dino -->|"Draws polygons using<br/>[glBegin / glEnd]"| gl
    roshni -->|"Draws polygons using<br/>[glBegin / glEnd]"| gl

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class player c4person
    class ctrl,dw,dh,dino,roshni c4component
    class glut,gl,clock c4external
    style program fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Game Controller | Component | C++, `static` state | Window setup, menu, key handling, game state, collisions, score and lives, HUD, timer loop. Also the shared helpers `drawRect`, `drawCircle`, `drawText`, `drawStrokeText` | `main.cpp` |
| DreamWorld Scene | Component | C++ | Sky, sun, clouds, mountains, bushes, tree, flowers and brick ground, scrolling in parallax | `DreamWorld.cpp`, `Header/DreamWorld.h` |
| DreamHell Scene | Component | C++ | Sky, sun with rotating rays, birds, clouds, mountains, cacti, rocks, a skull and tumbleweeds | `DreamHell.cpp`, `Header/DreamHell.h` |
| Dino | Component | C++ | Draws the dino with two leg poses, and moves it during the chase | `dragon.cpp`, `Header/dragon.h` |
| Runner Roshni | Component | C++ | Draws the runner with two leg poses, her jump arc and her leg animation | `roshni_player.cpp`, `Header/roshni_player.h` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Game Controller | DreamWorld Scene | Draws the grass scene and moves its layers while a run is active | C call |
| Game Controller | DreamHell Scene | Draws the desert scene and turns its sun | C call |
| Game Controller | Dino | Draws the dino, moves it during the chase, and resets it | C call |
| Game Controller | Runner Roshni | Draws the runner, starts a jump, updates the jump and the legs | C call |
| Game Controller | GLUT or freeglut | Creates the window and registers the callbacks | C calls |
| Game Controller | System Clock | Seeds `rand()` on the first run | `time(NULL)` |
| Game Controller | OpenGL | Draws the HUD, the coins and the stones | `glBegin` / `glEnd` |
| DreamWorld Scene, DreamHell Scene, Dino, Runner Roshni | OpenGL | Draw their shapes | `glBegin` / `glEnd` |

The scene and character modules get no score or lives. They receive only the values they need as arguments, such as the run speed. The shared drawing helpers are declared `extern` in each module and defined in `main.cpp`, which is an implicit dependency (see [ADR-0004](../04-adr/0004-module-per-scene-and-character.md)).

**Evidence:** `main.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp`, `Header/DreamWorld.h`, `Header/DreamHell.h`, `Header/dragon.h`, `Header/roshni_player.h`
