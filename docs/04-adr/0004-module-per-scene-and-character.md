---
status: accepted
date: 2026-08-31
decision-makers: project maintainers
---

# One module per scene or character, with file-private state

## Context and Problem Statement

The game has two scenes and two characters, and each one is a set of drawing and animation functions with its own scroll and timer state. The work was split between several people, as the lab report's task table records. How should the code be divided so that the scenes and characters do not interfere with each other?

## Decision Drivers

* Several people change different parts of the game
* Each scene needs its own scroll and timer state, and the states must not clash
* A reader should find each scene or character in one place

## Considered Options

* One `.cpp` and `.h` pair per scene or character, with `static` state (chosen)
* One large file
* C++ classes for each scene and character
* Shared global state in every module

## Decision Outcome

Chosen option: "One `.cpp` and `.h` pair per scene or character, with `static` state", because it lets a scene change without touching the others, and the header is the short, only interface of each module. Game state stays in `main.cpp`.

### Consequences

* Good, because a scene can change without touching the others.
* Good, because the interface of each module is its header, which is short.
* Bad, because shared helpers (`drawRect`, `drawCircle`) are declared `extern` in each module and defined in `main.cpp`, so the dependency on `main.cpp` is implicit.
* Bad, because `main.cpp` still holds many roles. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).
* Bad, because adding a new scene means editing `main.cpp` in several places, which is easy to miss.

### Confirmation

Four headers in `Header/` declare the public functions, and the matching `.cpp` files keep their state `static` (for example `dinoX` in `dragon.cpp` and `playerY` in `roshni_player.cpp`). The check is a code review: a new module follows the same pair-and-header pattern.

## Pros and Cons of the Options

### One large file

* Good, because there is one file to compile and no headers.
* Bad, because it is hard to divide work between people, and names can clash.
* Neutral, because a single-file copy exists only as a fallback. See [ADR-0005](0005-two-build-layouts.md).

### C++ classes for each scene and character

* Good, because classes are the standard way to hold state and methods.
* Bad, because they add syntax for a learner, and no class is used in the code.
* Neutral, because the lab report says the project keeps module state as `static` variables, which it describes as equivalent to objects (the report's own wording).

### Shared global state in every module

* Good, because each module can read the score and lives directly.
* Bad, because the coupling is hidden, and any module can change any value.
* Neutral, because the score, lives and state sit only in `main.cpp`. The side modules receive only what they need as arguments, such as the run speed.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Header/DreamWorld.h`, `Header/DreamHell.h`, `Header/dragon.h`, `Header/roshni_player.h`, `main.cpp`, `dragon.cpp`. The header and module layout first appears in fab167f (2026-08-31). A July 2026 precursor with `src/` modules (62ed883, 2026-07-03) came before it. The original reasoning was not recorded; points marked (inferred) are reconstructed.
