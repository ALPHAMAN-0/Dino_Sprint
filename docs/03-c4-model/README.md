# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels. Level 1 is the whole system, Level 2 its runnable parts, Level 3 the parts inside one of them, and Level 4 the code. A deployment diagram shows where the parts run. The pages below are the single source for the diagrams, and [arc42](../02-arc42/README.md) links to them instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The game as one box, its player and the external systems it uses | Everyone |
| 2 | [02-container.md](02-container.md) | The one running program and the libraries it calls | Technical people |
| 3 | [03-component.md](03-component.md) | The five code modules inside the program | Developers |
| 4 | [04-code.md](04-code.md) | Not applicable: the code has no classes or entities to model | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the program is built and run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Arrows point in the direction of the call or the data, and each has a label. The game has no data store: it keeps its state in memory and saves nothing, so the legend's data store shape does not appear in the diagrams.

## Names used on every page

| Name | Kind | Meaning |
|------|------|---------|
| Player | Person | The one person who plays with the keyboard |
| Stone Runner | Software system | The game as a whole |
| Stone Runner Program | Container | The one running C++ program |
| Game Controller | Component | `main.cpp`: window, input, game state, rules, HUD |
| DreamWorld Scene | Component | `DreamWorld.cpp`: the grass scene |
| DreamHell Scene | Component | `DreamHell.cpp`: the desert scene |
| Dino | Component | `dragon.cpp`: the chasing dino |
| Runner Roshni | Component | `roshni_player.cpp`: the playable girl |
| GLUT or freeglut | External system | Window, keyboard and timer library |
| OpenGL | External system | Graphics API used for every draw call |
| System Clock | External system | The operating system clock, read to seed the random numbers |

The names above are the ones the other pages use.
