# ADR-0002: Use C++ with OpenGL immediate mode and GLUT

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows when the choice was made.

## Context
The project is a small 2D game that has to open a window, read the keyboard and run a frame loop. It has to build on macOS and Windows with little setup. The lab report states that the aim is to practise OpenGL primitives and GLUT callbacks. Every module uses the same old OpenGL calls, `glBegin`, `glVertex2f` and `glEnd`, and the same GLUT callbacks.

## Decision
We write the game in C++ with OpenGL immediate-mode calls. We drive it from GLUT callbacks: `glutDisplayFunc`, `glutKeyboardFunc` and `glutTimerFunc`, with a 16 ms timer for the game tick.

## Alternatives Considered
### Alternative 1: A 2D game library such as SDL or SFML
- **Pros**: Sprites, sound and input in one package. Modern rendering.
- **Cons**: One more dependency to install on each platform. Not needed for shapes only.
- **Why not**: (inferred) The lab report aims at OpenGL primitives and no external libraries.

### Alternative 2: Modern OpenGL with shaders
- **Pros**: Current API. Not deprecated on macOS.
- **Cons**: More setup code for a small program. Harder for a learner to follow.
- **Why not**: (inferred) The code is written in the GL 1.1 style, with immediate-mode calls throughout.

### Alternative 3: A browser canvas game in JavaScript
- **Pros**: Runs in any browser. No compiler needed.
- **Cons**: The repository is entirely C++.
- **Why not**: (inferred) The language and the course context point to C++.

## Consequences
### Positive
- Few dependencies. Only GLUT (or freeglut) and OpenGL.
- The whole game runs in one timer-driven loop that is easy to read.

### Negative
- GLUT and the immediate-mode API are old. The fixed 800 by 450 projection has no resize handler.
- The timer sets the pace. Slow frames slow the game.

### Risks
- GLUT is no longer developed. The macOS GLUT framework may be removed in a future system release. (inferred)
