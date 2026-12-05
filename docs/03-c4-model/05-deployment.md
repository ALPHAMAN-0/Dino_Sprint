# C4 Deployment: where the game is built and run

This supplementary diagram shows the two ways the game is built and run. The repository has no server, container or CI pipeline, so the game runs on a developer's own machine. The build is done by hand with the commands in the build guide, or by Code::Blocks.

```mermaid
flowchart TB
    subgraph mac ["macOS machine [Deployment node: developer laptop]"]
        clang["<b>clang++ command</b><br/>[Container: compiler call]<br/>Builds the five modules with the GLUT and OpenGL frameworks"]
        exe["<b>dino_sprint</b><br/>[Container: Mach-O arm64 executable]<br/>The game, run from the repository root"]
        clang -->|"Writes<br/>[compiler output]"| exe
    end
    subgraph win ["Windows machine [Deployment node: developer PC]"]
        cb["<b>Code::Blocks project</b><br/>[Container: StoneRunner.cbp]<br/>Builds with gcc, linking freeglut and OpenGL"]
        exeW["<b>StoneRunner executable</b><br/>[Container: bin/Debug or bin/Release]<br/>The game, with freeglut.dll next to it"]
        cb -->|"Writes<br/>[compiler output]"| exeW
    end

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class clang,cb c4container
    class exe,exeW c4artifact
    style mac fill:none,stroke:#444444
    style win fill:none,stroke:#444444
```

Legend addition: the dashed boxes are build artifacts (`c4artifact`).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| macOS machine | Deployment node | macOS with GLUT and OpenGL frameworks | Runs the game |
| clang++ command | Container | `clang++ -IHeader -framework GLUT -framework OpenGL` | Compiles the multi-file build into `dino_sprint` |
| dino_sprint | Container (artifact) | Mach-O arm64 executable | The game binary. A copy is committed at the repository root |
| Windows machine | Deployment node | Windows with Code::Blocks, MinGW and freeglut | Runs the game |
| Code::Blocks project | Container | `StoneRunner.cbp` (multi-file) or `StoneRunner_AllInOne.cbp` (single file) | Builds the game in Debug (`-g`) or Release (`-O2`, stripped with `-s`) |
| StoneRunner executable | Container (artifact) | Output in `bin/Debug` or `bin/Release` | The Windows game binary |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| clang++ command | dino_sprint | Writes the executable to the repository root | Compiler output |
| Code::Blocks project | StoneRunner executable | Writes the executable to `bin/` and objects to `obj/` | Compiler output |

Not applicable: no hosting, cloud service, container image or deployment pipeline exists. No environment variables are read (see [arc42 section 7](../02-arc42/07-deployment-view.md)).

**Evidence:** `doc/README_CodeBlocks_Windows.md` (macOS command), `StoneRunner.cbp` (Debug and Release targets, libraries), `StoneRunner_AllInOne.cbp`, `dino_sprint` (file type checked with `file`), `.gitignore`
