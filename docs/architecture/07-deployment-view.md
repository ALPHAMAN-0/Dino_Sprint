# 7. Deployment view

Stone Runner is a desktop program. It is built on the developer's machine and run from a window. No server, container, cloud service or CI pipeline is part of the project.

## Build and run on macOS

Build with the command in [doc/README_CodeBlocks_Windows.md](../../doc/README_CodeBlocks_Windows.md) (section "Cross-platform note"). Run from the repository root:

```bash
clang++ -IHeader -framework GLUT -framework OpenGL main.cpp DreamWorld.cpp DreamHell.cpp dragon.cpp roshni_player.cpp -o dino_sprint
./dino_sprint
```

The compiler writes the executable `dino_sprint` into the repository root. The `-IHeader` flag is required, because the sources include their headers from `Header/`. A second build of the single file is possible with `allInOne.cpp` in the same way. This is inferred from the file contents. The docs do not show it.

## Build and run on Windows

Open `StoneRunner.cbp` (multi-file) or `StoneRunner_AllInOne.cbp` (single file) in Code::Blocks. Press F9. The projects link `freeglut`, `opengl32`, `glu32`, `winmm` and `gdi32`. The Debug target compiles with `-g`. The Release target compiles with `-O2` and strips the binary with `-s`. Output goes to the bin folder (Debug or Release), and object files go to the obj folder. The guide asks for the freeglut DLL next to the executable, or in the Windows System32 folder.

## Artifacts and where they live

| Artifact | Produced by | Note |
|----------|-------------|------|
| `dino_sprint` executable at the repository root | macOS compile command | A Mach-O arm64 binary is committed at this path. Not ignored by git. See [section 11](11-risks-and-technical-debt.md) |
| bin and obj folders | Code::Blocks builds | Not listed in the `.gitignore` file, which lists only node_modules |

## Configuration

Not applicable: no configuration file and no environment variables are read. Tuning values are literals in the source, for example the speed cap in `main.cpp`.

## Infrastructure

Not applicable: nothing is deployed. There is no hosting, container, Kubernetes or server configuration.
