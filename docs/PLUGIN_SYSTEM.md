# Plugin System

**Goal:** the core contains zero framework-specific logic, and adding Flutter support means adding a crate rather
than editing the engine.

**Non-goal (for v1):** loading arbitrary third-party code at runtime. See §5 for why, and the migration path.

---

## 1. The honest caveat, stated up front

A plugin API designed against exactly one implementation is not a plugin API. It is that implementation's internals
with `trait` in front of them. Catalyst's first plugin is Expo, and if we freeze the contracts around it we will
discover in six months that "framework-agnostic" means "Expo-shaped."

**Therefore:**

> `catalyst-plugin-api` stays at `0.x` and is explicitly documented as unstable until **two independent
> implementations** exist — Expo and React Native CLI (bare). Only after the second implementation has forced the
> contracts to bend do we cut `1.0` and offer stability guarantees.

This is written into [`ROADMAP.md`](ROADMAP.md) as a gate on the 1.0 release, not an aspiration.

---

## 2. Six capability contracts

Plugins are not monolithic. A plugin is a bundle of *capabilities*, and it implements only the ones it has something
to say about. The Expo plugin implements three; the Node toolchain plugin implements one.

```
                        ┌──────────────────────────┐
                        │   CAPABILITY REGISTRY    │
                        └────────────┬─────────────┘
       ┌──────────────┬──────────────┼──────────────┬──────────────┐
       ▼              ▼              ▼              ▼              ▼
┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
│ Toolchain  │ │  Project   │ │   Build    │ │   Device   │ │   Rule     │
│  Provider  │ │  Analyzer  │ │   Target   │ │  Provider  │ │  Provider  │
└────────────┘ └────────────┘ └────────────┘ └────────────┘ └────────────┘
                                                                  +
                                                            ┌────────────┐
                                                            │ LogParser  │
                                                            └────────────┘
```

### 2.1 `ToolchainProvider` — acquire and manage one tool

```rust
#[async_trait]
pub trait ToolchainProvider: Send + Sync {
    fn kind(&self) -> ToolKind;                    // Node | Jdk | AndroidSdk | Gradle | Watchman | …

    /// Read-only. Find every installation on this machine: managed, system, and PATH-resolved.
    async fn detect(&self, ctx: &DetectCtx) -> Result<Vec<Installation>>;

    /// Resolve a version request ("temurin@17") to a concrete, verifiable artifact.
    async fn resolve(&self, req: &VersionRequest, plat: Platform) -> Result<Resolution>;

    /// PURE. Emit the steps needed to reach `resolution` from `observed`. No I/O.
    fn plan_install(&self, resolution: &Resolution, observed: &[Installation]) -> Result<Vec<Step>>;

    /// PURE. How this tool contributes to a spawn environment.
    fn env_contribution(&self, inst: &Installation) -> EnvContribution;

    /// Verify an existing installation is intact and usable.
    async fn health(&self, inst: &Installation, ctx: &DetectCtx) -> Result<Health>;
}
```

Note what is missing: there is no `install()`. Providers **describe** work; only the Apply engine performs it.
That is what keeps providers testable and keeps mutation in one auditable place.

### 2.2 `ProjectAnalyzer` — understand a codebase

```rust
#[async_trait]
pub trait ProjectAnalyzer: Send + Sync {
    fn framework(&self) -> FrameworkId;

    /// Cheap check. Does this analyzer apply here? Confidence breaks ties between analyzers.
    async fn matches(&self, root: &Path, ctx: &DetectCtx) -> Result<Option<MatchConfidence>>;

    /// Full analysis: what this project is and what it requires.
    async fn analyze(&self, root: &Path, ctx: &DetectCtx) -> Result<ProjectFacts>;
}

pub struct ProjectFacts {
    pub framework: FrameworkId,
    pub framework_version: Option<Version>,     // e.g. Expo SDK 55
    pub requirements: Requirements,             // node, jdk, gradle, agp, kotlin, ndk …
    pub package_manager: Option<PackageManager>,
    pub native_dirs: NativeDirs,                // prebuild state: android/ and ios/ present?
    pub monorepo: Option<MonorepoLayout>,
    pub warnings: Vec<ProjectWarning>,
}
```

`Requirements` is populated by combining what the project *declares* (`package.json` engines, Gradle wrapper
properties, `build.gradle` AGP version) with what the [compatibility matrix](COMPATIBILITY.md) *knows*. The
analyzer supplies facts; it does not hardcode version tables — those are data, versioned separately.

