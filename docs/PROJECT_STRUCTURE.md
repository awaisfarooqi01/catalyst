# Project Structure

Cargo workspace for the engine, pnpm workspace for the UI and docs. One repository.

**Why a monorepo:** the CLI and the GUI are the *same engine*. Splitting them across repositories would mean
version-skewing a library against two consumers that must ship together, for no benefit. The rule data and the
engine that reads it also change together. Justified — see [`adr/0011-monorepo-and-frontend.md`](adr/0011-monorepo-and-frontend.md).

---

```
catalyst/
├── Cargo.toml                    # workspace root
├── package.json                  # pnpm workspace root
├── pnpm-workspace.yaml
├── rust-toolchain.toml           # pinned toolchain — contributors get the same compiler
├── deny.toml                     # cargo-deny: licenses, advisories, bans
├── .editorconfig  .gitattributes  rustfmt.toml  clippy.toml
│
├── crates/
│   ├── catalyst-ports/           # ← traits ONLY. zero internal deps. zero logic.
│   ├── catalyst-adapters/        # real Fs / CommandRunner / Http / Clock / Keychain
│   ├── catalyst-testkit/         # fakes, fixture harness, plan assertions
│   ├── catalyst-store/           # content-addressed store, envs, journal, GC
│   ├── catalyst-plugin-api/      # capability traits + domain types   (0.x UNSTABLE)
│   ├── catalyst-toolchains/      # ToolchainProvider: node, jdk, android-sdk, gradle, watchman
│   ├── catalyst-diagnostics/     # rule loading, matching, confidence, repair→plan
│   ├── catalyst-ai/              # LLM providers + redaction pipeline
│   ├── catalyst-plugin-expo/     # Expo analyzer, build target, rules
│   ├── catalyst-plugin-android/  # Android build, devices, emulator, acceleration
│   ├── catalyst-core/            # orchestration, registry, Engine API
│   ├── catalyst-cli/             # → the `catalyst` binary
│   └── catalyst-app/             # → Tauri backend (src-tauri equivalent)
│
├── apps/
│   └── ui/                       # React + TS + Tailwind + TanStack Query + Zustand
│       ├── src/
│       │   ├── engine/           # typed bindings to the Engine API (generated)
│       │   ├── features/         # dashboard · doctor · project · build · history · settings
│       │   ├── components/       # design-system primitives
│       │   └── lib/
│       └── e2e/                  # Playwright, driven against a fake engine
│
├── data/                         # ← SHIPPED DATA. reviewed like code.
│   ├── compatibility/            # expo · react-native · agp · gradle · android-sdk · node
│   ├── rules/                    # diagnostic KB, grouped by domain
│   └── sources/                  # pinned download endpoints + digests
│
├── fixtures/                     # golden logs for rules and parsers (redacted)
│   ├── gradle/  expo/  android/  node/  emulator/
│
├── docs/
│   ├── RESEARCH.md  ARCHITECTURE.md  ENVIRONMENT_MODEL.md  PLUGIN_SYSTEM.md
│   ├── ERROR_ENGINE.md  AI_ENGINE.md  COMPATIBILITY.md  SECURITY.md
│   ├── TESTING.md  CLI_SPEC.md  UI_GUIDELINES.md  BUILD_PIPELINE.md
│   ├── MVP.md  ROADMAP.md  VISION.md  PROJECT_STRUCTURE.md
│   └── adr/                      # 0001…, plus README.md index
│
├── .github/
│   ├── workflows/                # ci · release · nightly-matrix-verify · rules
│   ├── ISSUE_TEMPLATE/           # bug · wrong-diagnosis · rule-request · feature
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── CODEOWNERS
│
├── CONTRIBUTING.md  CODE_STYLE.md  CODE_OF_CONDUCT.md  CHANGELOG.md  LICENSE
└── README.md
```

---

## Dependency direction

Enforced in CI. A violation fails the build.

```
   ports  ◀──────── everything

   ports ◀── adapters
   ports ◀── testkit
   ports ◀── store ◀── plugin-api ◀── toolchains ─────┐
                             ▲   ▲                     │
                             │   └── diagnostics ──────┤
                             │   └── ai ───────────────┤
                             │   └── plugin-expo ──────┤
                             │   └── plugin-android ───┤
                             │                         ▼
                             └──────────────────── core
                                                     │
                                          ┌──────────┴──────────┐
                                          ▼                     ▼
                                        cli                    app
```

**Invariants:**
1. `catalyst-ports` has no internal dependencies.
2. `catalyst-core` never depends on `catalyst-cli` or `catalyst-app`.
3. No crate depends on a plugin crate except `catalyst-core`, and only in `plugins.rs`.
4. Plugin crates never depend on each other.
5. Nothing outside `catalyst-adapters` touches `std::fs`, `std::process`, or an HTTP client directly.
   *(Lint: `clippy.toml` disallowed-types, plus a CI grep.)*

Invariant 5 is the one that will be violated by accident most often, and it is the one that keeps the test suite
fast and hermetic. Enforce it mechanically, not socially.

---

## Where things go

| If you are adding… | Put it in |
|---|---|
| Support for a new tool (Bun, CocoaPods) | `catalyst-toolchains/` — a new `ToolchainProvider` |
| Support for a new framework | a new `catalyst-plugin-*` crate |
| A diagnostic for a bad error message | `data/rules/` + `fixtures/` — **no Rust needed** |
| A version compatibility fact | `data/compatibility/` |
| A new engine operation | `catalyst-core` Engine API, then CLI **and** GUI |
| A UI screen | `apps/ui/src/features/` |
| Anything touching the filesystem or a process | behind a port in `catalyst-ports`, implemented in `catalyst-adapters` |

---

## Naming conventions

- **Crates:** `catalyst-<area>`, kebab-case. Plugins are `catalyst-plugin-<framework>`.
- **Rules:** `<domain>/<kebab-slug>` — e.g. `gradle/unsupported-class-file-major-version`. The id is stable
  forever, because it appears in user bug reports and telemetry.
- **Error codes:** `CAT-E<nnnn>`, allocated in blocks per crate, never reused.
- **Fixtures:** `fixtures/<domain>/<rule-slug>[-N].log`, always redacted.
- **Events:** `<noun>.<verb>` past tense — `plan.applied`, `build.failed`.

---

## Generated artifacts

Two things are generated and committed, so that a clone builds without extra tooling:

- `apps/ui/src/engine/bindings.ts` — TypeScript types generated from the Rust Engine API types
  (via `ts-rs` or `specta`). CI regenerates and fails if the committed output differs, which makes an unannounced
  API change impossible to merge.
- `docs/adr/README.md` index — regenerated from ADR frontmatter.

Everything else is built, not committed. No vendored binaries, no checked-in `node_modules`, no build outputs.
