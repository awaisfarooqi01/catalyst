# Roadmap

Phases are gated by **exit criteria**, not by dates. A phase ends when its criteria are met.

```
 P1 ✅   P2        P3           P4              P5           P6         P7
 ───────────────────────────────────────────────────────────────────────────▶
 Research  API    Scaffold    MVP build     Harden 1.0   Frameworks  Plugins
 & arch    design  & CI       (Expo/Android)  & release   (RN/Flutter) (WASI)
                                                              │
                                                    plugin API frozen here
```

---

## Phase 1 — Research & architecture ✅ *complete*

**Delivered:** [`RESEARCH.md`](RESEARCH.md), [`ARCHITECTURE.md`](ARCHITECTURE.md),
[`ENVIRONMENT_MODEL.md`](ENVIRONMENT_MODEL.md), [`PLUGIN_SYSTEM.md`](PLUGIN_SYSTEM.md),
[`ERROR_ENGINE.md`](ERROR_ENGINE.md), [`AI_ENGINE.md`](AI_ENGINE.md), [`COMPATIBILITY.md`](COMPATIBILITY.md),
[`SECURITY.md`](SECURITY.md), [`TESTING.md`](TESTING.md), [`CLI_SPEC.md`](CLI_SPEC.md),
[`PROJECT_STRUCTURE.md`](PROJECT_STRUCTURE.md), [`MVP.md`](MVP.md), and ADRs 0001–0013.

---

## Phase 2 — API design & risk spikes

Design the contracts, and de-risk the four things most likely to invalidate them. **No product features.**

- [ ] `catalyst-ports` trait definitions
- [ ] `catalyst-plugin-api` capability traits (§2 of [`PLUGIN_SYSTEM.md`](PLUGIN_SYSTEM.md)), marked `0.x` unstable
- [ ] `Plan` / `Step` / `Journal` types, with serialisation and golden-diff tests
- [ ] Engine API command and event surface
- [ ] Rule YAML schema v1 + JSON Schema for editor validation
- [ ] Compatibility matrix schema v1
- [ ] Error code taxonomy (`CAT-Ennnn`)

**Spikes** — each answers a question that could force a redesign:

| Spike | Question |
|---|---|
| Windows linking | Do junctions + hardlinks give a usable env without Developer Mode, across volumes? |
| Gradle daemon | What happens to daemons when JDKs differ per project? Must Catalyst manage their lifecycle? |
| Android SDK adoption | Can an Android Studio SDK be used read-only from a composed env root without breaking either tool? |
| Process-tree kill | Reliable cancellation of Gradle + daemons on Windows job objects and Unix process groups |

**Exit:** all four spikes answered in writing, with ADRs where they changed a decision. Contracts compile and are
exercised by fakes — no real implementations required.

---

## Phase 3 — Scaffolding & CI

The repository becomes a place work can happen.

