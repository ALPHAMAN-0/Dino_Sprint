# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the day this record set was written.

## Context
The repository has design notes in several places: a lab report in `doc/`, a build guide for Windows, and older notes at the root. None of them records why the main decisions were made. The code changes over time, and the notes do not always match it. New contributors cannot tell which choices are deliberate.

## Decision
We record architecture decisions as numbered files in `docs/adr/`, using the short Nygard format. An accepted ADR is never rewritten. A change of direction gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions in the lab report
- **Pros**: The report already exists and is read by the course.
- **Cons**: It describes the project at one point in time and is not updated with the code. It mixes course text and design.
- **Why not**: (inferred) The report is a course deliverable, not a living design record.

### Alternative 2: Keep decisions in a wiki or issue tracker
- **Pros**: Easy to edit and comment on.
- **Cons**: Separate from the code, so it drifts. Not reviewed with the code changes.
- **Why not**: (inferred) The project asks for docs in the same pull request as the code. See [the docs index](../README.md).

## Consequences
### Positive
- Decisions sit next to the code and go through the same review.
- Each decision has a number, a status and a date (or `unknown`).

### Negative
- Writing an ADR takes time for small changes. Only real decisions get one.

### Risks
- Old decisions may be recorded from memory after the fact. The backfilled ADRs say so in their header.
