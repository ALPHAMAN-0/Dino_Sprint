# arc42: architecture of Stone Runner

Stone Runner is a single-player 2D endless-runner game in one desktop window. It is written in C++ with OpenGL immediate-mode calls and GLUT for the window, the keyboard and a 16 ms timer. The program is one executable built from five source files (`main.cpp` plus four scene and character modules) and four headers in `Header/`. It draws all art in code, reads no files at run time, and keeps its state in memory only.

This folder follows the [arc42](https://arc42.org) template: one file per section, twelve sections in all. The diagrams live once in [C4 model](../03-c4-model/README.md), and the decisions live in the [ADR index](../04-adr/README.md). The requirements are in the [RTM](../05-rtm/README.md).

| § | Section | Summary |
|---|---------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The game, its key features, four quality goals and the stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Immediate-mode OpenGL, GLUT or freeglut, a fixed 800 by 450 canvas, no assets, no network |
| 3 | [Context and scope](03-context-and-scope.md) | The player, GLUT, OpenGL and the system clock, and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | How each goal is met, with links to the ADRs |
| 5 | [Building block view](05-building-block-view.md) | The five modules, the parts of `main.cpp` and the other sources in the repository |
| 6 | [Runtime view](06-runtime-view.md) | Starting a run, jumping, a stone hit with the dino chase, and the frame loop |
| 7 | [Deployment view](07-deployment-view.md) | Built by hand on macOS or in Code::Blocks on Windows. No server, no pipeline |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Keyboard input, game states, timing, collisions, score, speed and randomness |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The index of the five ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality tree and seven scenarios, each marked by how it was checked |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Missing keys 3 and 4, collision offset, no tests, duplicated sources, a committed binary |
| 12 | [Glossary](12-glossary.md) | Game terms, character names and the acronyms used in these docs |

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md), [§4](04-solution-strategy.md) and [§5](05-building-block-view.md), then [Level 2 of the C4 model](../03-c4-model/02-container.md).

**Evidence:** `main.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp`, `Header/`, `StoneRunner.cbp`
