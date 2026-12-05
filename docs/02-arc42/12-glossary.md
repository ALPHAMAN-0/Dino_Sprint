# 12. Glossary

This section defines the terms used in the code and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short numbered note on one decision. See the [ADR index](../04-adr/README.md) |
| arc42 | The architecture documentation template used in [this folder](README.md) |
| C4 model | The diagram method with four zoom levels plus deployment. See the [C4 model](../03-c4-model/README.md) |
| Caught | Game state 3. Lives are zero, and the dino runs at the player |
| Coin | A collectible circle that adds one point when touched |
| Dino | The chasing antagonist, drawn and moved in `dragon.cpp`. The file name does not match the character (inferred: an earlier name kept for the file). The lab report calls it the Dragon |
| DreamHell | The desert scene, in `DreamHell.cpp` |
| DreamWorld | The grass scene, in `DreamWorld.cpp` |
| freeglut | Open-source GLUT implementation used on Windows |
| Game over | Game state 2. Shown after the dino reaches the player. ENTER restarts |
| GLUT | OpenGL Utility Toolkit. Provides the window, keyboard and timer callbacks |
| groundOffset | Vertical shift of the game objects in the desert scene (18 units) |
| hitTimer | Count of ticks of protection after a stone hit (45) |
| Immediate mode | Old OpenGL style of drawing with `glBegin`, `glVertex2f` and `glEnd` for each frame |
| Lives | Start at 3. Reaching 0 starts the chase |
| MADR | Markdown Architectural Decision Records, the ADR format used here. See [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Multi-file build | The five-module project. See [ADR-0005](../04-adr/0005-two-build-layouts.md) |
| Orthographic projection | A flat 2D view. Set with `gluOrtho2D` to 800 by 450 units |
| Parallax | Background layers that move at different speeds to show depth |
| Roshni | The playable girl. Her code is in `roshni_player.cpp` |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md) |
| Stone | An obstacle. Hitting one costs a life and two points |
| Tick | One call of `update`, every 16 ms |
