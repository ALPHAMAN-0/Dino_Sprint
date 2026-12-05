# Dino_Sprint documentation

Stone Runner is a small 2D endless-runner game written in C++ with OpenGL and GLUT. These docs describe the code as it is today. They were backfilled from the source on 2026-12-05.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, 12 sections, one file each |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs) and the blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirement, design, code, tests, status |

## Existing documentation outside this folder

The repository already has a `doc/` folder (singular). It holds a course lab report and a Windows build guide. These docs do not change it. Useful parts of it:

- [doc/Stone_Runner_Lab_Report.md](../doc/Stone_Runner_Lab_Report.md): project objectives, scope, object catalogue and module authorship. Used as a requirements source.
- [doc/README_CodeBlocks_Windows.md](../doc/README_CodeBlocks_Windows.md): build steps for Code::Blocks on Windows, the macOS compile command and the key controls. Used as a requirements source.

## Docs as code

These rules apply to every change in this repository.

1. Docs live in the repository next to the code. There is no separate wiki.
2. Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
3. A change to the code and the docs that describe it go in the same pull request.
4. A new architectural decision gets a new ADR in `adr/`. Never rewrite an accepted ADR. To change one, write a new ADR that supersedes it and update the old status.
5. Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md). Update the status of a row when the code or tests change.
6. Do not put secrets, personal data or real values in the docs. Name environment variables only if the project uses any. This project uses none.
7. If a doc and the code disagree, the code is right until someone decides otherwise. Fix the doc in the same pull request.
