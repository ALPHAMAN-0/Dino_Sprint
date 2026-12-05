# 2. Architecture constraints

This section lists the limits the design must work within. They come from the code, the build files and the course context.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| C++ source with OpenGL immediate-mode calls (`glBegin`, `glVertex2f`, `glEnd`) | `main.cpp`, `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp` |
| GLUT for the window, input and timer. Apple GLUT framework on macOS, freeglut on Windows | `#ifdef _WIN32` blocks at the top of each module. `StoneRunner.cbp` links `freeglut` |
| Fixed logical canvas of 800 by 450 units, set with `gluOrtho2D` | `WIDTH` and `HEIGHT` macros and `init()` in `main.cpp` |
| No external art, sound or font files. Text uses GLUT's built-in bitmap and stroke fonts | [Lab report, section 4](../../doc/Stone_Runner_Lab_Report.md). `drawText` and `drawStrokeText` in `main.cpp` |
| No network, no database, no saved state | No such calls in the sources read |
| Single process, single thread. All work happens in GLUT callbacks | `glutMainLoop` in `main.cpp` |
| Compiler: C++ with `<math.h>`, `<stdlib.h>` and `<time.h>` | Includes at the top of `main.cpp` and `DreamHell.cpp` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Course project context (inferred) | File names and sections of [the lab report](../../doc/Stone_Runner_Lab_Report.md) |
| Module ownership split between several people, as recorded in the report | Task table in the lab report, section 10. Names are not copied into these docs |

## Conventions

- One module per scene or character: a `.cpp` file and a matching header in `Header/`. See [ADR-0004](../04-adr/0004-module-per-scene-and-character.md).
- File-private state uses `static`. Only functions named in the headers are public.
- Callbacks have GLUT names: `display`, `update`, `keyboard`, `init`.
- The GLUT include is chosen with `#ifdef _WIN32`.
- No automated tests, no linter configuration and no continuous integration were found.

## Build constraints

- No package manager or dependency manifest exists. Libraries come from the system (GLUT and OpenGL).
- The project has two build layouts. See [ADR-0005](../04-adr/0005-two-build-layouts.md).
- Code::Blocks projects are committed (`StoneRunner.cbp`, `StoneRunner_AllInOne.cbp`). A macOS build needs the `-IHeader` include path, because the sources include their headers from `Header/`.

**Evidence:** `main.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp`, `StoneRunner.cbp`, `StoneRunner_AllInOne.cbp`, `doc/README_CodeBlocks_Windows.md`
