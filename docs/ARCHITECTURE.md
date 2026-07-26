# Architecture

**Audience:** contributors and reviewers. **Status:** Phase 1 design, not yet implemented.

This document describes *how Catalyst is built*. For *why*, see [`RESEARCH.md`](RESEARCH.md) and [`adr/`](adr/).

---

## 1. Four principles that generate everything else

Almost every structural decision in this codebase falls out of four commitments. When a design question arises,
check it against these before inventing new policy.

### P1 — The engine is a library. The GUI is a client.

`catalyst-core` is a Rust library with no UI dependencies, no `println!`, and no assumption that a human is present.
The Tauri app and the CLI are both thin adapters over it. This is not a future-proofing gesture — it is what makes
the tool usable in CI, scriptable by power users, and testable at all.

**Consequence:** if a feature can only be expressed by clicking, it is designed wrong.

### P2 — Mutations are planned before they are applied.

Every action that changes the machine is a two-phase operation:

```
Plan:   (DesiredState, ObservedState) ──▶ Plan        pure function, zero I/O
Apply:  Plan ──▶ Journal + Events                      the only code that writes
```

Borrowed from Terraform, and it is the highest-leverage idea in the architecture:

| It gives us | How |
|---|---|
| **Trust** | The user sees exactly what will happen, with sizes and reversibility, before anything moves |
| **Testability** | Planners are pure functions — the hardest logic in the product is unit-testable with no filesystem |
| **`--dry-run`** | Free. Print the plan, don't apply it |
| **Rollback** | Apply writes a journal; failure unwinds it |
| **UI/CLI parity** | Both render the same `Plan` structure |

**Consequence:** there is no such thing as a "quick fix" that bypasses the planner. Repair actions emit Plans too.

### P3 — Every OS interaction goes through a port.

The core never calls `std::fs`, `std::process::Command`, or `reqwest` directly. It calls traits:

```rust
trait Fs           { fn read(&self, p: &Path) -> Result<Vec<u8>>; /* … */ }
trait CommandRunner{ fn run(&self, cmd: &Command) -> Result<Output>; /* … */ }
trait Http         { fn get(&self, url: &Url) -> Result<Response>; /* … */ }
trait Clock        { fn now(&self) -> DateTime<Utc>; }
trait Keychain     { fn get(&self, key: &str) -> Result<Option<Secret>>; }
```

Production wires real implementations. Tests wire fakes from `catalyst-testkit`.

**Consequence:** a contributor can write and test detection logic for the Android SDK **without having the Android
SDK installed.** This is the single biggest lever on contributor throughput, and it is why the trait boundary is
non-negotiable even when it feels like ceremony.

### P4 — The core knows nothing about Expo.

Framework knowledge lives entirely in plugins implementing capability traits. There is no `if project.is_expo()`
anywhere in `catalyst-core`. Adding Flutter support means adding a crate, not editing the engine.

**Consequence:** and the honest caveat — a contract with one implementation is a contract shaped like that
implementation. The plugin API stays `0.x` and explicitly unstable until **two** independent implementations
(Expo and React Native CLI bare) have validated it. See [`PLUGIN_SYSTEM.md`](PLUGIN_SYSTEM.md).

---

## 2. System overview

