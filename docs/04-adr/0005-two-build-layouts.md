---
status: accepted
date: 2026-08-31
decision-makers: project maintainers
---

# Keep a multi-file build and a single-file build

## Context and Problem Statement

The project has five `.cpp` files and four headers. Code::Blocks on Windows needs a project file that lists them, and some users may find a multi-file setup hard to build. The repository has no build script, so the documented commands are the only build instructions. How should the project be laid out so that it builds on both platforms?

## Decision Drivers

* A project file that Code::Blocks can open on Windows
* A build command that works on macOS with the system frameworks
* A fallback for users who cannot set up include paths

## Considered Options

* Multi-file build as the main build, plus a single-file copy as a fallback (chosen)
* Single file only
* A build script or CMake

## Decision Outcome

Chosen option: "Multi-file build as the main build, plus a single-file copy as a fallback", because the multi-file layout is the structure the course guide describes, and the single file gives Windows users a build that needs no include path.

### Consequences

* Good, because there are two ways to build on Windows, and the fallback needs no configuration.
* Good, because the macOS command in the build guide needs one include path (`-IHeader`) and two frameworks.
* Bad, because the two layouts hold duplicate code. `allInOne.cpp` renames some functions, for example `drawHellSky`, so the copies differ in names.
* Bad, because the copies can drift. A fix in one may be missing from the other. See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), item R-08.

### Confirmation

`StoneRunner.cbp` lists the five modules and sets `Header` as the include directory. `StoneRunner_AllInOne.cbp` builds `allInOne.cpp` alone. The macOS command in `doc/README_CodeBlocks_Windows.md` names the same five files with `-IHeader`.

## Pros and Cons of the Options

### Single file only

* Good, because there is one file and no include paths.
* Bad, because one large file is hard to read and to divide between people, and every change touches it.
* Neutral, because the multi-file project is the one the course guide calls the real structure (inferred).

### A build script or CMake

* Good, because one command works on all platforms.
* Bad, because it is one more tool to maintain, and the Code::Blocks projects would still need upkeep.
* Neutral, because the repository has no build script now. A Makefile existed in July 2026 (d00994c) and was removed in 2386d26 (inferred reason: not recorded).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `StoneRunner.cbp`, `StoneRunner_AllInOne.cbp`, `allInOne.cpp`, `doc/README_CodeBlocks_Windows.md`. The two Code::Blocks projects first appear in 5c18a0a and `allInOne.cpp` in fc97d8e (both 2026-08-31). The original reasoning was not recorded; points marked (inferred) are reconstructed.
