# 3. Context and scope

This section says who and what the game talks to, and where its border lies.

## Business context

Stone Runner is a single-player desktop game. The player sees one window and uses the keyboard. No account, score server or online feature exists.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Player | Presses keys 1, 2, SPACE, ENTER, M and ESC | The menu, the scene, the HUD and the prompts in the window |
| Window system through GLUT | Key events and the 16 ms timer tick | Calls to the display, keyboard and update functions |
| OpenGL driver | Draw calls for each frame | The rendered frame |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Keyboard | Key codes (`'1'`, `'2'`, 13 for ENTER, `' '` for SPACE, `'m'`, 27 for ESC) | GLUT keyboard callback |
| Window and timer | C function calls and callbacks | GLUT or freeglut |
| Drawing | `glBegin`, `glVertex2f`, `glEnd`, `glutBitmapCharacter` | OpenGL and GLUT |
| System clock | `time(NULL)`, read once to seed `rand()` | C standard library |

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

In scope:

- The menu, two scenes, the runner, the dino chase, the score and the lives.
- Build instructions for macOS and Windows, in [doc/README_CodeBlocks_Windows.md](../../doc/README_CodeBlocks_Windows.md).

Out of scope, as the [lab report, section 5](../../doc/Stone_Runner_Lab_Report.md) states: external art, sound, networking and saving high scores.

Interfaces that do not exist: no file is read at run time, no environment variable is read, and no HTTP or socket call is made.

**Evidence:** `main.cpp` (`keyboard`, `gameKeyPress`, `srand` in `resetRun`), `doc/README_CodeBlocks_Windows.md`, `doc/Stone_Runner_Lab_Report.md` (section 5)
