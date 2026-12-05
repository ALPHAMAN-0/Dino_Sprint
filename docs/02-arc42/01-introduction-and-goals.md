# 1. Introduction and goals

This section says what the game does, what matters most in its design, and who uses it.

## Requirements overview

Stone Runner is a small 2D endless-runner game. The player's character, Roshni, runs to the right. The player presses SPACE to jump over stones and collects coins. A second character, the dino, chases the player once all lives are gone. The lab report states the goal: build a playable game with only OpenGL immediate-mode primitives and GLUT, and no external assets ([lab report, section 4](../../doc/Stone_Runner_Lab_Report.md)).

Key features:

- A menu that opens first. Keys 1 and 2 choose a scene (`main.cpp`).
- DreamWorld, a grass scene with parallax layers (`DreamWorld.cpp`).
- DreamHell, a desert scene with cacti, skulls and tumbleweeds (`DreamHell.cpp`).
- A playable runner with running legs and a jump arc (`roshni_player.cpp`).
- A dino that sprints at the player after game over (`dragon.cpp`).
- Coins (+1 point), stones (-1 life and -2 points), a score and a lives HUD (`main.cpp`).
- Keys ENTER (start or restart), SPACE (jump), M (menu) and ESC (exit).

The full list of requirements, with IDs, status and tests, is in the [RTM](../05-rtm/README.md#functional-requirements).

The lab report also describes previews of the dino and the runner on keys 3 and 4. The current code does not handle these keys. See [section 11](11-risks-and-technical-debt.md) and requirement FR-02 in the [RTM](../05-rtm/README.md#functional-requirements).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Usability | Playable, readable gameplay: clear prompts on screen, a short protection window after a hit, and a speed that rises with score (inferred from the code) | FR-07, FR-08, FR-11 |
| 2 | Portability | Runs on macOS and Windows. `#ifdef _WIN32` picks the GLUT header in each module, and two Code::Blocks projects exist | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Maintainability | Easy to change one scene or character: one `.cpp` and `.h` pair per scene or character, with file-private state ([ADR-0004](../04-adr/0004-module-per-scene-and-character.md)) | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Portability | No external assets: all art is drawn in code, so there are no files to ship ([ADR-0003](../04-adr/0003-procedural-art-no-assets.md)) | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Player | Runs the game with a keyboard and expects clear prompts and fair collisions |
| Maintainer | Changes the code: adds a scene, fixes a bug, keeps the two build layouts in step. The lab report credits a student group for each module (inferred: this is a course project) |
| Course reviewer | Reads the lab report and checks the code against it (inferred from the layout of `doc/`) |

**Evidence:** `main.cpp` (menu, keys, HUD), `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp`, `doc/Stone_Runner_Lab_Report.md` (sections 4 and 5)
