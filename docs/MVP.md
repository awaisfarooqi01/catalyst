# MVP Definition

**Scope:** Windows + macOS + Linux desktop app. Expo projects. Android build target. iOS detect-and-delegate.
(Confirmed decision — see [`adr/0006-mvp-scope.md`](adr/0006-mvp-scope.md).)

---

## The one sentence

> A developer with a fresh machine and an Expo repository gets a working Android APK without opening a terminal,
> reading documentation, or installing Android Studio.

If a change does not serve that sentence, it is not in the MVP.

---

## The validating scenario

This is the acceptance test for the entire release. It runs in CI on all three platforms.

```
GIVEN   a machine with no Node, no JDK, and no Android SDK
WHEN    the user installs Catalyst, opens an Expo 55 project, and clicks "Set up environment"
THEN    Catalyst detects nothing is installed
AND     shows a plan: Node 20.19.4, Temurin JDK 17, Android SDK 35, build-tools 35.0.0  (~2.4 GB)
AND     presents the Android SDK license for explicit acceptance
AND     applies the plan with visible progress, resuming cleanly if interrupted
WHEN    the user clicks "Build APK"
THEN    a debug APK is produced
AND     the build appears in history with duration, warnings, and full log
AND     the user's global PATH, JAVA_HOME, and ANDROID_HOME are unchanged
```

And the failure path, which matters just as much:

```
GIVEN   the same project with a deliberately broken environment (JDK 23 pinned)
WHEN    the user clicks "Build APK"
THEN    the build fails
AND     Catalyst reports "Your Java version is too new for this project", not a Gradle stack trace
AND     offers a previewable, reversible one-click fix
AND     applying it makes the build succeed
```

---

## In scope

### Environment
- [ ] Detect: Node, npm/pnpm/yarn/bun, JDK, Android SDK, platform-tools, build-tools, NDK, emulator, ADB, Gradle, Watchman, Expo CLI, EAS CLI
- [ ] Detect iOS-side tools on macOS (Xcode, `xcode-select`, CocoaPods, simulators) — report only
- [ ] Health states: `Ok` · `Missing` · `VersionMismatch` · `Corrupt` · `Shadowed` · `Unlicensed`
- [ ] Content-addressed store with atomic installs and resume
- [ ] Env materialisation with junction/symlink/hardlink/copy strategy resolution
- [ ] `catalyst.toml` + `catalyst.lock`, multi-platform lock entries
- [ ] Adopt-in-place for an existing Android Studio SDK
- [ ] Store GC with previewed plans
- [ ] PATH analysis (diagnose only — no global mutation)

### Acquisition
- [ ] Node via nodejs.org dist + `SHASUMS256.txt` verification
- [ ] JDK via Foojay Disco API, Temurin default
- [ ] Android SDK via official `cmdline-tools` + `sdkmanager`
- [ ] Android SDK license consent UI with recorded acceptance
- [ ] Resumable downloads, sha256 verification, atomic extraction, zip-slip protection

### Diagnostics
- [ ] Rule engine with YAML rules + golden fixtures
- [ ] ~60 seed rules across JDK / SDK / Gradle / Expo / Node / Windows / emulator
- [ ] Compatibility matrix for Expo 53–55 and their dependency chains
- [ ] Repairs as Plans, with risk levels
- [ ] `catalyst rule new` / `test` authoring workflow
- [ ] LLM fallback: BYO key, redaction pipeline, mandatory preview, **off by default**

### Build & run
- [ ] Build Android APK (debug/release) and AAB
- [ ] Streaming log output with Gradle-aware parsing and progress
- [ ] Cancel a build, including full process-tree termination
- [ ] Clean caches (Gradle, Metro, `node_modules`) as previewed destructive plans
- [ ] List and launch Android emulators; create an AVD
- [ ] Detect physical devices via ADB; install and launch
- [ ] Emulator acceleration diagnostics (WHPX/AEHD/Hyper-V/KVM)
- [ ] Build history in SQLite: timestamp, duration, result, artifacts, warnings, errors, full log

### Foundations
- [ ] `catalyst` CLI at parity with the GUI for every engine operation
- [ ] `--json` output on every command
- [ ] Structured JSONL event log
- [ ] Six capability contracts, with Expo and Android as the first implementations
- [ ] Signed, auto-updating releases for all three platforms
- [ ] Crash reports: local-first, previewed and redacted before sending

---

## Explicitly out of scope for v1

Listed so nobody builds them speculatively:

| Deferred | Why |
|---|---|
| Local iOS builds | macOS-only and Xcode-gated; v1 detects and delegates to EAS |
| Automated Xcode installation | Apple forbids it ([`RESEARCH.md §2.1`](RESEARCH.md#21-ios)) |
| Flutter / Capacitor / Ionic / RN CLI plugins | Contracts must accommodate them; code comes after the API is validated |
| Dynamic third-party plugin loading | v2, via WASI ([`adr/0005`](adr/0005-plugin-model.md)) |
| Any hosted backend, accounts, cloud sync, team features | No backend in v1 |
| Metro / dev-server management | Different problem domain |
| Remote build agents, CI generation, analytics dashboards | Post-1.0 |
| Telemetry beyond opt-in crash reports | [`adr/0012`](adr/0012-telemetry.md) |

---

## Definition of done

The MVP ships when **all** of the following hold:

1. The validating scenario passes on Windows, macOS, and Linux in CI, from a clean image.
2. The failure-path scenario passes on all three.
3. Rule KB coverage: ≥60 rules, every one with a positive and a negative fixture, 100% fixture pass rate.
4. Compatibility matrix verified by nightly CI for Expo 53, 54, 55 on all three hosts.
5. Full CLI/GUI parity — no engine operation is GUI-only.
6. Uninstall verified clean: after `rm -rf ~/.catalyst`, no residue and no modification to the user's shell
   profile, registry `PATH`, or existing Android Studio install.
7. `cargo test` requires no Android SDK, no JDK, and no network.
8. Every documented error code resolves to a documentation entry.
9. Security review complete: download verification, archive traversal protection, keychain usage, redaction fixtures.
10. Accessibility pass: full keyboard navigation, screen-reader labels, WCAG AA contrast, respects reduced motion.

---

## Success metrics (post-launch)

| Metric | Target | Why this one |
|---|---|---|
| Time from install to first successful APK, clean machine | < 25 min (mostly download) | The core promise |
| Build failures producing an actionable diagnosis | > 80% | Measures the rule KB, the actual product |
| Diagnoses reported as wrong | < 5% | A wrong confident answer is worse than none |
| Repairs that resolve the failure | > 90% | Measures whether "one click" is real |
| Crash-free sessions | > 99.5% | Table stakes for a tool people trust with their machine |

Deliberately **not** a metric: daily active use. Catalyst succeeding means developers stop needing it and go build
their products. Optimising for engagement would corrupt every other decision in this document.
