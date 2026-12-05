# ADR-0004: One module per scene or character with file-private state

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows when the choice was made.

## Context
The game has two scenes and two characters, and each one is a set of drawing and animation functions. The work was split between several people (as the lab report's task table records). Each scene needs its own scroll and timer state. Those states must not clash with each other.

## Decision
Each scene or character is one `.cpp` file with a matching header in `Header/`, for example `DreamWorld.cpp` and `Header/DreamWorld.h`. Its state is `static` in the `.cpp` file. Only the functions declared in its header are public. `main.cpp` holds the game state and the GLUT wiring, and calls the modules.

## Alternatives Considered
### Alternative 1: One large file
- **Pros**: One file to compile. No headers.
- **Cons**: Hard to divide work between people. Names can clash.
- **Why not**: (inferred) The project keeps separate files, and a single-file copy exists only as a fallback. See [ADR-0005](0005-two-build-layouts.md).

### Alternative 2: C++ classes for each scene and character
- **Pros**: Standard way to hold state and methods.
- **Cons**: More syntax for a learner. Not used anywhere in the code.
- **Why not**: The lab report says the project uses no `class` keyword and keeps module state as `static` variables, which it describes as equivalent to objects. (The report's own wording.)

### Alternative 3: Shared global state in every module
- **Pros**: Each module can read the score and lives directly.
- **Cons**: Hidden coupling. Any module can change any value.
- **Why not**: The score, lives and state sit only in `main.cpp`. The side modules receive only what they need as function arguments, such as the run speed.

## Consequences
### Positive
- A scene can change without touching the others.
- The interface of each module is its header, which is short.

### Negative
- Shared helpers (`drawRect`, `drawCircle`) are declared `extern` in each module and defined in `main.cpp`. The dependency on `main.cpp` is implicit.
- `main.cpp` still holds many roles. See [arc42 section 11](../architecture/11-risks-and-technical-debt.md).

### Risks
- Adding a new scene means editing `main.cpp` in several places. This is easy to miss.
