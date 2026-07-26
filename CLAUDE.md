# CLAUDE.md

The canonical instructions for this repository live in **[`AGENTS.md`](AGENTS.md)**. It is imported below — read it
before doing anything else.

@AGENTS.md

---

## Claude Code specifics

Everything above applies. These notes are additional.

### Before you start

**This repository is pre-implementation.** `AGENTS.md` explains the phase gate; it is the most common thing to get
wrong here. If a request implies writing product code, confirm the intent before creating crates or source files.

### Use plan mode for anything structural

Documentation architecture, API contract design, and ADR authoring all benefit from an approved plan first. Any of
these should go through `EnterPlanMode` → `ExitPlanMode`:

- Adding or restructuring documents in `docs/`
- Designing a capability trait or the Engine API surface
- Writing an ADR that supersedes an existing one
- Anything that would touch more than three files

### Don't spawn subagents unless asked

This repository is small and the documents are densely cross-referenced — a subagent starts cold and re-derives
context you already have, then produces something that contradicts an ADR it never read. Handle work inline.
`Explore` is reasonable for a genuinely broad search; nothing here currently warrants it.

### Verify before claiming completion

The link-check snippet is in [`AGENTS.md` § Verification](AGENTS.md#verification). Run it after any change to
`docs/`. If a check was skipped, say so rather than implying it passed.

### Tone in generated documentation

Match the register of the existing docs — they are the current deliverable:

- Every decision states its cost. A section with only upsides gets rewritten.
- Concrete over generic: real versions, real error strings, real paths.
- No emoji in body text, no marketing adjectives as claims.
- Impossible things are stated plainly as impossible, with the reason.

### Working with ADRs

Accepted ADRs are immutable. To change a decision, write a new numbered ADR that supersedes it, update the status
in [`docs/adr/README.md`](docs/adr/README.md), and leave the original untouched. If asked to "update ADR 0002",
clarify whether a superseding record is intended.

### Windows environment

Primary shell is PowerShell; the Bash tool is Git Bash. Paths in examples use `D:\Projects\Catalyst`. When writing
shell snippets **into the documentation**, prefer POSIX for developer-facing commands and provide a PowerShell
variant where the difference matters — this project's users are disproportionately on Windows, which is a stated
design premise.

### Skills

`frontend-design` is worth invoking when `docs/UI_GUIDELINES.md` gets written in
[Phase 3](docs/ROADMAP.md#phase-3--scaffolding--ci), or for any UI mockups. `artifact-design` applies only if asked
to publish something viewable — the docs themselves stay as files in this repository.
