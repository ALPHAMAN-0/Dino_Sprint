# Architecture Decision Records

This folder records the significant technical decisions of Dino_Sprint (the game Stone Runner) in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-cpp-opengl-glut.md) | Use C++ with OpenGL immediate mode and GLUT | accepted | 2026-07-03 |
| [0003](0003-procedural-art-no-assets.md) | Draw all art in code and load no asset files | accepted | 2026-08-31 |
| [0004](0004-module-per-scene-and-character.md) | One module per scene or character, with file-private state | accepted | 2026-08-31 |
| [0005](0005-two-build-layouts.md) | Keep a multi-file build and a single-file build | accepted | 2026-08-31 |

Dates are the earliest git evidence for each decision. ADR-0002 to ADR-0005 were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