### 2.3 `BuildTarget` — produce an artifact

```rust
#[async_trait]
pub trait BuildTarget: Send + Sync {
    fn id(&self) -> TargetId;                                   // android-apk | android-aab | ios-ipa | …
    fn supports(&self, facts: &ProjectFacts, host: Platform) -> Support;

    fn plan_build(&self, req: &BuildRequest, env: &ResolvedEnv) -> Result<Plan>;
    fn log_parser(&self) -> Option<Arc<dyn LogParser>>;
    fn artifacts(&self, workspace: &Path, req: &BuildRequest) -> Vec<ArtifactPattern>;
}

pub enum Support {
    Native,                                   // build locally
    RequiresHost(Platform),                   // e.g. ios-ipa RequiresHost(macOS)
    Delegated { provider: DelegateId },       // e.g. EAS
    Unsupported { reason: String },
}
```

`Support` is where the iOS reality from [`RESEARCH.md`](RESEARCH.md#21-ios) becomes a type. On Windows,
`ios-ipa.supports()` returns `RequiresHost(MacOS)`, and the UI renders "Build IPA" as a delegation to EAS with an
honest explanation — rather than a button that fails after four minutes. **The constraint is encoded, not
documented and forgotten.**

### 2.4 `DeviceProvider` — emulators and hardware

```rust
#[async_trait]
pub trait DeviceProvider: Send + Sync {
    async fn list(&self, ctx: &DetectCtx) -> Result<Vec<Device>>;
    async fn launch(&self, id: &DeviceId, ctx: &RunCtx) -> Result<DeviceHandle>;
    async fn install(&self, id: &DeviceId, artifact: &Path, ctx: &RunCtx) -> Result<()>;
    fn plan_create(&self, spec: &DeviceSpec) -> Result<Plan>;       // create an AVD
    async fn acceleration(&self, ctx: &DetectCtx) -> Result<AccelerationStatus>;
}
```

`acceleration()` exists as a first-class method because "the emulator won't start" is a top-tier support issue with
a genuinely intricate cause matrix (WHPX / AEHD / Hyper-V conflicts on Windows, KVM permissions on Linux,
Virtualization.framework on macOS). Burying it inside `launch()` would make it undiagnosable.

### 2.5 `RuleProvider` — contribute diagnostics

```rust
pub trait RuleProvider: Send + Sync {
    fn rules(&self) -> Vec<RuleSource>;      // embedded YAML, or a directory
    fn repairs(&self) -> Vec<Box<dyn RepairAction>>;
}

pub trait RepairAction: Send + Sync {
    fn id(&self) -> RepairId;
    /// PURE. Turn a matched diagnosis into a previewable plan.
    fn plan(&self, diag: &Diagnosis, ctx: &RepairCtx) -> Result<Plan>;
    fn risk(&self) -> RiskLevel;             // Safe | Destructive | Irreversible
}
```

Most rules are **pure data** and require no Rust at all — see [`ERROR_ENGINE.md`](ERROR_ENGINE.md). A first-time
contributor fixes a bad error message by adding a YAML file and a log fixture. That on-ramp is deliberate.

### 2.6 `LogParser` — structure tool output

```rust
pub trait LogParser: Send + Sync {
    fn parse_line(&self, line: &str, state: &mut ParserState) -> Vec<LogEvent>;
    fn finalize(&self, state: &ParserState) -> Vec<LogEvent>;
}
```

Turns Gradle's output into progress percentages, task names, warnings, and error regions. Stateful, because Java
stack traces and Gradle's `> Task :app:foo` blocks span many lines.

---

## 3. Registration

```rust
pub trait Plugin: Send + Sync {
    fn manifest(&self) -> PluginManifest;    // id, version, api_version, capabilities
    fn register(&self, reg: &mut Registry);
}
```

v1 uses static registration — compiled in, explicit, greppable:

```rust
// crates/catalyst-core/src/plugins.rs
pub fn builtin_plugins() -> Vec<Box<dyn Plugin>> {
    vec![
        Box::new(catalyst_toolchains::NodePlugin),
        Box::new(catalyst_toolchains::JdkPlugin),
        Box::new(catalyst_toolchains::AndroidSdkPlugin),
        Box::new(catalyst_toolchains::GradlePlugin),
        Box::new(catalyst_plugin_android::AndroidPlugin),
        Box::new(catalyst_plugin_expo::ExpoPlugin),
    ]
}
```

**This one file is the entire coupling surface between the core and every framework.** If a reviewer sees Expo
mentioned anywhere else in `catalyst-core`, that is a bug. CI enforces it:

```
grep -ri "expo\|flutter\|capacitor\|ionic" crates/catalyst-core/src/ --exclude=plugins.rs
→ must return nothing
```

A crude check, and effective precisely because it is crude.

---

## 4. Conflict resolution

Multiple analyzers can match one project — an Expo project *is* a React Native project.

- Each returns a `MatchConfidence`; the highest wins, ties are reported rather than silently resolved.
- Expo returns high confidence on `app.json`/`app.config.*` + the `expo` dependency; RN CLI returns medium on
  `react-native` alone. Expo therefore wins on an Expo project, and RN CLI wins on a bare one.
- Multiple `BuildTarget`s for the same `TargetId` is a hard error at registry construction, not a runtime surprise.
- Diagnostic rules **do** stack: several rules may match one failure, and the diagnosis presents them ranked by
  confidence. Build failures genuinely do have multiple contributing causes.

---

## 5. Why not dynamic plugins in v1

Catalyst downloads software, extracts archives, spawns processes, and writes to the filesystem. It is exactly the
kind of program a supply-chain attack wants to be inside. "Install this plugin to get Flutter support" is a
malware-distribution vector with a friendly UI.

Options assessed in [`RESEARCH.md §3.3`](RESEARCH.md#33-plugin-extensibility-mechanism):

| | Verdict |
|---|---|
| `dlopen` native plugins | Rejected — ABI fragility, zero isolation |
| Embedded JS runtime | Deferred — a second async model and an FFI surface for accessibility we can get another way |
| **Static Rust crates** | **v1** — no runtime attack surface, full type safety |
| **WASI Component Model** | **v2** — capability sandboxing by construction |

**Static plugins already deliver the property that matters.** The core is genuinely framework-agnostic; contributors
genuinely add frameworks without touching the engine. The only thing missing is *out-of-tree distribution*, and in
an open-source project, upstreaming a plugin is a feature, not a tax — it gets review, CI, and maintenance.

### The v2 migration path

WASI components are the right destination because sandboxing is structural rather than policy-based: a plugin
receives handles to precisely the directories and hosts it was granted, and cannot obtain more.

```
Manifest declares intent:            Host enforces it:

  [permissions]                        fs:   read  ~/.catalyst/store/**
  read  = ["store", "workspace"]              write ~/.catalyst/envs/<this-plugin>/**
  write = ["env"]                      net:  https://dl.google.com only
  net   = ["dl.google.com"]            exec: denied
  exec  = []
```

The capability traits in §2 are designed to survive this transition: they are `async`, they pass explicit context
objects instead of reaching for ambient state, and they return plain data rather than performing effects. Those
three properties are what make a WIT interface derivable later. Plugins will additionally require signed manifests
and an explicit trust prompt.

---

## 6. Writing a plugin (illustrative)

```
crates/catalyst-plugin-flutter/
├── Cargo.toml
├── src/
│   ├── lib.rs             impl Plugin
│   ├── analyzer.rs        impl ProjectAnalyzer   — pubspec.yaml, .metadata
│   ├── target.rs          impl BuildTarget       — flutter build apk / appbundle
│   └── toolchain.rs       impl ToolchainProvider — the Flutter SDK itself
├── rules/
│   └── *.yaml             diagnostic rules
├── fixtures/
│   └── *.log              golden logs, one per rule minimum
└── tests/
    ├── analyzer.rs        fake filesystem, no Flutter installed
    └── rules.rs           fixture → expected diagnosis
```

**No Flutter installation is required to develop or test this plugin.** All I/O goes through ports; tests use
`catalyst-testkit` fakes and recorded fixtures. That is the whole point of P3 in
[`ARCHITECTURE.md`](ARCHITECTURE.md#p3--every-os-interaction-goes-through-a-port).

---

## Related

[`ARCHITECTURE.md`](ARCHITECTURE.md) · [`adr/0005-plugin-model.md`](adr/0005-plugin-model.md) ·
[`ERROR_ENGINE.md`](ERROR_ENGINE.md) · [`TESTING.md`](TESTING.md) · [`CONTRIBUTING.md`](../CONTRIBUTING.md)
