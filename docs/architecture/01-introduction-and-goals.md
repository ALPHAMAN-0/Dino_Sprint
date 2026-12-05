# 1. Introduction and goals

## Purpose

Stone Runner is a small 2D endless-runner game. The player's character, Roshni, runs to the right. The player presses SPACE to jump over stones and collects coins. A second character, the dino, chases the player when all lives are gone. The objective is stated in [the lab report](../../doc/Stone_Runner_Lab_Report.md) (sections 4 and 5): build a complete playable game with only OpenGL immediate-mode primitives and GLUT, without external assets.

## Key features

- A menu that opens first. Keys 1 and 2 choose a scene (`main.cpp`).
- DreamWorld, a grass scene with parallax layers (`DreamWorld.cpp`).
- DreamHell, a desert scene with cacti, skulls and tumbleweeds (`DreamHell.cpp`).
- A playable runner with running legs and a jump arc (`roshni_player.cpp`).
- A dino antagonist that sprints to the player after game over (`dragon.cpp`).
- Coins (+1 point), stones (-1 life, -2 points), a score and a lives HUD (`main.cpp`).
- Keys ENTER (start or restart), SPACE (jump), M (menu) and ESC (exit).

The lab report also describes previews of the dino and the runner on keys 3 and 4. The current code does not handle these keys. See [section 11](11-risks-and-technical-debt.md) and the [traceability matrix](../requirements/traceability-matrix.md).

## Quality goals

| Priority | Goal | Why, as visible in the code |
|----------|------|-----------------------------|
| 1 | Playable, readable gameplay | Clear prompts on screen, a short invulnerability window after a hit, and a speed that rises with score |
| 2 | Runs on macOS and Windows | `#ifdef _WIN32` selects the GLUT header in each module. Two Code::Blocks projects exist |
| 3 | No external assets | All art is drawn in code. No file loading appears in the module sources |
| 4 | Easy to change one scene or character | One `.cpp` and `.h` pair per scene or character, with file-private state |

## Stakeholders

| Role | Interest |
|------|----------|
| Player | Runs the game with a keyboard |
| Maintainers | People who change the code. The lab report credits a student group for each module (inferred: this is a course project) |
| Course reviewers | Read the lab report and check the code against it (inferred from the file names and layout of `doc/`) |