```
╔═══════════════════════════════════════════════════════════════════════╗
║  FRONTENDS                                                            ║
║  ┌─────────────────────────────┐   ┌───────────────────────────────┐ ║
║  │ Desktop GUI                 │   │ catalyst CLI                  │ ║
║  │ React + TS + Tailwind       │   │ single static binary          │ ║
║  │ TanStack Query · Zustand    │   │ human + --json output modes   │ ║
║  └──────────────┬──────────────┘   └───────────────┬───────────────┘ ║
╚═════════════════│════════════════════════════════════│═══════════════╝
                  │  Tauri IPC (typed commands +        │  direct calls
                  │  event channel)                     │
╔═════════════════▼════════════════════════════════════▼═══════════════╗
║  catalyst-core — THE ENGINE                                          ║
║                                                                       ║
║  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ ║
║  │  DETECT     │  │  PLAN       │  │  APPLY      │  │  DIAGNOSE   │ ║
║  │             │  │             │  │             │  │             │ ║
║  │ probe the   │─▶│ pure:       │─▶│ execute +   │  │ logs ──▶    │ ║
║  │ machine +   │  │ desired vs  │  │ journal +   │  │ rules ──▶   │ ║
║  │ the project │  │ observed    │  │ stream      │  │ diagnosis   │ ║
║  └─────────────┘  └─────────────┘  └─────────────┘  └──────┬──────┘ ║
║                                                             │        ║
║                                          repair emits a Plan ┘        ║
║                                                                       ║
║  ┌───────────────────────────────────────────────────────────────┐  ║
║  │  CAPABILITY REGISTRY                                           │  ║
║  │  ToolchainProvider · ProjectAnalyzer · BuildTarget ·           │  ║
║  │  DeviceProvider · RuleProvider · LogParser                     │  ║
║  └───────────────────────────────────────────────────────────────┘  ║
║  ┌───────────────────────────────────────────────────────────────┐  ║
║  │  SERVICES  store · env-resolver · download+verify · journal ·  │  ║
║  │            consent · event-bus · history(SQLite) · redaction   │  ║
║  └───────────────────────────────────────────────────────────────┘  ║
╚═════════════════════════════════│═════════════════════════════════════╝
                                  │  PORTS (traits)
╔═════════════════════════════════▼═════════════════════════════════════╗
║  ADAPTERS   Fs · CommandRunner · Http · Clock · ProcessSpawner ·      ║
║             Keychain          [real in prod  ·  fake in tests]        ║
╚═══════════════════════════════════════════════════════════════════════╝
```

### Crate map

| Crate | Responsibility | May depend on |
|---|---|---|
| `catalyst-ports` | Trait definitions only. No logic. | nothing |
| `catalyst-adapters` | Real implementations of ports | ports |
| `catalyst-testkit` | Fakes, fixture harness, plan assertions | ports |
| `catalyst-store` | Content-addressed store, env materialisation, journal, GC | ports |
| `catalyst-plugin-api` | Capability traits + shared domain types | ports, store |
| `catalyst-toolchains` | `ToolchainProvider` impls: node, jdk, android-sdk, gradle, watchman | plugin-api |
| `catalyst-diagnostics` | Rule loading, matching, confidence, repair→plan | plugin-api |
| `catalyst-ai` | LLM fallback client + redaction pipeline | plugin-api |
| `catalyst-plugin-expo` | Expo `ProjectAnalyzer` + `BuildTarget` + rules | plugin-api |
| `catalyst-plugin-android` | Android build/device/emulator capabilities | plugin-api |
| `catalyst-core` | Orchestration, registry, Engine API | all of the above |
| `catalyst-cli` | Argument parsing, human/JSON rendering | core |
| `catalyst-app` | Tauri commands, event bridging, window lifecycle | core |

**Enforced by CI:** `cargo-deny` plus a dependency-direction lint. `catalyst-core` must never depend on
`catalyst-cli` or `catalyst-app`. `catalyst-ports` must have no internal dependencies.

---

## 3. The four verbs

### 3.1 Detect

Two independent detection passes that must not be conflated:

**Machine detection** — what exists on this computer.

```
for each registered ToolchainProvider:
    probe managed store          →  versions Catalyst installed
    probe system locations       →  versions the user installed (Android Studio, Homebrew, nvm…)
    probe PATH                   →  what a plain terminal would actually resolve
    ⇒ ToolStatus { kind, installations[], active_in_shell, health }
```

Health is not a boolean. It is one of: `Ok`, `Missing`, `VersionMismatch`, `Corrupt`, `Shadowed`, `Unlicensed`,
`Unknown`. `Shadowed` — a correct version exists but something earlier on `PATH` wins — is a top-5 real-world
failure that no existing tool reports.

