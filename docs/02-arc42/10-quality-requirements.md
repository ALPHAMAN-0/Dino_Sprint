# 10. Quality requirements

This section lists the quality goals as scenarios that can be checked. The scenarios describe what the code does. The measures are the constants in the source. Nothing in the repository measures run-time behaviour, so the "How checked" column says how each scenario was judged. The requirement IDs link to the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart TD
    Q["Quality of Stone Runner"]
    Q --> F["Functionality"]
    Q --> U["Usability"]
    Q --> P["Portability"]
    Q --> M["Maintainability"]
    Q --> R["Performance efficiency"]
    F --> F1["QS-01 Stone hit rules"]
    F --> F2["QS-02 Dino chase"]
    F --> F3["QS-03 Speed rule"]
    U --> U1["QS-04 Start prompt"]
    P --> P1["QS-05 Builds on macOS and Windows"]
    M --> M1["QS-06 One module per scene or character"]
    R --> R1["QS-07 Logic runs on a 16 ms tick"]
```

## Quality scenarios

| ID | Quality | Scenario (source, stimulus, response) | Measure in code | How checked | Related requirement |
|----|---------|---------------------------------------|-----------------|-------------|---------------------|
| QS-01 | Functionality | The runner hits a stone while not protected. Lives drop by one and the score drops by two, not below zero | Lives minus 1. Score minus 2, floor 0. Protection of 45 ticks | Verified by reading `checkStones` | FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Functionality | Lives reach zero. The dino moves 4 units per tick until its x reaches 200. The game then shows GAME OVER | `dinoChase` step 4, end at x 200 | Verified by reading `dinoChase` and `animateGame` | FR-09 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Functionality | Speed rises with score and stops at a cap | `runSpeed` is 3 plus 0.25 times score, capped at 8 | Verified by reading `animateGame` | FR-08 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Usability | A new player sees how to start and how to jump | Prompt text in the start state: "Press ENTER to Start", "Press SPACE to Jump" | Verified by reading `drawGameUI` | FR-11 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Portability | The same sources compile on macOS and on Windows with GLUT | `#ifdef _WIN32` in each module. Build instructions in the course guide | Unverified. Not built in these docs | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Maintainability | A new scene or character is one new `.cpp` and `.h` pair plus wiring in `main.cpp` | Module layout in `Header/` and `main.cpp` | Verified by reading the layout (inferred) | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Performance efficiency | Animation and game logic advance by one step per timer tick, aiming at 16 ms | `glutTimerFunc(16, update, 0)` | Unverified. No frame-time measure exists | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Notes

- A slow tick slows the game, because every movement is per tick. See [section 8](08-crosscutting-concepts.md#timing).
- The quality goals are listed in [section 1](01-introduction-and-goals.md#quality-goals).
- Target not defined: the repository sets no frame-rate target and no window-size target beyond the constants above.

**Evidence:** `main.cpp` (`checkStones`, `animateGame`, `drawGameUI`, `update`), `dragon.cpp` (`dinoChase`), `roshni_player.cpp`, `Header/`, `doc/README_CodeBlocks_Windows.md`
