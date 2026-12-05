---
status: accepted
date: 2026-07-03
decision-makers: project maintainers
---

# Use C++ with OpenGL immediate mode and GLUT

## Context and Problem Statement

The game has to open a window, read the keyboard and run a frame loop, and it has to build on macOS and Windows with little setup. Every module uses the same old OpenGL calls (`glBegin`, `glVertex2f`, `glEnd`) and the same GLUT callbacks. Which language, graphics API and window toolkit should it use?

## Decision Drivers

* Little setup on macOS and Windows
* Practise OpenGL primitives and GLUT callbacks, the aim stated in the lab report
* A small code base that one reader can follow

## Considered Options

* C++ with OpenGL immediate mode and GLUT
* A 2D game library such as SDL or SFML
* Modern OpenGL with shaders
* A browser canvas game in JavaScript

## Decision Outcome

Chosen option: "C++ with OpenGL immediate mode and GLUT", because it needs only GLUT (or freeglut) and OpenGL, it matches the aim of the lab report, and the whole frame loop fits in a few callbacks.

### Consequences

* Good, because there are few dependencies: GLUT or freeglut and OpenGL.
* Good, because the whole game runs in one timer-driven loop that is easy to read.
* Bad, because GLUT and immediate-mode OpenGL are old, and the fixed 800 by 450 projection has no resize handler.
* Bad, because the timer sets the pace, so slow frames slow the game.
* Bad, because GLUT is no longer developed, and the macOS GLUT framework may be removed in a future system release (inferred).

### Confirmation

`main.cpp` registers `glutDisplayFunc`, `glutKeyboardFunc` and `glutTimerFunc(16, update, 0)`. The scene and character modules draw only with `glBegin` and `glEnd` blocks. A switch to another toolkit or graphics API needs a new ADR.

## Pros and Cons of the Options

### A 2D game library such as SDL or SFML

* Good, because sprites, sound and input come in one package (inferred).
* Bad, because it adds one more dependency to install on each platform.
* Neutral, because the game needs only shapes, so the extra features are not used.

### Modern OpenGL with shaders

* Good, because it is the current API style (inferred).
* Bad, because a small program needs more setup code, and it is harder for a learner to follow (inferred).

### A browser canvas game in JavaScript

* Good, because it runs in any browser and needs no compiler (inferred).
* Bad, because the repository is entirely C++.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `main.cpp`, `dragon.cpp`, `roshni_player.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `StoneRunner.cbp`. The first commit with GLUT calls is 217f08e (2026-07-03). The original reasoning was not recorded; points marked (inferred) are reconstructed. The lab report states the aim in [section 4](../../doc/Stone_Runner_Lab_Report.md).
