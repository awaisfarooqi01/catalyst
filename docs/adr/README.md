# Architecture Decision Records

Each ADR captures one decision, the context that forced it, and what it costs. ADRs are **immutable once accepted**
— when a decision changes, write a new ADR that supersedes the old one and update the status line. Rewriting
history here destroys the reason the records exist.

**Format:** Context · Decision · Consequences · Alternatives considered.
**Statuses:** `Proposed` · `Accepted` · `Superseded by NNNN` · `Deprecated`.

Write an ADR when a decision is expensive to reverse, will be questioned by a future contributor, or was contested.
Do not write one for routine choices.

| # | Title | Status |
|---|---|---|
| [0001](0001-desktop-stack.md) | Tauri v2 with a Rust core | Accepted |
| [0002](0002-hermetic-environment.md) | Hermetic toolchain store; never mutate global environment | Accepted |
| [0003](0003-plan-apply.md) | Plan/Apply execution model | Accepted |
| [0004](0004-diagnostics-engine.md) | Deterministic rule KB before LLM diagnosis | Accepted |
| [0005](0005-plugin-model.md) | Static plugins in v1; WASI components in v2 | Accepted |
| [0006](0006-mvp-scope.md) | MVP: three OSes, Android target, iOS detect-and-delegate | Accepted |
| [0007](0007-jdk-acquisition.md) | Foojay Disco API and Temurin for JDK acquisition | Accepted |
| [0008](0008-license-consent.md) | Explicit, recorded consent for Android SDK licenses | Accepted |
| [0009](0009-license-and-cla.md) | Apache-2.0 with DCO sign-off | Accepted |
| [0010](0010-compatibility-matrix.md) | Compatibility matrix as versioned, published data | Accepted |
| [0011](0011-monorepo-and-frontend.md) | Monorepo; TanStack Query + Zustand | Accepted |
| [0012](0012-telemetry.md) | Telemetry opt-in and off by default | Accepted |
| [0013](0013-naming.md) | Rename before public launch | Proposed |
