# Requirements traceability matrix

Backfilled from the code on 2026-12-05. The repository has no requirements file and no issue tracker export.

## 1. Sources and status legend

**Sources.** Requirements come from two places:

- `doc/Stone_Runner_Lab_Report.md`: objectives, scope and controls (sections 4, 5, 6.2 and 7).
- `doc/README_CodeBlocks_Windows.md`: the controls table and the build targets.

NFR-01 is `Inferred from code`. It is a behaviour that the code shows but no document states.

**Status legend.**

| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says. Checked by reading the code |
| `Partial` | The code does part of it, or has a known defect against it |
| `Not implemented` | Described in a document but missing in the code |
| `Unverified` | Cannot be judged by reading the code (for example, a build on another platform, or a frame time) |

**Verification.** No automated test exists in the repository. Every row shows `None (no automated test)`.

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The menu lets the player choose a scene with keys 1 and 2 | `doc/Stone_Runner_Lab_Report.md` (section 5) | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-module-per-scene-and-character.md) | `main.cpp` | None (no automated test) | Implemented |
| FR-02 | Keys 3 and 4 show the dino and the runner on their own | `doc/Stone_Runner_Lab_Report.md` (sections 5 and 6.4 to 6.5), `doc/README_CodeBlocks_Windows.md` (controls) | [§5](../architecture/05-building-block-view.md) | `dragon.cpp`, `roshni_player.cpp` (drawing exists, no key handling) | None (no automated test) | Not implemented |
| FR-03 | The grass scene scrolls with parallax layers while a run is active | `doc/Stone_Runner_Lab_Report.md` (section 5) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-procedural-art-no-assets.md) | `DreamWorld.cpp` | None (no automated test) | Implemented |
| FR-04 | The desert scene runs the same game as the grass scene | `doc/Stone_Runner_Lab_Report.md` (section 5) | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-module-per-scene-and-character.md) | `DreamHell.cpp`, `main.cpp` | None (no automated test) | Partial. Collision boxes ignore the 18-unit ground offset that drawing applies ([arc42 R-03](../architecture/11-risks-and-technical-debt.md)) |
| FR-05 | SPACE makes the runner jump, and only while a run is active | `doc/Stone_Runner_Lab_Report.md` (section 5), `doc/README_CodeBlocks_Windows.md` (controls) | [§6](../architecture/06-runtime-view.md) | `roshni_player.cpp`, `main.cpp` | None (no automated test) | Implemented |
| FR-06 | Touching a coin adds one point | `doc/Stone_Runner_Lab_Report.md` (sections 5 and 7.1) | [§8](../architecture/08-crosscutting-concepts.md) | `main.cpp` | None (no automated test) | Implemented |
| FR-07 | Hitting a stone costs one life and two points. The score never goes below zero. A short protection window follows | `doc/Stone_Runner_Lab_Report.md` (section 5) | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `main.cpp` | None (no automated test) | Implemented |
| FR-08 | The running speed rises with score, up to a cap | `doc/Stone_Runner_Lab_Report.md` (section 5) | [§8](../architecture/08-crosscutting-concepts.md) | `main.cpp` | None (no automated test) | Implemented |
| FR-09 | When lives reach zero, the dino chases the runner. The game then shows GAME OVER | `doc/Stone_Runner_Lab_Report.md` (sections 5 and 6.6) | [§6](../architecture/06-runtime-view.md) | `main.cpp`, `dragon.cpp` | None (no automated test) | Implemented |
| FR-10 | ENTER starts or restarts a run, M returns to the menu and ESC exits | `doc/README_CodeBlocks_Windows.md` (controls), `doc/Stone_Runner_Lab_Report.md` (section 5) | [§8](../architecture/08-crosscutting-concepts.md) | `main.cpp` | None (no automated test) | Implemented |
| FR-11 | A HUD shows the score and the lives, and the start and game over prompts | `doc/Stone_Runner_Lab_Report.md` (section 6.2 figure captions) | [§5](../architecture/05-building-block-view.md) | `main.cpp` | None (no automated test) | Implemented |
| NFR-01 | Game logic and animation advance on a 16 ms timer tick | `Inferred from code` | [§10 QS-07](../architecture/10-quality-requirements.md), [ADR-0002](../adr/0002-cpp-opengl-glut.md) | `main.cpp` | None (no automated test) | Unverified. No frame-time measure exists |
| NFR-02 | The game builds with GLUT on macOS and with freeglut on Windows | `doc/README_CodeBlocks_Windows.md` (cross-platform note) | [§7](../architecture/07-deployment-view.md), [ADR-0005](../adr/0005-two-build-layouts.md) | `StoneRunner.cbp`, `StoneRunner_AllInOne.cbp`, `main.cpp` | None (no automated test) | Unverified. Not built in this review |
| NFR-03 | No image, sound or font file is needed at run time | `doc/Stone_Runner_Lab_Report.md` (section 4) | [ADR-0003](../adr/0003-procedural-art-no-assets.md) | `main.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp` | None (no automated test) | Implemented |
| NFR-04 | Each scene or character keeps its state private and exposes only the functions in its header | `doc/Stone_Runner_Lab_Report.md` (section 7) | [ADR-0004](../adr/0004-module-per-scene-and-character.md), [§5](../architecture/05-building-block-view.md) | `Header/DreamWorld.h`, `Header/DreamHell.h`, `Header/dragon.h`, `Header/roshni_player.h` | None (no automated test) | Implemented |

## 3. Coverage summary

- Requirements: 15 in total. 11 functional (FR) and 4 non-functional (NFR).
- With automated tests: 0 of 15.
- Status: 11 `Implemented`, 1 `Partial` (FR-04), 1 `Not implemented` (FR-02), 2 `Unverified` (NFR-01, NFR-02).

## 4. Gaps

**Requirements without tests.** All 15 rows. No test file, test folder or test framework exists.

**Documented features missing from the code.**

- Keys 3 and 4 (dino and runner previews). Described in the lab report (section 5) and in the controls table of the Windows guide. The menu in `main.cpp` shows only two options. See FR-02.
- A window resize handler. The lab report (section 11) lists it as future work. Not a numbered requirement here.

**Known defects against documented behaviour.**

- FR-04: collision boxes do not follow the desert ground offset. See [arc42 R-03](../architecture/11-risks-and-technical-debt.md).
- The dino's legs do not animate during the chase. The lab report (section 11) lists this as future work. See [arc42 R-04](../architecture/11-risks-and-technical-debt.md).

**Not verified in this review.**

- NFR-01 and NFR-02. Both need a run or a build on each platform. The review was static only.