**Project detection** — what this codebase needs. Delegated to `ProjectAnalyzer` plugins, producing `ProjectFacts`:
framework and version, declared engine constraints, native directory presence, Gradle wrapper version, AGP version,
package manager, monorepo layout.

Detection is **read-only and never mutates**. It must be safe to run continuously.

### 3.2 Plan

```rust
fn plan(desired: &DesiredState, observed: &ObservedState) -> Result<Plan>
```

`DesiredState` comes from `catalyst.toml` + the compatibility matrix + user intent. `ObservedState` comes from
Detect. The function is **pure** — this is where the interesting logic lives and where the tests live.

```rust
struct Plan {
    id: PlanId,
    steps: Vec<Step>,              // a DAG, topologically ordered
    download_bytes: u64,
    disk_delta: i64,
    requires_consent: Vec<ConsentRequest>,   // e.g. Android SDK licenses
    requires_elevation: bool,                // v1: always false
    reversible: Reversibility,
}

enum Step {
    Download   { source: SourceRef, sha256: Hash, bytes: u64 },
    Verify     { artifact: ArtifactRef },
    Extract    { artifact: ArtifactRef, into: StorePath },
    Link       { from: StorePath, into: EnvPath, strategy: LinkStrategy },
    RunTool    { tool: ToolRef, args: Vec<String>, env: EnvSpec },
    WriteFile  { path: PathBuf, contents: Bytes, backup: bool },
    RecordConsent { license: LicenseId },
    GarbageCollect { paths: Vec<StorePath> },
}
```

Every step declares whether it is reversible and what undoing it means. Plans are serialisable — they can be
printed, diffed in tests, attached to bug reports, and replayed.

### 3.3 Apply

The only place in the codebase permitted to mutate the machine.

```
begin journal
for step in plan.steps:
      emit Event::StepStarted
      execute via ports
      append journal entry (with undo information)
      emit Event::StepProgress / StepFinished
on failure:
      emit Event::StepFailed
      unwind journal in reverse
      emit Event::RolledBack
commit journal → ~/.catalyst/state/journal/<plan-id>.json
```

Atomicity discipline: downloads land in `cache/downloads/.partial`, are verified, extracted to a temp directory,
then **atomically renamed** into the store. A store entry either fully exists or does not. Interrupted installs
never leave a half-populated toolchain — the single most common source of "it worked yesterday."

### 3.4 Diagnose

```
raw tool output
   │
   ├─▶ LogParser plugin       normalise, strip ANSI, join stack frames
   │
   ├─▶ SignalExtractor        pull structured facts (versions, task names, paths)
   │
   ├─▶ RuleMatcher            match against the rule KB, with ProjectFacts + ObservedState as context
   │        │
   │        ├── match ──▶ Diagnosis { cause, explanation, confidence, repair: Plan }
   │        │
   │        └── no match ──▶ [opt-in] redact ──▶ LLM ──▶ Diagnosis (lower confidence, no auto-repair)
   │                                                  └─▶ "propose a rule" → contributor PR
   ▼
Diagnosis rendered: explanation first, evidence second, full log always one click away
```

Detail in [`ERROR_ENGINE.md`](ERROR_ENGINE.md) and [`AI_ENGINE.md`](AI_ENGINE.md).

---

## 4. Engine API

One boundary, two transports. The GUI reaches it over Tauri IPC; the CLI calls it in-process. Defining it once,
in Rust types, keeps them honest.

**Commands** (request/response, `async`):

```
detect.machine()                    → MachineReport
detect.project(path)                → ProjectFacts
doctor.run(workspace)               → Vec<Finding>
plan.env(workspace)                 → Plan
plan.repair(finding_id)             → Plan
plan.apply(plan_id)                 → ApplyHandle
build.start(workspace, target)      → BuildHandle
devices.list()                      → Vec<Device>
devices.launch(device_id)           → ()
history.query(filter)               → Vec<BuildRecord>
store.gc(policy)                    → Plan
```

**Events** (one append-only stream, every event carries a `span_id` and `run_id`):

