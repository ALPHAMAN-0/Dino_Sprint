# 4. Solution strategy

| Problem | Strategy | Decision record |
|---------|----------|-----------------|
| Need a window, input and a frame loop with little setup | C++ with GLUT callbacks (`glutDisplayFunc`, `glutKeyboardFunc`, `glutTimerFunc`) and OpenGL immediate-mode drawing | [ADR-0002](../adr/0002-cpp-opengl-glut.md) |
| Need art without asset files | Every shape is a polygon, quad, ellipse or line drawn in code | [ADR-0003](../adr/0003-procedural-art-no-assets.md) |
| Need several scenes and characters that do not interfere | One `.cpp` and `.h` pair per scene or character, with file-private `static` state | [ADR-0004](../adr/0004-module-per-scene-and-character.md) |
| Need the project to build in Code::Blocks on Windows and with a command on macOS | Keep the multi-file layout as the main build and a single-file copy as a fallback | [ADR-0005](../adr/0005-two-build-layouts.md) |
| Need a simple game state | One integer `gameState` in `main.cpp` with four values: start, playing, game over, caught. No formal state machine library | No separate ADR (small and local) |
| Need smooth animation | A 16 ms GLUT timer advances all animation and game logic each tick | Part of [ADR-0002](../adr/0002-cpp-opengl-glut.md) |
| Need the same game in two scenes | Scene-independent game logic in `main.cpp`. Each scene only draws its own background | Part of [ADR-0004](../adr/0004-module-per-scene-and-character.md) |

Each choice above is linked to its record in [the ADR index](../adr/README.md).
