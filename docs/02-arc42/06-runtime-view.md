# 6. Runtime view

This section follows the main flows at run time. The game is driven by GLUT: the user presses keys, and a 16 ms timer calls `update`, which advances the game and asks GLUT to redraw.

## Scenario 1: start a run in the grass scene

Key 1 chooses the scene. ENTER starts a run, which resets the score, lives, stones and coins.

```mermaid
sequenceDiagram
    participant U as Player
    participant G as GLUT
    participant K as keyboard
    participant M as Game Controller
    U->>G: press key 1
    G->>K: keyboard with key 1
    K->>M: selected becomes 1
    U->>G: press ENTER
    G->>K: keyboard with key 13
    K->>M: gameKeyPress with key 13
    M->>M: resetRun sets score, lives, stones and coins
    M->>M: gameState becomes 1 playing
    G->>M: display callback draws scene and game
```

Source: `main.cpp` (`keyboard`, `gameKeyPress`, `resetRun`).

## Scenario 2: jump

SPACE makes the runner jump only while a run is active. The jump is a parabola, driven by the 16 ms tick.

```mermaid
sequenceDiagram
    participant U as Player
    participant G as GLUT
    participant M as Game Controller
    participant P as Runner Roshni
    U->>G: press SPACE
    G->>M: keyboard with space key
    M->>M: gameKeyPress only jumps when gameState is 1
    M->>P: playerJumpStart sets jump speed to 10
    loop every 16 ms tick while jumping
        G->>M: update callback
        M->>P: playerJumpUpdate
        P->>P: height changes and gravity of 0.5 is applied
    end
    P->>M: lands at height 92 and jumping ends
```

Source: `main.cpp` (`gameKeyPress`, `animateGame`), `roshni_player.cpp` (`playerJumpStart`, `playerJumpUpdate`). The landing height is 92 units, which is `playerY` when grounded.

## Scenario 3: stone hit, caught, game over

A stone costs a life and two points, and starts a protection window. When lives reach zero, the dino chases the runner until it reaches x 200. Then the game is over.

```mermaid
sequenceDiagram
    participant G as GLUT
    participant M as Game Controller
    participant D as Dino
    participant U as Player
    loop every 16 ms tick while playing
        G->>M: update callback
        M->>M: animateGame moves stones and coins
        M->>M: checkStones tests the overlap box
    end
    alt hit timer is zero and boxes overlap
        M->>M: lives minus 1, score minus 2 but not below 0, hit timer 45
    end
    alt lives are zero
        M->>M: gameState becomes 3 caught
    end
    loop while caught
        G->>M: update callback
        M->>D: dinoChase moves the dino 4 units
        D-->>M: true once the dino x is 200 or more
    end
    M->>M: gameState becomes 2 game over
    U->>M: press ENTER runs resetRun and starts again
```

Source: `main.cpp` (`checkStones`, `animateGame`), `dragon.cpp` (`dinoChase`). Points to note: the stone check is skipped while `hitTimer` is above zero, and the score floor of 0 applies after the two-point loss.

## Scenario 4: frame loop

Every tick, `update` runs in this order: the background animation for the scene in use, then `animateGame` if a scene is active, then `glutPostRedisplay`. The timer then re-arms itself for 16 ms. `display` runs when GLUT asks for a redraw.

The desert animation stops while the game is over. In the grass scene, only the clouds keep scrolling when the game is over, because `backgroundAnimate` receives `running = false` in that state and advances only the clouds. The other layers advance only while the run is not over.

**Evidence:** `main.cpp` (`update`, `display`, `animateGame`, `checkStones`), `DreamWorld.cpp` (`backgroundAnimate`), `DreamHell.cpp` (`dreamHellAnimate`), `dragon.cpp`, `roshni_player.cpp`
