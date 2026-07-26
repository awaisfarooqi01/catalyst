# Catalyst

> **Status: Phase 1 — Research & Architecture.** No implementation exists yet. This repository currently contains
> the research, architecture, and decision records that will govern the build. See [`docs/ROADMAP.md`](docs/ROADMAP.md).

**Catalyst is the intelligent layer above your mobile toolchain.**

It does not replace Expo, React Native, Flutter, Gradle, Android Studio, Xcode, or EAS. It makes them work — by
owning the one thing none of them own: **the developer's environment.**

---

## The problem

A developer clones an Expo project and runs `npx expo run:android`. What happens next is not a build. It is an
archaeology expedition:

```
FAILURE: Build failed with an exception.
> Unsupported class file major version 67
```

That message means "you have JDK 23, the project needs JDK 17." It does not say so. Nothing on the machine says
so. The developer will now spend somewhere between forty minutes and two days on Stack Overflow.

Multiply that by: Node version, npm vs pnpm vs bun, `JAVA_HOME` pointing at a JDK that was uninstalled in 2023,
Android SDK licenses never accepted, missing build-tools, a `PATH` with three `platform-tools` entries in it, an
emulator that won't boot because HAXM was replaced by AEHD, and Gradle caching a corrupted artifact forever.

**None of this is the developer's product. All of it is their week.**

## What Catalyst does

| | |
|---|---|
| **Detects** | Every relevant tool on the machine — installed, missing, wrong version, or broken |
| **Acquires** | Fetches verified toolchains (Node, JDK, Android SDK, NDK, build-tools) with no manual downloads |
| **Pins** | Per-project versions in a committed `catalyst.toml` — clone, click, build |
| **Diagnoses** | Translates cryptic Gradle output into a cause, an explanation, and a confidence score |
| **Repairs** | One click, as a previewed, reversible plan — never a mystery script |
| **Builds** | APK / AAB locally; runs emulators and devices; keeps full build history |

## The core design commitment

**Catalyst never touches your global `PATH`.**

It maintains its own content-addressed toolchain store and constructs the environment *per child process*. Project
A builds on JDK 17 while Project B builds on JDK 21, simultaneously, with no conflict and no global state. Your
shell profile, your existing Android Studio install, and your `nvm` setup are left exactly as they were.

Uninstalling Catalyst is deleting one directory.

See [`docs/ENVIRONMENT_MODEL.md`](docs/ENVIRONMENT_MODEL.md) for why this is the most important decision in the project.

## What Catalyst will not pretend to do

Honesty about limits is a feature. Three hard boundaries, none of which are engineering problems:

- **iOS builds require macOS.** There is no workaround. On Windows and Linux, Catalyst detects your iOS setup,
  explains it, and delegates IPA builds to EAS or a remote macOS agent.
- **Xcode cannot be auto-installed.** Apple forbids redistribution and requires an authenticated Apple ID download.
  Catalyst manages what surrounds Xcode — `xcode-select`, CocoaPods, simulators, signing — and guides the rest.
- **Android SDK licenses must be accepted by you.** Catalyst shows you the actual license text and records your
  consent. It will not silently pipe `yes` into `sdkmanager` on your behalf.

## Architecture in one diagram

```
┌────────────────────────────────┬───────────────────────────────┐
│   Desktop GUI (Tauri + React)  │   catalyst CLI (single binary)│
└────────────────┬───────────────┴───────────────┬───────────────┘
                 │        Engine API             │
                 │   (typed commands + events)   │
┌────────────────▼───────────────────────────────▼───────────────┐
│                        catalyst-core (Rust)                     │
│                                                                 │
│     Detect  ──▶  Plan  ──▶  Apply           Diagnose            │
│                    │                            │               │
│              (pure function)             (rule KB → LLM)        │
│                                                                 │
│   Capability registry: ToolchainProvider · ProjectAnalyzer ·    │
│   BuildTarget · DeviceProvider · RuleProvider · LogParser       │
└────────────────────────────┬────────────────────────────────────┘
                             │  Ports (traits)
        ┌────────────────────┴────────────────────┐
        │  Fs · CommandRunner · Http · Clock       │  real in prod,
        │  ProcessSpawner · Keychain               │  fake in tests
        └──────────────────────────────────────────┘
```

One Rust engine. Two frontends. Every OS interaction behind a trait, so the entire core is testable without an
Android SDK anywhere near the machine.

Full detail: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Documentation

**Start here**
- [`docs/RESEARCH.md`](docs/RESEARCH.md) — prior art, gap analysis, and the constraints that shaped everything
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — system design
- [`docs/adr/`](docs/adr/) — Architecture Decision Records

**Subsystems**
- [`docs/ENVIRONMENT_MODEL.md`](docs/ENVIRONMENT_MODEL.md) — the store, envs, and Plan/Apply
- [`docs/PLUGIN_SYSTEM.md`](docs/PLUGIN_SYSTEM.md) — capability contracts
- [`docs/ERROR_ENGINE.md`](docs/ERROR_ENGINE.md) — diagnostics and repair
- [`docs/AI_ENGINE.md`](docs/AI_ENGINE.md) — LLM fallback and log redaction
- [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md) — the version matrix as a data asset

**Planning**
- [`docs/MVP.md`](docs/MVP.md) · [`docs/ROADMAP.md`](docs/ROADMAP.md) · [`docs/PROJECT_STRUCTURE.md`](docs/PROJECT_STRUCTURE.md)
- [`docs/CLI_SPEC.md`](docs/CLI_SPEC.md) · [`docs/TESTING.md`](docs/TESTING.md) · [`docs/SECURITY.md`](docs/SECURITY.md)

**Working with AI coding agents**

[`AGENTS.md`](AGENTS.md) is the canonical instruction file, read natively by Cursor, Copilot, Antigravity, Codex,
Zed, and Aider. [`CLAUDE.md`](CLAUDE.md), [`.github/copilot-instructions.md`](.github/copilot-instructions.md),
[`.cursor/rules/`](.cursor/rules/), and [`.agents/AGENTS.md`](.agents/AGENTS.md) are thin adapters that point at it.
**Edit `AGENTS.md`; do not duplicate content into the others.**

## Naming

"Catalyst" is a working title and **should be changed before public launch**. It collides directly with
[Mac Catalyst](https://developer.apple.com/mac-catalyst/), Apple's framework for running iPad apps on macOS —
a mobile-development-adjacent product from the platform vendor we integrate with. This is a materially worse
collision than a generic name clash. See [`docs/adr/0013-naming.md`](docs/adr/0013-naming.md).

## License

Apache-2.0 (proposed — see [`docs/adr/0009-license-and-cla.md`](docs/adr/0009-license-and-cla.md)).
