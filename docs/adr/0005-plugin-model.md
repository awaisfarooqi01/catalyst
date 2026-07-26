# ADR 0005 — Static plugins in v1; WASI components in v2

**Status:** Accepted · 2026-07

## Context

The brief required that "everything should be plugins" and that "the core knows nothing about Expo," with
third-party contributors able to add plugins without modifying the core.

Two separable requirements hide inside that:

1. **Architectural decoupling** — the core contains no framework-specific logic.
2. **Out-of-tree distribution** — third parties ship plugins independently of the repository.

(1) is essential and cheap. (2) is expensive and carries real risk: Catalyst downloads software, extracts archives,
spawns processes, and writes to disk. "Install this plugin for Flutter support" is a malware distribution channel
with a friendly UI ([`SECURITY.md` T6](../SECURITY.md#threat-model)).

## Decision

**v1: first-party plugins as compiled-in Rust crates behind stable capability traits. No dynamic loading.**
**v2: a WASI Component Model host for third-party plugins, with signed manifests and capability sandboxing.**

Six capability contracts — `ToolchainProvider`, `ProjectAnalyzer`, `BuildTarget`, `DeviceProvider`, `RuleProvider`,
`LogParser` ([`PLUGIN_SYSTEM.md §2`](../PLUGIN_SYSTEM.md#2-six-capability-contracts)).

Registration is a single file, `catalyst-core/src/plugins.rs`, which is the **entire coupling surface** between the
core and every framework. CI enforces purity with a deliberately crude grep:

```
grep -ri "expo\|flutter\|capacitor\|ionic" crates/catalyst-core/src/ --exclude=plugins.rs   →  must be empty
```

**The plugin API stays `0.x` and explicitly unstable until two independent implementations exist** (Expo and
React Native CLI bare). A contract designed against one implementation is that implementation's internals with
`trait` in front of them. Freezing it early would bake Expo's shape into a nominally framework-agnostic API. This
is a gate on the 1.0 release in [`ROADMAP.md`](../ROADMAP.md#phase-6--second-and-third-frameworks), not an
aspiration.

## Consequences

**Positive**
- Requirement (1) — the property that actually matters — is fully delivered in v1.
- Zero runtime attack surface. No dynamic code loading, no signature infrastructure needed yet.
- Full type safety and ordinary debugging across the plugin boundary.
- In an OSS project, upstreaming a plugin is a *feature*: it gets review, CI, and maintenance.
- Not committing to a dynamic ABI in v1 means the contracts can still change as we learn.

**Negative**
- Third parties cannot ship plugins independently until v2.
- Every plugin lives in our repository and our release cadence.
- Plugin authors must write Rust — narrower than a JS plugin API would be.

**Mitigations**
- The **highest-volume extension path needs no code at all**: diagnostic rules are YAML data
  ([ADR 0004](0004-diagnostics-engine.md)). Most people who want to extend Catalyst want to fix an error message.
- `catalyst --json --stream` exposes the full event bus, so alternative frontends are possible today without Rust
  ([`CLI_SPEC.md`](../CLI_SPEC.md#output-modes)).
- The contracts are designed for the v2 transition: `async`, explicit context objects instead of ambient state, and
  data returns instead of effects. Those three properties are what make a WIT interface derivable later.

## Why WASI for v2

Sandboxing becomes structural rather than policy-based. A component receives handles to precisely the directories
and hosts it was granted and cannot obtain more — which is the correct security posture for third-party code inside
a program that installs software. It is also polyglot (Rust, TypeScript via `jco`, Go), which recovers most of the
accessibility lost by not using a JS plugin API.

## Alternatives considered

**Dynamic native plugins (`dlopen`).** Rejected: Rust has no stable ABI, and it provides zero isolation for
arbitrary third-party code in a privileged process.

**Embedded JS runtime (Deno core / QuickJS) for TypeScript plugins.** Genuinely attractive for contributor
accessibility. Deferred: it adds a runtime, an FFI surface, and a second async model — significant complexity for
accessibility that rules-as-data already provides for the common case.

**Sidecar processes per plugin.** Good for wrapping existing CLI tools, poor as a general model: process-per-plugin
overhead and an IPC schema that sprawls.

**No plugin abstraction at all in v1.** Fastest path to an MVP, and rejected because retrofitting the boundary
after Expo assumptions have spread through the core is far more expensive than defining it now — even while the
contracts remain unstable.
