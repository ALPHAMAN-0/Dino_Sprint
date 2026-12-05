---
status: accepted
date: 2026-08-31
decision-makers: project maintainers
---

# Draw all art in code and load no asset files

## Context and Problem Statement

The lab report states that the project uses no external image or texture assets. Every visual element, from the sky to the characters, is built from OpenGL polygons and lines. Early versions of the project kept an `assets/` folder with a PNG background, so the question is whether the game should load art files at all.

## Decision Drivers

* No asset files to ship or to misplace
* Scope set by the lab report (no external art, sound or font files)
* Every shape should be readable in code

## Considered Options

* Draw every shape in code, load no files (chosen)
* PNG sprites or texture atlases
* Sound and music files

## Decision Outcome

Chosen option: "Draw every shape in code, load no files", because it meets the lab report's scope, needs no image loader or per-platform file paths, and keeps the repository small.

### Consequences

* Good, because there are no asset files to ship, and the repository stays small.
* Good, because each shape is a function that can be read and changed in code.
* Bad, because art changes need code edits and a rebuild.
* Bad, because visual detail is limited to what can be written as polygons.
* Bad, because code-drawn scenes are hard to review as images. The screenshots in `report_images/` are the only visual record, and they can drift from the code.

### Confirmation

No module opens an image, sound or font file. The modules read no file at run time, so a search for file-loading calls in the sources finds none (checked by reading `main.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp` and `roshni_player.cpp`).

## Pros and Cons of the Options

### PNG sprites or texture atlases

* Good, because artists can change the look without code changes.
* Bad, because it needs an image loader, file paths that differ per platform, and a way to ship the files.
* Neutral, because the lab report sets the aim of building everything from primitives.

### Sound and music files

* Good, because sound gives feedback for jumps and hits.
* Bad, because it needs an audio library.
* Neutral, because the lab report lists sound as out of scope (section 5), and sound is not implemented.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `main.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp`, `report_images/`. The git evidence: the July 2026 code kept `assets/background.png` (62ed883, 2026-07-03), and the asset files were removed in 2386d26 ("Clear all files", 2026-08-31). The date above is that removal. The original reasoning was not recorded; points marked (inferred) are reconstructed. The lab report is `../../doc/Stone_Runner_Lab_Report.md`.
