# Requirements Traceability Matrix

This matrix traces each requirement of Stone Runner to its design, its code and its tests. The requirements come from two written sources and from the behaviour the code clearly implements. The sources are `doc/Stone_Runner_Lab_Report.md` (objectives, scope, controls and game states) and `doc/README_CodeBlocks_Windows.md` (controls and build targets). Requirements the code shows but no document states are marked `Inferred from code`. The matrix was traced against the code at commit 5f90cc0 on 2026-12-06. It was migrated from the 2026-12-05 version, and the IDs are unchanged.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

**Verification:** no automated test exists in the repository, so every row shows `None (no automated test)`. The tests column is not a claim that anything passes: this review never builds or runs the game.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The menu lets the player choose a scene with keys 1 and 2 | `doc/Stone_Runner_Lab_Report.md` (section 5) | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-module-per-scene-and-character.md) | `main.cpp` | None (no automated test) | Implemented |
| FR-02 | Keys 3 and 4 show the dino and the runner on their own | `doc/Stone_Runner_Lab_Report.md` (sections 5 and 6.4 to 6.5), `doc/README_CodeBlocks_Windows.md` (controls) | [arc42 §5](../02-arc42/05-building-block-view.md) | `dragon.cpp`, `roshni_player.cpp` (drawing exists, no key handling) | None (no automated test) | Not implemented |
| FR-03 | The grass scene scrolls with parallax layers while a run is active | `doc/Stone_Runner_Lab_Report.md` (section 5) | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-procedural-art-no-assets.md) | `DreamWorld.cpp` | None (no automated test) | Implemented |
| FR-04 | The desert scene runs the same game as the grass scene | `doc/Stone_Runner_Lab_Report.md` (section 5) | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-module-per-scene-and-character.md) | `DreamHell.cpp`, `main.cpp` | None (no automated test) | Partial |
| FR-05 | SPACE makes the runner jump, and only while a run is active | `doc/Stone_Runner_Lab_Report.md` (section 5), `doc/README_CodeBlocks_Windows.md` (controls) | [arc42 §6](../02-arc42/06-runtime-view.md#scenario-2-jump) | `roshni_player.cpp`, `main.cpp` | None (no automated test) | Implemented |
| FR-06 | Touching a coin adds one point | `doc/Stone_Runner_Lab_Report.md` (sections 5 and 7.1) | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#score-lives-and-speed) | `main.cpp` | None (no automated test) | Implemented |
| FR-07 | Hitting a stone costs one life and two points. The score never goes below zero. A short protection window follows | `doc/Stone_Runner_Lab_Report.md` (section 5) | [arc42 §6](../02-arc42/06-runtime-view.md#scenario-3-stone-hit-caught-game-over), [arc42 §8](../02-arc42/08-crosscutting-concepts.md#score-lives-and-speed) | `main.cpp` | None (no automated test) | Implemented |
| FR-08 | The running speed rises with score, up to a cap | `doc/Stone_Runner_Lab_Report.md` (section 5) | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#score-lives-and-speed) | `main.cpp` | None (no automated test) | Implemented |
| FR-09 | When lives reach zero, the dino chases the runner. The game then shows GAME OVER | `doc/Stone_Runner_Lab_Report.md` (sections 5 and 6.6) | [arc42 §6](../02-arc42/06-runtime-view.md#scenario-3-stone-hit-caught-game-over) | `main.cpp`, `dragon.cpp` | None (no automated test) | Implemented |
| FR-10 | ENTER starts or restarts a run, M returns to the menu and ESC exits | `doc/README_CodeBlocks_Windows.md` (controls), `doc/Stone_Runner_Lab_Report.md` (section 5) | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#input) | `main.cpp` | None (no automated test) | Implemented |
| FR-11 | A HUD shows the score and the lives, and the start and game over prompts | `doc/Stone_Runner_Lab_Report.md` (section 6.2 figure captions) | [arc42 §5](../02-arc42/05-building-block-view.md) | `main.cpp` | None (no automated test) | Implemented |
| FR-12 | A coin that leaves the screen on the left comes back on the right at a random height | `Inferred from code` | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#randomness) | `main.cpp` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Game logic and animation advance on a 16 ms timer tick | `Inferred from code` | [arc42 §10 QS-07](../02-arc42/10-quality-requirements.md#quality-scenarios), [ADR-0002](../04-adr/0002-cpp-opengl-glut.md) | `main.cpp` | None (no automated test) | Unverified |
| NFR-02 | The game builds with GLUT on macOS and with freeglut on Windows | `doc/README_CodeBlocks_Windows.md` (cross-platform note) | [arc42 §7](../02-arc42/07-deployment-view.md), [ADR-0005](../04-adr/0005-two-build-layouts.md) | `StoneRunner.cbp`, `StoneRunner_AllInOne.cbp`, `main.cpp` | None (no automated test) | Unverified |
| NFR-03 | No image, sound or font file is needed at run time | `doc/Stone_Runner_Lab_Report.md` (section 4) | [ADR-0003](../04-adr/0003-procedural-art-no-assets.md) | `main.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp` | None (no automated test) | Implemented |
| NFR-04 | Each scene or character keeps its state private and exposes only the functions in its header | `doc/Stone_Runner_Lab_Report.md` (section 7) | [ADR-0004](../04-adr/0004-module-per-scene-and-character.md), [arc42 §5](../02-arc42/05-building-block-view.md) | `Header/DreamWorld.h`, `Header/DreamHell.h`, `Header/dragon.h`, `Header/roshni_player.h` | None (no automated test) | Implemented |
| NFR-05 | The game keeps no state between runs and saves no high scores | `doc/Stone_Runner_Lab_Report.md` (section 5), `Inferred from code` | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#error-handling-logging-and-persistence) | `main.cpp` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 17 (12 FR, 5 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 13 / 1 / 1 / 2 / 0 |

New IDs added in this migration: FR-12 and NFR-05. No ID was renumbered or removed.

## Gaps

- **No automated test:** all 17 rows. No test file, test folder or test framework exists.
- **Stated but not implemented:** FR-02 (the lab report and the Windows guide describe previews on keys 3 and 4; `main.cpp` shows only two options).
- **Partial:** FR-04 (collision boxes do not follow the desert ground offset, see [arc42 R-04](../02-arc42/11-risks-and-technical-debt.md)).
- **Not verified in this review:** NFR-01 and NFR-02 need a run or a build on each platform. This review was static only. NFR-01 cannot be judged without a frame-time measure.
- **Known defect next to a requirement:** the dino's legs do not animate during the chase. The lab report lists this as future work ([arc42 R-05](../02-arc42/11-risks-and-technical-debt.md)). It does not change a numbered requirement.
- **Not a numbered requirement:** a window resize handler. The lab report lists it as future work ([arc42 R-07](../02-arc42/11-risks-and-technical-debt.md)).
