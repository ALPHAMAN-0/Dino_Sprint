# ADR-0005: Keep a multi-file build and a single-file build

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows when the choice was made.

## Context
The project has five `.cpp` files and four headers. Code::Blocks on Windows needs a project file that lists them. Some users may find the multi-file setup hard to build. The Windows guide says so and provides a fallback. The repository has no build script, so the documented commands are the only build instructions.

## Decision
The multi-file layout is the main build. It is set up in `StoneRunner.cbp`, with the headers in `Header/`. A single-file copy, `allInOne.cpp`, with its own project `StoneRunner_AllInOne.cbp`, is kept as a fallback.

## Alternatives Considered
### Alternative 1: Single file only
- **Pros**: One file. No include paths.
- **Cons**: Hard to read and to divide work on. Every change touches one large file.
- **Why not**: (inferred) The multi-file project is the one the course guide calls the real structure.

### Alternative 2: Build script or CMake
- **Pros**: One command on all platforms.
- **Cons**: Another tool to maintain. The Code::Blocks projects would still need upkeep.
- **Why not**: Not discussed in the repository. No script exists. (inferred)

## Consequences
### Positive
- Two ways to build on Windows, with a fallback that needs no configuration.
- The macOS command in the guide needs one include path (`-IHeader`) and two frameworks.

### Negative
- The two layouts hold duplicate code. `allInOne.cpp` renames some functions, for example `drawHellSky`, so the two copies differ in names.

### Risks
- The copies can drift. A fix in one may be missing from the other. See [arc42 section 11](../architecture/11-risks-and-technical-debt.md), item R-08.
