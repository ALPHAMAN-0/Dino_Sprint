# 6. Runtime view

Stone Runner is driven by GLUT. Two things happen. The user presses keys, and a 16 ms timer calls `update`, which advances the game and asks GLUT to redraw.

## Scenario 1: start a run in the grass scene

```mermaid
sequenceDiagram
    participant U as Player
    participant G as GLUT
    participant K as keyboard
    participant M as main.cpp
    U->>G: press key 1
    G->>K: keyboard with key 1
    K->>M: selected becomes 1
    U->>G: press ENTER
    G->>K: keyboard with key 13
    K->>M: gameKeyPress with key 13
    M->>M: resetRun sets score and lives and stones and coins
    M->>M: gameState becomes 1 playing
    G->>M: display callback draws scene and game
```

## Scenario 2: jump

```mermaid
sequenceDiagram
    participant U as Player
    participant G as GLUT
    participant M as main.cpp
    participant P as roshni_player.cpp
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

## Scenario 3: stone hit, caught, game over

```mermaid
sequenceDiagram
    participant G as GLUT
    participant M as main.cpp
    participant D as dragon.cpp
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

## Scenario 4: frame loop

Every tick, `update` runs in this order: the background animation for the scene in use, `animateGame` if a scene is active, and `glutPostRedisplay`. The timer then re-arms itself for 16 ms. `display` runs when GLUT asks for a redraw.

The desert animation stops while the game is over. In the grass scene, only the clouds keep scrolling when the game is over. The other layers advance only while the run is not over.
