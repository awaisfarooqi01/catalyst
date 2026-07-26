# GitHub Copilot instructions

Full instructions: **[`AGENTS.md`](../AGENTS.md)** in the repository root. Read it. The essentials are inlined here
because Copilot's injected context is short.

## Status: pre-implementation

There is **no product code in this repository yet.** `docs/` contains a specification for a system that has not
been built. Commands like `catalyst doctor` and Rust types shown in the docs do not exist — they are designs.

Do not generate crates, modules, or feature code. Current work is documentation, API contract design, and ADRs.

## What the project is

A cross-platform desktop app + CLI that manages mobile development environments: detect → acquire → pin →
diagnose → repair → build. v1: Expo projects, Android builds, on Windows/macOS/Linux. Rust core (`catalyst-core`)
shared by a Tauri GUI and a single-binary CLI; React + TypeScript + Tailwind UI.

## Hard rules — suggestions violating these are wrong

Most of these are the *common* pattern in this domain, which is exactly why they are listed.

1. **Never mutate global environment state.** No `setx`, no `export PATH=`, no writing to `.zshrc` or registry
   `PATH`. Catalyst owns `~/.catalyst/` and builds the environment per child process. (ADR 0002)
2. **Never hardcode version tables in Rust.** `if expo == 55 { jdk = 17 }` is wrong. Version knowledge lives in
   `data/compatibility/*.yaml`. (ADR 0010)
3. **All I/O behind ports.** No `std::fs`, `std::process::Command`, or HTTP client outside `catalyst-adapters`.
   Use the traits in `catalyst-ports`. `cargo test` must pass with no JDK, no Android SDK, no network.
4. **Plan, then apply.** Providers return `plan_install(...) -> Vec<Step>` (pure, no I/O). Only the Apply engine
   mutates. Repairs emit Plans, never scripts. (ADR 0003)
5. **Never auto-accept licenses.** `yes | sdkmanager --licenses` is forbidden. Show the text, record consent.
   (ADR 0008)
6. **No framework names in `catalyst-core`.** No `if is_expo()`. Framework logic goes in `catalyst-plugin-*`
   crates behind capability traits. (ADR 0005)
7. **Diagnostics are YAML rules first**, in `data/rules/`, each with a positive and a negative fixture. The LLM
   path is opt-in, off by default, and can never trigger a one-click repair. (ADR 0004)
8. **Nothing leaves the machine** without fail-closed redaction and explicit consent. (ADR 0012)
9. **No GUI-only features.** Every engine operation is reachable from the CLI with `--json`.
10. **No arbitrary shell execution.** No `Step::RunShellScript`, no `curl | sh`, anywhere — including docs.

## Style

- **Rust:** edition 2021+, `clippy -D warnings`, typed errors with stable `CAT-Ennnn` codes, no `anyhow` reaching
  the UI. Panics only for invariant violations.
- **TypeScript:** `strict: true`, no `any`. Accessibility is a merge gate — keyboard nav, screen-reader labels,
  WCAG AA contrast.
- **Docs:** state the cost of every decision, use concrete versions and real error strings, no marketing language,
  no emoji in body text.
- **Commits:** Conventional Commits with DCO sign-off (`git commit -s`).

## Decisions are binding

`docs/adr/` holds the architecture decisions with their rejected alternatives and accepted costs. Do not contradict
one silently, and do not edit an accepted ADR — supersede it with a new one.
