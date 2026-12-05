# C4 Level 1: System context, Stone Runner

This diagram shows the game as one box, the player who uses it, and the external systems it calls. It is for everyone.

```mermaid
flowchart TB
    player(["<b>Player</b><br/>[Person]<br/>Runs, jumps and collects coins with the keyboard"])
    game["<b>Stone Runner</b><br/>[Software System]<br/>Endless runner game in one window"]
    glut["<b>GLUT or freeglut</b><br/>[External System]<br/>Window, keyboard and timer callbacks"]
    gl["<b>OpenGL</b><br/>[External System]<br/>Draws every shape in the frame"]
    clock["<b>System Clock</b><br/>[External System]<br/>Current time, read once to seed random numbers"]

    player -->|"Presses keys 1, 2, SPACE, ENTER, M and ESC<br/>[keyboard]"| game
    game -->|"Creates the window and registers callbacks<br/>[C function calls]"| glut
    glut -->|"Delivers key presses and timer ticks<br/>[callbacks]"| game
    game -->|"Draws each frame using<br/>[OpenGL 1.1 immediate mode]"| gl
    game -->|"Reads the time using<br/>[time call]"| clock

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class player c4person
    class game c4system
    class glut,gl,clock c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Player | Person | Keyboard | Starts, plays, restarts and exits the game |
| Stone Runner | Software system | C++ | The game: menu, two scenes, runner, dino chase, score and lives |
| GLUT or freeglut | External system | GLUT framework on macOS, freeglut on Windows | Window, keyboard input and the 16 ms timer |
| OpenGL | External system | OpenGL immediate mode | Draws polygons, lines and text |
| System Clock | External system | `time()` | Seeds `rand()` on the first run |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Player | Stone Runner | Presses keys 1, 2, SPACE, ENTER, M and ESC | Keyboard |
| Stone Runner | GLUT or freeglut | Creates the window and registers the display, keyboard and timer callbacks | C calls |
| GLUT or freeglut | Stone Runner | Delivers key presses and the 16 ms timer tick | Callbacks |
| Stone Runner | OpenGL | Draws the menu, scenes, characters and text | `glBegin` / `glEnd` calls |
| Stone Runner | System Clock | Seeds the random number generator once | `time(NULL)` |

The game reads no files, environment variables or network addresses at run time. No other external system appears here.

**Evidence:** `main.cpp` (`main`, `init`, `keyboard`, `srand` in `resetRun`), `DreamWorld.cpp`, `DreamHell.cpp`, `dragon.cpp`, `roshni_player.cpp`
