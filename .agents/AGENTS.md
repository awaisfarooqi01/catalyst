# Agent instructions (Antigravity)

The canonical instructions for this repository are in **`AGENTS.md` at the repository root**. Read that file
first — it is the single source of truth, and this file exists only because Antigravity looks in `.agents/`.

Do not duplicate content here. If instructions need changing, edit the root `AGENTS.md`.

---

## Critical context, in case the root file was not loaded

**This repository is pre-implementation.** There is no product code. `docs/` contains a specification for a system
that has not been built — `catalyst doctor`, `catalyst rule new`, and the Rust types shown in the docs are designs,
not existing code. Do not scaffold crates or write feature code without confirming the phase gate in
`docs/ROADMAP.md`.

**Ten rules that will get a change rejected** (full rationale and ADR references in the root `AGENTS.md`):

1. Never mutate global environment state — no `setx`, no `export PATH=`, no `.zshrc` or registry writes
2. Never hardcode version tables — they live in `data/compatibility/*.yaml`
3. All I/O behind ports — nothing outside `catalyst-adapters` touches `std::fs`, `std::process`, or HTTP
4. Plan before apply — planners are pure; only the Apply engine mutates
5. Never auto-accept licenses — `yes | sdkmanager --licenses` is forbidden
6. No framework names in `catalyst-core`
7. Diagnostics are YAML rules first, each with positive and negative fixtures
8. Nothing leaves the machine without fail-closed redaction and explicit consent
9. No GUI-only features — CLI parity with `--json` is required
10. No arbitrary shell execution — no `Step::RunShellScript`, no `curl | sh`, anywhere including docs

**Architecture decisions in `docs/adr/` are binding.** Do not contradict one silently. Do not edit an accepted
ADR — supersede it with a new numbered record.