- [ ] Cargo workspace + pnpm workspace ([`PROJECT_STRUCTURE.md`](PROJECT_STRUCTURE.md))
- [ ] `catalyst-testkit` fakes and fixture harness
- [ ] Tauri shell that starts, and a CLI that runs `catalyst --version`
- [ ] CI: fmt, clippy `-D warnings`, `cargo deny`, tsc, eslint, tests, coverage, dependency-direction lint
- [ ] The `grep`-based core-purity check from [`PLUGIN_SYSTEM.md §3`](PLUGIN_SYSTEM.md#3-registration)
- [ ] Build matrix: windows-latest, macos-latest (arm64 + x64), ubuntu-latest
- [ ] Release automation: signed artifacts, notarisation, SLSA provenance, changelog from conventional commits
- [ ] Issue/PR templates, `CODEOWNERS`, `CONTRIBUTING.md`, `CODE_STYLE.md`
- [ ] Docs site published from `docs/`

**Exit:** a contributor can clone, run `cargo test && pnpm test` offline, and get a green build in under five
minutes on a clean machine.

---

## Phase 4 — MVP implementation

Ordered so that each step is demonstrable and the riskiest work lands first.

**4.1 Store & environment** — content-addressed store, download/verify/extract, atomic installs, resume,
linking strategies, env materialisation, journal + rollback, GC.
*Demo: `catalyst env sync` produces a working env from a lock file.*

**4.2 Toolchain providers** — Node (nodejs.org + SHASUMS), JDK (Foojay), Android SDK (`cmdline-tools`), Gradle,
license consent flow.
*Demo: `catalyst install jdk temurin@17` on a clean machine.*

**4.3 Detection & doctor** — machine and project detection, health states including `Shadowed`, compatibility
resolution, findings.
*Demo: `catalyst doctor` correctly reports a deliberately broken machine.*

**4.4 Rule engine** — matcher, context, confidence, repairs-as-plans, authoring commands, seed rules.
*Demo: `catalyst rule test --all` green; a JDK mismatch produces the right diagnosis from a fixture.*

**4.5 Build & devices** — Android build target, Gradle log parser, streaming, cancellation, history, emulator and
device providers, acceleration diagnostics.
*Demo: `catalyst build android --apk` end to end.*

**4.6 GUI** — dashboard, project view, doctor, plan preview, build view with live logs, history, settings.
*Demo: the full validating scenario from [`MVP.md`](MVP.md), via mouse only.*

**4.7 AI fallback** — redaction pipeline + fixtures, provider abstraction, preview UI, rule drafting.

**Exit:** all ten [Definition of Done](MVP.md#definition-of-done) criteria met.

---

## Phase 5 — Harden & release 1.0

- [ ] Beta on all three platforms; triage against real machines
- [ ] Rule KB expanded from field reports
- [ ] Performance: cold start < 2s, detection < 3s on a populated machine
- [ ] Full accessibility and i18n pass (extraction complete; English shipping, community translations open)
- [ ] Security review and threat-model validation
- [ ] Documentation site, video walkthrough, migration guide for existing setups

**Exit gate for 1.0:** everything above, **plus** the plugin API frozen — which requires Phase 6 to have started.

---

## Phase 6 — Second and third frameworks

**This phase exists to falsify the plugin API.** Its primary output is not features; it is the list of places
where the contracts turned out to be Expo-shaped.

- [ ] React Native CLI (bare) plugin — the closest neighbour, and the sharpest test of the `ProjectAnalyzer` /
      `BuildTarget` split
- [ ] Flutter plugin — a genuinely different toolchain (own SDK, own build system, `pubspec.yaml`)
- [ ] Matrix extended to RN and Flutter version chains
- [ ] **Plugin API `1.0`** — cut only after two independent implementations have forced revisions
      ([`PLUGIN_SYSTEM.md §1`](PLUGIN_SYSTEM.md#1-the-honest-caveat-stated-up-front))

---

## Phase 7 — Third-party plugins

- [ ] WASI Component Model plugin host; capability manifests; signature verification and trust prompts
- [ ] Plugin registry and discovery
- [ ] First-party plugins migrated to validate the interface (and to eat our own dogfood)
- [ ] Plugin development kit and template

---

## Beyond

Ordered by expected value, not by how interesting they are to build.

| | |
|---|---|
| **iOS depth (macOS)** | Local IPA builds, simulator management, signing via App Store Connect API keys, `xcodes`-style Xcode version management |
| **Team environments** | Shared `catalyst.toml` policy, org-wide pinning, corporate mirrors and offline installers — the enterprise unlock |
| **CI parity** | A first-class GitHub Actions action consuming the same lock file. Same env locally and in CI, from one source. |
| **Remote build agents** | Self-hosted macOS/Linux builders for teams who want EAS ergonomics on their own hardware |
| **Native Android / iOS projects** | Non-JS mobile projects — the contracts already permit this |
| **Deeper analysis** | Dependency visualisation, SDK compatibility graphs, build performance profiling, crash analytics |
| **Capacitor / Ionic** | Straightforward once the plugin API is stable |

---

## Anti-roadmap

Things repeatedly requested for tools in this category that Catalyst should decline:

- **Becoming an IDE or editor.** VS Code and Android Studio exist. Catalyst manages the environment around them.
- **Becoming a CI service.** EAS, Bitrise, and Codemagic exist. Catalyst should make them easier to use, and
  generate their configuration from the same lock file.
- **A package manager for JS dependencies.** npm/pnpm/yarn/bun exist and are not the problem.
- **Engagement features.** See the closing note of [`MVP.md`](MVP.md#success-metrics-post-launch): success is
  developers needing Catalyst less.
