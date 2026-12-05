# Architecture (arc42)

This folder holds the architecture documentation of Stone Runner, written in the arc42 template structure (see [arc42.org](https://arc42.org)). Each section is one file.

Stone Runner is a single desktop program. It opens a window with a menu, then runs a short side-scrolling game. The player's character runs through one of two procedurally drawn scenes, jumps over stones and collects coins. Every picture is drawn with OpenGL primitives in code. The program loads no image, sound or font files.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decision records live in [../adr/README.md](../adr/README.md). Requirements live in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
