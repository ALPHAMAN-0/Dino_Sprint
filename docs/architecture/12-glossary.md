# 12. Glossary

| Term | Meaning in this project |
|------|-------------------------|
| ADR | Architecture Decision Record. A short numbered note on one decision. See [../adr/README.md](../adr/README.md) |
| arc42 | The architecture documentation template used in [this folder](README.md) |
| Caught | Game state 3. Lives are zero. The dino runs at the player |
| Coin | A collectible circle that adds one point when touched |
| Dino | The antagonist. Drawn and moved in `dragon.cpp`. The file name `dragon.cpp` does not match the character (inferred: an earlier name kept for the file). The lab report calls it the Dragon |
| DreamHell | The desert scene. `DreamHell.cpp` |
| DreamWorld | The grass scene. `DreamWorld.cpp` |
| freeglut | Open-source GLUT implementation used on Windows |
| Game over | Game state 2. Shown after the dino reaches the player. ENTER restarts |
| GLUT | OpenGL Utility Toolkit. Provides the window, keyboard and timer callbacks |
| groundOffset | Vertical shift of the game objects in the desert scene (18 units) |
| hitTimer | Count of ticks of protection after a stone hit (45) |
| Immediate mode | Old OpenGL style of drawing: `glBegin`, `glVertex2f`, `glEnd` per frame |
| Lives | Starts at 3. Reaching 0 starts the chase |
| Multi-file build | The five-module project. See [ADR-0005](../adr/0005-two-build-layouts.md) |
| Orthographic projection | A flat 2D view. Set with `gluOrtho2D` to 800 by 450 units |
| Roshni | The playable girl. Her code is in `roshni_player.cpp` |
| RTM | Requirements traceability matrix. See [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md) |
| Stone | An obstacle. Hitting one costs a life and two points |
| Tick | One call of `update`, every 16 ms |
| Parallax | Background layers that move at different speeds to show depth |