```
Progress { step, done, total, bytes_per_sec }
Log      { level, source, line }
StateChanged { entity, from, to }
Finding  { … }
Finished { outcome }
```

A single event stream rather than per-feature callbacks means the GUI, the CLI's progress renderer, the JSONL log
file, and the build-history recorder are all **the same consumer code with different sinks**. Anything that can be
watched can be logged, replayed, and asserted on in tests.

---

## 5. Concurrency and process model

- **One engine, one process.** No microservices, no daemon in v1. The GUI embeds the engine.
- **Tokio** multi-threaded runtime. Downloads and probes are concurrent; store mutations are serialised behind a
  per-store lock file (so a CLI invocation and the GUI cannot corrupt the store simultaneously).
- **External tools run as child processes** with a fully-constructed environment (see
  [`ENVIRONMENT_MODEL.md`](ENVIRONMENT_MODEL.md)), stdout/stderr streamed line-by-line into the event bus, never
  buffered to completion. A 12-minute Gradle build must show output at second one.
- **Cancellation is first-class.** Every long operation takes a `CancellationToken`; killing a build must kill the
  whole process tree (job objects on Windows, process groups on Unix — a genuine cross-platform hazard, since an
  orphaned Gradle daemon holding file locks is a support nightmare).

---

## 6. Persistence

| Data | Store | Rationale |
|---|---|---|
| Toolchain binaries | `~/.catalyst/store/` content-addressed | Dedup across projects; atomic; GC-able |
| Resolved environments | `~/.catalyst/envs/<hash>/` | Cheap to rebuild, safe to delete |
| Build history | SQLite (`state/history.db`) | Queryable, transactional, single file |
| Apply journals | JSON per plan | Human-readable in bug reports |
| Consent records | JSON, append-only | Auditable |
| Structured logs | JSONL, rotated | `jq`-able; ships with bug reports after redaction |
| User settings | TOML | Hand-editable |
| Project pinning | `catalyst.toml` + `catalyst.lock` **in the repo** | Committed; this is the onboarding fix |

No cloud, no account, no network dependency for core function in v1.

---

## 7. Failure philosophy

Catalyst exists because tools fail incomprehensibly. It must not do the same.

1. **Every error has an identity.** Typed errors with stable codes (`CAT-E0142`), not stringly-typed `anyhow`
   bubbling to the UI. Codes are documented and searchable.
2. **Every error carries context.** What was attempted, with what inputs, in which step of which plan.
3. **Errors propose next actions.** A rendered error without at least one actionable suggestion is a bug worth filing.
4. **Partial failure is normal and must be survivable.** Interrupted downloads resume. Interrupted applies roll back.
   Corrupt store entries are detected by hash and re-fetched rather than half-used.
5. **The engine never panics on user input.** Panics are for invariant violations only, and are caught at the
   frontend boundary and turned into a crash report the user can inspect before sending.

---

## 8. What is deliberately not in v1

Named here so contributors don't build them speculatively:

- Dynamic third-party plugin loading (v2, WASI — see [`adr/0005`](adr/0005-plugin-model.md))
- Any hosted backend, account system, or cloud sync
- Metro / dev-server management
- Flutter, Capacitor, Ionic, native iOS/Android plugins (the *contracts* must accommodate them; the *code* comes later)
- Remote build agents
- Telemetry beyond opt-in local-first crash reports
- Team/shared configuration features

---

## Related documents

[`ENVIRONMENT_MODEL.md`](ENVIRONMENT_MODEL.md) · [`PLUGIN_SYSTEM.md`](PLUGIN_SYSTEM.md) ·
[`ERROR_ENGINE.md`](ERROR_ENGINE.md) · [`AI_ENGINE.md`](AI_ENGINE.md) · [`COMPATIBILITY.md`](COMPATIBILITY.md) ·
[`SECURITY.md`](SECURITY.md) · [`TESTING.md`](TESTING.md) · [`PROJECT_STRUCTURE.md`](PROJECT_STRUCTURE.md)
