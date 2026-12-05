# 3. Context and scope

## Business context

Stone Runner is a single-player desktop game. The player sees one window and uses the keyboard. No account, score server or online feature exists.

| Partner | Input or output |
|---------|-----------------|
| Player | Presses keys 1, 2, SPACE, ENTER, M and ESC. Watches the window |
| Window system through GLUT | Creates the window, delivers key presses, calls the display and timer callbacks |
| OpenGL driver | Receives the draw calls and shows the frame |
| System clock | Read once with `time` to seed `rand` on the first run |

## Technical context

```mermaid
flowchart LR
    Player["Player"] -->|"keys 1 2 SPACE ENTER M ESC"| Game["Stone Runner program"]
    Game -->|"draw calls"| GL["OpenGL"]
    GL -->|"frame"| Window["Game window 800 by 450"]
    Game -->|"window and timer callbacks"| GLUT["GLUT or freeglut"]
    GLUT -->|"key events"| Game
    Game -->|"seed time call"| Clock["System clock"]
```

## Scope

In scope:

- Menu, two scenes, runner, dino chase, score and lives.
- Build instructions for macOS and Windows, documented in [doc/README_CodeBlocks_Windows.md](../../doc/README_CodeBlocks_Windows.md).

Out of scope, as stated in [the lab report, section 5](../../doc/Stone_Runner_Lab_Report.md): external art, sound, networking, saving high scores.

Interfaces that do not exist: no files are read at run time, no environment variables are read, no HTTP or socket calls are made.
