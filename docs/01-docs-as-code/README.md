# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the code it describes, is written in Markdown with Mermaid diagrams, is versioned by git, and changes in the same commit (or pull request) as the code. The owner commits straight to `main`, so a docs change and the code change it describes go in one commit.

## Principles

1. **Same repository, same commit.** A code change that changes behaviour, structure or a decision updates the docs in the same commit (or pull request).
2. **Plain text only.** Markdown for text, Mermaid for diagrams. No Word files, no images of diagrams that cannot be edited. The `doc/` folder holds the course's own PDF and Word files, and these docs do not change them.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere. Diagrams live in `03-c4-model/`, and arc42 links to them instead of copying them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the RTM, and that ID never changes or gets reused.
6. **Reviewed like code.** Docs changes get the same review as code changes.
7. **Truthful and current.** Docs describe the code as it is. Anything inferred is marked `(inferred)`. Outdated docs are a bug.
8. **No secrets.** The game reads no environment variables and has no credentials. If that ever changes, the docs name the variables, never their values.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The full architecture, 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | System context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | Requirements traceability matrix |

## When code changes, update the docs

| Change in the code | Update |
|--------------------|--------|
| New feature or user-visible behaviour | RTM: new row. arc42 §6 if it adds an important flow. |
| Feature removed | RTM: status `Removed` (keep the row). Remove it from arc42 and C4. |
| New or changed test | RTM: Verification column. |
| New framework, library or graphics API | New ADR. arc42 §4. C4 Level 2. |
| New external system or library call | C4 Level 1. arc42 §3. |
| New module (a `.cpp` and `.h` pair) or a major component | C4 Level 3. arc42 §5. |
| New build target, project file or build command | arc42 §7. C4 deployment diagram. The build guide. |
| Input key added or changed | arc42 §8 input table. RTM FR-10 or a new row. |
| Scoring, lives, speed or game state change | arc42 §8. RTM FR-06 to FR-09. |
| New risk or shortcut taken | arc42 §11. |
| New domain term | arc42 §12 glossary. |

## Workflow

1. Change the code and the affected docs (table above) together.
2. For an architectural decision, copy [`../04-adr/template.md`](../04-adr/template.md) to the next number, set `status: proposed` while it is written, and set `accepted` in the same commit (or pull request) as the code change.
3. Commit to `main` with the code change, or open a pull request with it. Check the docs in the diff with the checklist below.
4. Check the links, the RTM paths and the Mermaid syntax before the commit, using the review checklist below.

## Writing an ADR

- Write one when a decision is hard to reverse, affects structure or quality, or someone will later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, next free number, never reused.
- Use the MADR template. Keep it readable in about two minutes.
- Status flow: `proposed` → `accepted` (or `rejected`) → later `deprecated` or `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one superseded.
- Add the new ADR to the [ADR index](../04-adr/README.md) and to [arc42 §9](../02-arc42/09-architecture-decisions.md).

## Updating the RTM

- New requirement: a new row with the next free `FR-` or `NFR-` number.
- Fill Design (arc42 or ADR link), Implementation (source paths) and Verification (test paths, or the plain words None (no automated test), without backticks).
- Status: `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`.
- Update the coverage summary and the gaps list.

## Diagrams

- Mermaid code blocks only, so diagrams render on GitHub and diff in reviews.
- Follow the C4 notation in [`../03-c4-model/README.md`](../03-c4-model/README.md): every box has a name, type, technology and one-line responsibility, and every arrow has a label.
- Use the same names for the same things in every diagram and page. The names list is in the C4 README.

## Style guide

- Plain English, short sentences, present tense ("The game draws the menu").
- Relative links between docs files. Repository paths in backticks: `main.cpp`.
- Mark anything not confirmed by code or a document as `(inferred)`.
- No secrets, personal names, private emails or phone numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist (for every commit or pull request)

- [ ] Docs affected by this change are updated (see the table above).
- [ ] A new decision has a new ADR, and no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM with code and test paths.
- [ ] Diagrams still match the code, and names are consistent.
- [ ] All links work, and all paths in the RTM exist.
- [ ] No secrets or personal data.

## Automated checks

Not set up in the repository. Nothing runs on push: there is no `.github/workflows/` folder and no test runner. Optional tools that fit this setup:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |
