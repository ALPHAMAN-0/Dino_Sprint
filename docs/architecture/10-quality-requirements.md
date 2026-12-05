# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality of Stone Runner"]
    Q --> F["Functionality"]
    Q --> U["Usability"]
    Q --> P["Portability"]
    Q --> M["Maintainability"]
    Q --> R["Performance"]
    F --> F1["Scenes and runner work together"]
    F --> F2["Collisions and score follow the rules"]
    U --> U1["Prompts shown on screen"]
    P --> P1["Builds on macOS and Windows"]
    M --> M1["One module per scene or character"]
    R --> R1["Logic runs on a 16 ms tick"]
```

## Quality scenarios

The scenarios describe what the code does. Measures are the constants in the source. Nothing in the repository measures run-time behaviour. Status shows whether the scenario could be checked by reading the code.

| ID | Quality | Scenario | Measure in code | Source | Status |
|----|---------|----------|-----------------|--------|--------|
| QS-01 | Functionality | The runner hits a stone while not protected. Lives drop by one and the score drops by two, not below zero | Lives minus 1. Score minus 2, floor 0. Protection of 45 ticks | `main.cpp` (`checkStones`) | Verified by reading |
| QS-02 | Functionality | Lives reach zero. The dino moves 4 units per tick until its x reaches 200. The game then shows GAME OVER | `dinoChase` step 4, end at 200 | `dragon.cpp`, `main.cpp` (`animateGame`) | Verified by reading |
| QS-03 | Functionality | Speed rises with score and stops at a cap | `runSpeed` is 3 plus 0.25 times score, capped at 8 | `main.cpp` (`animateGame`) | Verified by reading |
| QS-04 | Usability | A new player sees how to start and how to jump | Prompt text in the start state | `main.cpp` (`drawGameUI`) | Verified by reading |
| QS-05 | Portability | The same sources compile on macOS and on Windows with GLUT | `#ifdef _WIN32` in each module. Build instructions in the course guide | `doc/README_CodeBlocks_Windows.md` | Unverified. Not built in this review |
| QS-06 | Maintainability | A new scene or character is added as one new `.cpp` and `.h` pair plus wiring in `main.cpp` | Module layout | `Header/`, `main.cpp` | Verified by reading (inferred from the layout) |
| QS-07 | Performance | Animation and game logic advance by one step per timer tick, aiming at 16 ms | `glutTimerFunc(16, update, 0)` | `main.cpp` (`update`) | Unverified. No frame-time measure exists |

## Notes

- A slow tick slows the game, because every movement is per tick. See [section 8](08-crosscutting-concepts.md).
- The quality goals are listed in [section 1](01-introduction-and-goals.md).
