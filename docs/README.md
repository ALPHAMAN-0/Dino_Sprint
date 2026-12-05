# Dino_Sprint (Stone Runner): documentation

Stone Runner is a small 2D endless-runner game written in C++ with OpenGL and GLUT. The player runs, jumps over stones and collects coins, and a dino chases the runner once the lives are gone. It is a single-player desktop program with no accounts, no network and no saved state.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, container, component, code and deployment | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Building or running it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are the project's own documents. They are not part of the five pillars and these docs do not change them.

- [doc/Stone_Runner_Lab_Report.md](../doc/Stone_Runner_Lab_Report.md): the course lab report. Objectives, scope, controls, object catalogue and module authorship. Used as a requirements source.
- [doc/README_CodeBlocks_Windows.md](../doc/README_CodeBlocks_Windows.md): build steps for Code::Blocks on Windows, the macOS compile command and the key controls. Used as a requirements source.
- [doc/Stone_Runner_Function_Guide_Bangla.pdf](../doc/Stone_Runner_Function_Guide_Bangla.pdf): a function guide for the game, in Bangla (PDF). Not read for these docs.
- [doc/Stone_Runner_Project_Report.docx](../doc/Stone_Runner_Project_Report.docx): the project report (Word). Not read for these docs.
- [report_images/](../report_images/): screenshots and sprite images used in the lab report. The game draws its own art, so these are not loaded by the program.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `5f90cc0` | Whole repository. Migrated from the 2026-12-05 layout (`docs/architecture/`, `docs/adr/`, `docs/requirements/`) to the five pillars |
