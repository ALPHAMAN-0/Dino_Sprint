# ADR-0003: Draw all art in code and load no asset files

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows when the choice was made.

## Context
The lab report states that the project relies on no external image or texture assets. Every visual element, from the sky to the characters, is built from OpenGL polygons and lines. The module sources read do not load any image, sound or font file. The `report_images/` folder holds screenshots for the report. The game does not use them. Text uses GLUT's built-in bitmap and stroke fonts.

## Decision
We draw every shape in code. We load no image, sound or font file at run time.

## Alternatives Considered
### Alternative 1: PNG sprites or texture atlases
- **Pros**: Artists can change the look without code changes. Detailed art is easier.
- **Cons**: Needs an image loader, file paths that differ per platform, and a way to ship the files.
- **Why not**: (inferred) The lab report sets the aim of building everything from primitives.

### Alternative 2: Sound and music files
- **Pros**: Adds feedback for jumps and hits.
- **Cons**: Needs an audio library.
- **Why not**: The lab report lists sound as out of scope (section 5). Not implemented.

## Consequences
### Positive
- No asset files to ship or to misplace. The repository stays small.
- Each shape is a function that can be read and changed in code.

### Negative
- Art changes need code edits and a rebuild.
- Visual detail is limited to what can be written as polygons.

### Risks
- Code-drawn scenes are hard to review as images. The screenshots in `report_images/` are the only visual record, and they can drift from the code.
