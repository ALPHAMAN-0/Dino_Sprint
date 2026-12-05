# 4. Solution strategy

This section shows how the main problems were solved and which decision records cover each choice.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| A window, input and a frame loop with little setup | C++ with GLUT callbacks (`glutDisplayFunc`, `glutKeyboardFunc`, `glutTimerFunc`) and OpenGL immediate-mode drawing | [ADR-0002](../04-adr/0002-cpp-opengl-glut.md) |
| Art without asset files | Every shape is a polygon, quad, ellipse or line drawn in code | [ADR-0003](../04-adr/0003-procedural-art-no-assets.md) |
| Several scenes and characters that do not interfere | One `.cpp` and `.h` pair per scene or character, with file-private `static` state | [ADR-0004](../04-adr/0004-module-per-scene-and-character.md) |
| Building in Code::Blocks on Windows and with one command on macOS | The multi-file layout is the main build, and a single-file copy is the fallback | [ADR-0005](../04-adr/0005-two-build-layouts.md) |
| A simple game state | One integer `gameState` in `main.cpp` with four values: start, playing, game over, caught. No state machine library | No separate ADR (small and local). See [section 8](08-crosscutting-concepts.md#game-state) |
| Smooth animation | A 16 ms GLUT timer advances all animation and game logic on each tick | Part of [ADR-0002](../04-adr/0002-cpp-opengl-glut.md) |
| The same game in two scenes | Scene-independent game logic in `main.cpp`. Each scene only draws its own background | Part of [ADR-0004](../04-adr/0004-module-per-scene-and-character.md) |

## How the quality goals are met

- **Usability:** prompts for start, restart and jump are drawn in `drawGameUI`. A stone hit gives a protection window of 45 ticks, during which the runner flashes.
- **Portability:** `#ifdef _WIN32` selects the GLUT header in each module. Each platform has its own build instructions.
- **Maintainability:** the scenes and characters live in separate modules, and the game rules live in one file.
- **Portability (assets):** no asset files exist, so nothing needs shipping with the program.

Each row above links to the [ADR index](../04-adr/README.md), which lists every decision.

**Evidence:** `main.cpp` (`gameState`, `update`, `drawGameUI`), `Header/`, `StoneRunner.cbp`, `allInOne.cpp`
