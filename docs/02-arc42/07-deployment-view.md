# 7. Deployment view

This section describes how the game is built and run. It is a desktop program: it is built on the developer's machine and run from a window. No server, container, cloud service or CI pipeline is part of the project. The diagram is in the [C4 deployment view](../03-c4-model/05-deployment.md).

## Infrastructure

Not applicable: nothing is deployed. There is no hosting, container, Kubernetes or server configuration, and no workflow in `.github/workflows/` exists.

## Build and run on macOS

Run these from the repository root. They are the commands in [doc/README_CodeBlocks_Windows.md](../../doc/README_CodeBlocks_Windows.md) (section "Cross-platform note"). They were not run for these docs.

```bash
clang++ -IHeader -framework GLUT -framework OpenGL main.cpp DreamWorld.cpp DreamHell.cpp dragon.cpp roshni_player.cpp -o dino_sprint
./dino_sprint
```

The compiler writes the executable `dino_sprint` into the repository root. The `-IHeader` flag is required, because the sources include their headers from `Header/`. The single-file build works the same way with `allInOne.cpp` (inferred from the file contents: the docs do not show this command).

## Build and run on Windows

Open `StoneRunner.cbp` (multi-file) or `StoneRunner_AllInOne.cbp` (single file) in Code::Blocks and press F9. The projects link `freeglut`, `opengl32`, `glu32`, `winmm` and `gdi32`, and add `Header` to the include path. The Debug target compiles with `-g`. The Release target compiles with `-O2` and strips the binary with `-s`. Output goes to `bin/Debug` or `bin/Release`, and object files go to `obj/Debug` or `obj/Release`. The guide asks for the freeglut DLL next to the executable, or in the Windows System32 folder.

## Environments

Only the developer's own machine is visible. No preview, staging or production environment exists in the repository.

## Configuration

Not applicable: no configuration file is read and no environment variable is used. Tuning values are literals in the source, for example the speed cap of 8 in `main.cpp` (`animateGame`).

## Artifacts and where they live

| Artifact | Produced by | Note |
|----------|-------------|------|
| `dino_sprint` executable at the repository root | macOS compile command | A Mach-O arm64 binary is committed at this path. It is not ignored by git. See [section 11](11-risks-and-technical-debt.md) |
| `bin/` and `obj/` folders | Code::Blocks builds | Not listed in `.gitignore`, which lists only `node_modules` |

**Evidence:** `doc/README_CodeBlocks_Windows.md`, `StoneRunner.cbp`, `StoneRunner_AllInOne.cbp`, `.gitignore`, `dino_sprint` (file type checked with `file`)
