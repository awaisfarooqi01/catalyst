# ADR 0001 — Tauri v2 with a Rust core

**Status:** Accepted · 2026-07 · Supersedes nothing

## Context

Catalyst needs a desktop GUI **and** a headless CLI. The CLI is not a convenience: it is required for CI usage,
for scripting, and for testing the engine without a display server ([`CLI_SPEC.md`](../CLI_SPEC.md)).

The engine's actual work is process orchestration, filesystem manipulation, archive extraction, hash verification,
and HTTP — not rendering. Candidates evaluated: Tauri v2, Electron, Neutralino, Flutter Desktop, Qt
([`RESEARCH.md §3.1`](../RESEARCH.md#31-desktop-shell)).

## Decision

**Tauri v2 with the engine as a Rust library (`catalyst-core`), and a React + TypeScript + Tailwind UI.**

The decisive factor is not size or memory. It is that `catalyst-core` **compiles into both the GUI and a
single-binary CLI with no duplicated engine**. With Electron, shipping a real CLI means bundling a Node runtime
(SEA or `pkg`) — heavier, slower to start, and clumsier to distribute into CI images.

Supporting factors: ~5–10 MB installs and ~40 MB idle RAM versus ~80–150 MB and ~170 MB, which matters for a tool
running alongside an emulator, Metro, and Android Studio; and a capability-based security model that is meaningful
for a program that installs software.

## Consequences

**Positive**
- One engine, two frontends. No drift, no duplicated logic, one test suite.
- Rust's type system suits an error-heavy, concurrency-heavy orchestration domain.
- CLI ships as a static binary — trivial to drop into a CI image.
- Tauri's allowlist means the UI has no ambient filesystem or shell access ([`SECURITY.md`](../SECURITY.md)).

**Negative**
- **Smaller contributor pool.** Rust is a real barrier for an OSS project targeting "hundreds of contributors."
- **WebKitGTK on Linux is a documented liability** — blank windows on NVIDIA, rendering artifacts, WebGL slow
  paths, and packaging churn between `libwebkit2gtk-4.0` and `4.1`.
- Two languages, therefore an IPC boundary and generated type bindings.

**Mitigations**
- Rust is confined to the engine. The UI is entirely TypeScript, and **the highest-volume contribution path — 
  diagnostic rules — is YAML with no compilation at all** ([`ERROR_ENGINE.md §6`](../ERROR_ENGINE.md#6-contributing-a-rule)).
- Ports-and-adapters means contributors write pure functions with fakes, not systems code
  ([`TESTING.md`](../TESTING.md)).
- Linux: conservative UI (no WebGL, no exotic CSS), Linux in the CI matrix, `WEBKIT_DISABLE_DMABUF_RENDERER=1`
  documented as a known workaround.
- TS bindings generated from Rust types and committed; CI fails if regeneration produces a diff.

## Alternatives considered

**Electron + Node/TypeScript.** Genuinely competitive — maximum contributor accessibility, uniform Chromium,
mature signing and update tooling, and Expo Orbit itself is Electron. Rejected because the CLI story is materially
worse and the footprint is poor for a tool that coexists with heavy processes. This was the closest call in the
document.

**Rust core + Electron UI.** Gets the single-binary CLI and dodges WebKitGTK. Rejected: worst-case footprint, two
languages *and* a sidecar IPC boundary, most complex release pipeline.

**Neutralino.** Too small an ecosystem for a project of this scope.

**Flutter Desktop.** Would mean Dart for a team whose UI contributors are web developers, and no reuse of the React
ecosystem.

**Qt.** Excellent native results, wrong contributor profile entirely.
