# C4 Level 2: Container, Stone Runner

This diagram zooms into the game box. The game is one running program, so it has one container. It is for technical readers.

```mermaid
flowchart TB
    player(["<b>Player</b><br/>[Person]<br/>Plays the game in one window"])
    subgraph boundary ["Stone Runner [Software System]"]
        prog["<b>Stone Runner Program</b><br/>[Container: C++ with GLUT and OpenGL 1.1 calls]<br/>Runs the menu, the two scenes, the runner and the dino chase"]
    end
    glut["<b>GLUT or freeglut</b><br/>[External System]<br/>Window, input and timer"]
    gl["<b>OpenGL</b><br/>[External System]<br/>Drawing"]
    clock["<b>System Clock</b><br/>[External System]<br/>Random seed"]

    player -->|"Presses keys<br/>[keyboard]"| prog
    prog -->|"Registers callbacks and creates the window<br/>[C calls]"| glut
    glut -->|"Calls display, keyboard and update<br/>[callbacks]"| prog
    prog -->|"Draws every frame<br/>[glBegin / glEnd]"| gl
    prog -->|"Reads the time once<br/>[time call]"| clock

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class player c4person
    class prog c4container
    class glut,gl,clock c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Stone Runner Program | Container | C++, GLUT, OpenGL 1.1 style calls | One executable. Holds all game state in memory and draws every frame |
| GLUT or freeglut | External system | GLUT framework (macOS) or freeglut (Windows) | Window, keyboard and the 16 ms timer |
| OpenGL | External system | OpenGL immediate mode | Draws every shape and the bitmap and stroke text |
| System Clock | External system | `time()` | Seed for `rand()` |

The program has no database, no file store and no network connection. It keeps score, lives and positions in `static` variables, and they are lost when it exits. The internal parts of the container are on [Level 3](03-component.md).

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Player | Stone Runner Program | Presses the game keys | Keyboard |
| Stone Runner Program | GLUT or freeglut | Creates the window and registers callbacks | C calls |
| GLUT or freeglut | Stone Runner Program | Calls the display, keyboard and update callbacks | Callbacks |
| Stone Runner Program | OpenGL | Issues the draw calls for each frame | `glBegin`, `glVertex2f`, `glEnd` |
| Stone Runner Program | System Clock | Reads the time once, on the first run | `time(NULL)` |

**Evidence:** `main.cpp` (`main`, `init`, `display`, `update`, `keyboard`), `Header/`, `StoneRunner.cbp` (libraries `freeglut`, `opengl32`, `glu32`, `winmm`, `gdi32`), `doc/README_CodeBlocks_Windows.md` (macOS command with `-framework GLUT -framework OpenGL`)
