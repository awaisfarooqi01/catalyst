# Research & Gap Analysis

**Phase 1 deliverable.** Conducted July 2026. This document establishes what already exists, where the genuine
gap is, and which constraints are immovable. Every architectural decision downstream traces back to something here.

---

## 1. Prior art

### 1.1 Tools that overlap with Catalyst

| Tool | What it genuinely solves | Where it stops |
|---|---|---|
| **Expo Orbit** (Electron, OSS, by Expo) | Launch EAS builds, local `.apk`/`.app` files, and Snacks onto simulators/devices from the menu bar | No toolchain management, no diagnosis, no local builds, no environment repair. Deliberately narrow. |
| **`expo-doctor`** | Validates project packages against React Native Directory; checks app config sync | Explicitly advisory. Documentation states that when it cannot fix an issue it "displays a message and a helpful link." Project-scoped — it does not know or care what is installed on the machine. |
| **`react-native doctor`** (2019) | Checks for Node, Watchman, JDK, Android SDK; attempts some fixes | Effectively unmaintained relative to the ecosystem's churn; narrow fix set; CLI-only. |
| **Android Studio SDK Manager** | Best-in-class Android SDK/NDK/build-tools management | Android only. Assumes a working JDK already exists. Knows nothing about Node, Expo, or whether your SDK version fits your project. Requires the full IDE. |
| **`mise` / `asdf`** (+ `mise-plugins/mise-android-sdk`) | Genuinely good polyglot version pinning, including an Android SDK plugin | CLI-only, no GUI, no diagnosis, no build orchestration, no license consent flow. Weak Windows story (shim/shell-hook model is Unix-shaped). |
| **Devbox / Nix / devenv** | True hermeticity and reproducibility | Poor Windows support. Android emulator needs KVM/hardware acceleration and fits the model badly. Nix's learning curve is a non-starter for the target user. |
| **EAS Build** | Removes the local environment problem entirely by moving builds to the cloud | Queue times, cost, slow iteration loop, and it does not help the developer's local `expo run:android` at all. |
| **`xcodes` / XcodesApp** | Excellent Xcode version management on macOS | macOS-only, Xcode-only. Valuable prior art and evidence of Apple's hard limits. |
| **Standalone Android SDK Manager GUIs** (community) | Wrap `sdkmanager`/`avdmanager`, some set user PATH | Unmaintained hobby projects; single-tool scope; several auto-accept licenses with no consent UX. |

### 1.2 The shape of the gap

Plot the tools against two axes — *breadth of toolchain covered* and *depth of capability* — and the picture is clear:

```
                          DEPTH OF CAPABILITY
              detect  →  acquire  →  pin  →  diagnose  →  repair  →  build

  Node only     nvm/fnm/volta ████████████
  Java only     SDKMAN/jenv   ████████████
  Android only  SDK Manager   ████████████████
  Polyglot      mise/asdf     ████████████████
  Everything    Nix/Devbox    ████████████████████        (but not on Windows)
  Project       expo-doctor        ████                    (advisory only)
  Launch        Expo Orbit                          ████
  Cloud         EAS                                            ██████

  CATALYST                    ████████████████████████████████████████
```

**No tool owns the union of detect → acquire → pin → diagnose → repair → build across the mobile toolchain,
cross-platform, with a GUI.** That is the gap. It is not a UI gap; it is an integration gap.

### 1.3 The finding that matters most

While researching the Expo SDK ↔ Node ↔ JDK ↔ Gradle ↔ AGP ↔ Kotlin version relationships, **no consolidated,
machine-readable compatibility matrix could be found anywhere.** The information exists only as prose scattered
across:

- Expo changelogs (SDK 54 bumped minimum Node to 20.19.4)
- Gradle's own compatibility tables (JVM 17–26 to run Gradle)
- AGP release notes (AGP 8.7 → Gradle 8.9, build-tools 34.0.0, JDK 17, NDK 27.0.12077973)
- GitHub issues where people discover incompatibilities the hard way (e.g. `expo/expo#39380`: SDK 53 fails on
  AGP 8.5.1 + Gradle 8.7 with an unresolved Kotlin reference in `expo-modules-autolinking`)

**This absence is the product opportunity.** A versioned, tested, community-maintained compatibility matrix is a
harder asset to replicate than any UI, and it is the input that makes every other feature — doctor, repair,
project analysis, upgrade guidance — actually correct rather than merely plausible. See
[`COMPATIBILITY.md`](COMPATIBILITY.md).

---

## 2. Immovable constraints

These are not engineering problems. Designing around them is mandatory; pretending they don't exist is how the
project loses credibility in its first week.

### 2.1 iOS

| Constraint | Consequence for Catalyst |
|---|---|
| IPA builds require macOS and Xcode's toolchain | Windows/Linux can **never** build IPAs locally. The button must delegate to EAS or a remote macOS agent, and say so. |
| Xcode cannot be redistributed or bundled | Catalyst can never "install Xcode" the way it installs a JDK. |
| Xcode downloads require authenticated Apple ID (~15 GB) | Best case is what `xcodes` does: prompt for credentials, store in the OS keychain, drive the download. Never silent. |
| `xcodebuild -license` requires `sudo` | License acceptance is an explicit, elevated, user-performed act. |
| Apple IDs cannot be added to Xcode programmatically | Signing automation must use App Store Connect API keys (`authenticationKeyID` / `authenticationKeyIssuerID`), not account injection. |

**Decision:** v1 treats iOS as *detect-and-guide*. Report state honestly, manage the surroundings (CocoaPods,
Watchman, `xcode-select`, simulators), delegate the build. See [`adr/0006-mvp-scope.md`](adr/0006-mvp-scope.md).

### 2.2 Android SDK licensing

Every CI guide on the internet recommends `yes | sdkmanager --licenses`, or copying `licenses/android-sdk-license`
hash files into the repo. These are pragmatic hacks for machines nobody is legally representing.

**A shipped product doing this silently on a developer's behalf is different in kind.** License acceptance is a
legal act by a person. Catalyst's design:

1. Render the actual license text in the UI.
2. Require an explicit action to accept.
3. Record the consent — who, what, which license hash, what time — in `~/.catalyst/state/consents/`.
4. Only then write the acceptance hash files.
5. Provide `catalyst licenses accept --all` for CI, where the operator is knowingly representing the machine.

This costs one screen and buys the project the right to be used inside companies.

### 2.3 JDK distribution

Oracle JDK's license makes redistribution and unattended download a liability. The correct sources are the
freely-redistributable builds: **Eclipse Temurin** (GPLv2+CPE), Azul Zulu, Amazon Corretto, Microsoft Build of
OpenJDK.

**The right acquisition mechanism already exists: the [Foojay Disco API](https://api.foojay.io).** It is the
vendor-neutral JDK discovery and download API that *Gradle's own toolchain resolver plugin uses*
(`org.gradle.toolchains.foojay-resolver-convention`), and which Android Studio adopted for automatic JDK
provisioning. Using it means Catalyst resolves JDKs the same way Gradle does — which is exactly the behaviour we
want when the entire point is to stop Gradle and the environment from disagreeing.

**Decision:** Foojay Disco API for discovery/download, Temurin as default distribution, with per-project override.
See [`adr/0007-jdk-acquisition.md`](adr/0007-jdk-acquisition.md).

### 2.4 Windows

Windows is where the pain is worst and where the naive approaches break. Documented hazards Catalyst must design
around from day one:

- **`PATH` length limit.** The user `PATH` registry value has a practical ~2047-character limit in several code
  paths. Tools that append to it eventually corrupt it. *This alone justifies the hermetic model.*
- **`MAX_PATH` (260 chars).** Gradle caches plus `node_modules` blow through it. Store paths must be short and
  shallow (`~/.catalyst`, not a nested workspace directory).
- **Symlink privilege.** Creating symlinks requires Developer Mode or admin. **Directory junctions and hardlinks
  do not.** The store's linking layer must prefer junctions/hardlinks, with copy as a last resort.
- **Defender real-time scanning** massively degrades Gradle and Metro performance. Catalyst should detect this and
  *offer* exclusion guidance — never apply it silently.
- **Spaces and non-ASCII in usernames** break several Android toolchain components. Detect and warn early.
- **Emulator acceleration** (HAXM is deprecated in favour of AEHD/WHPX; Hyper-V conflicts) is a top source of
  "emulator won't start."

### 2.5 Log privacy

Build logs routinely contain: absolute paths with real usernames, keystore paths and sometimes passwords,
`EXPO_TOKEN`, `EAS_*` credentials, API keys injected as env vars, git remotes with embedded tokens, and internal
hostnames.

Any feature that transmits a log — LLM diagnosis, crash reporting, "share this build" — requires a redaction
pipeline **and** a preview of exactly what will leave the machine. Default off. See [`AI_ENGINE.md`](AI_ENGINE.md).

---

## 3. Technology evaluation

### 3.1 Desktop shell

Measurements below are drawn from published 2026 benchmarks; treat as directional, not precise.

| | **Tauri v2** | **Electron** | **Neutralino** | **Flutter Desktop** | **Qt** |
|---|---|---|---|---|---|
| Install size | 5–10 MB | 80–150 MB | ~2 MB | ~20 MB | ~15 MB |
| Idle RAM | ~40 MB | ~170 MB | Low | ~60 MB | Low |
| Cold start | ~380 ms | ~1420 ms | Fast | Fast | Fast |
| Render consistency | **Per-OS webview** | Uniform Chromium | Per-OS webview | Uniform (own engine) | Uniform |
| Core language | Rust | Node/JS | C++/JS | Dart | C++ |
| Contributor pool for this domain | Medium | **Very large** | Small | Medium | Small |
| Security model | **Capability-based** | Full Node in main | Weak | N/A | N/A |
| Single-binary CLI from same core | **Yes, natively** | Needs bundled Node | No | Awkward | Yes |

**Tauri's real liability is WebKitGTK on Linux**, and it should be stated plainly rather than glossed over. The
Tauri project itself documents Linux graphics issues; community discussions report blank windows on NVIDIA,
rendering artifacts, WebGL falling to slow paths, and packaging churn between `libwebkit2gtk-4.0` and `4.1` across
Ubuntu/Debian releases. Mitigation: keep the UI conservative (no WebGL, no exotic CSS), test Linux in CI, and
document `WEBKIT_DISABLE_DMABUF_RENDERER=1` as a known workaround.

**Decision: Tauri v2 + Rust core.** The decisive argument is not size or memory — it is that
**`catalyst-core` compiles into both the GUI and a single-binary CLI with no duplicated engine.** For a tool whose
work is process orchestration, filesystem manipulation, archive extraction, hash verification, and HTTP — and
which must run headless in CI — Rust is the correct language and the shared-core property is worth more than the
contributor-pool advantage Electron would have bought. See [`adr/0001-desktop-stack.md`](adr/0001-desktop-stack.md).

### 3.2 Frontend state management

The brief asks to evaluate Zustand / Redux / TanStack Store / Jotai / Signals. With a Rust core, this question is
smaller than it looks: **almost all application state lives in the core**, not the UI. The UI is a view over
streamed engine state.

- **TanStack Query** — for engine command results and cache invalidation. It is the right shape for
  request/response-plus-subscription over the Tauri IPC boundary.
- **Zustand** — for genuinely local UI state (selected tab, panel sizes, modal stack). Small, unopinionated.
- **Redux** — rejected. Ceremony without benefit when the source of truth is out-of-process.
- **Jotai / Signals** — rejected as unnecessary. Atom-level granularity solves a re-render problem this UI won't have.

Keep it boring. See [`adr/0011-monorepo-and-frontend.md`](adr/0011-monorepo-and-frontend.md).

### 3.3 Plugin extensibility mechanism

| Approach | Verdict |
|---|---|
| Dynamic native libraries (`dlopen`) | **No.** ABI instability, zero sandboxing, arbitrary code execution in a process that installs software. |
| Embedded JS runtime (Deno/QuickJS) for TS plugins | Attractive for contributor accessibility, but adds a runtime, an FFI surface, and a second async model. Deferred. |
| Sidecar processes | Good for wrapping existing tools; poor as a general plugin model (process-per-plugin overhead, IPC schema sprawl). |
| **WASI Component Model** | **The right long-term answer.** Capability-based sandboxing by construction — a plugin gets exactly the filesystem and network access it is granted, nothing more. Polyglot (Rust, TS via `jco`, Go). |
| **Static in-repo Rust crates** | **The right v1 answer.** Zero runtime risk, full type safety, trivial debugging. |

**Decision:** v1 ships first-party plugins as compiled-in Rust crates behind stable capability traits — the core
still contains zero Expo-specific logic, which is the property that actually matters. Third-party dynamic plugins
arrive in v2 via a WASI component host with signed manifests. See [`adr/0005-plugin-model.md`](adr/0005-plugin-model.md).

---

## 4. Assumptions in the original brief that were revised

| Brief said | Research says | Resolution |
|---|---|---|
| "One click installs everything" | Xcode cannot be installed programmatically; Android SDK licenses require human consent | Scope "one click" to what is legally and technically achievable; be explicit about the rest |
| "Configure PATH / repair PATH / set JAVA_HOME" | Global env mutation is the *cause* of most reported failures, and Windows `PATH` has a corrupting length limit | Invert it: never own global state. Diagnose the user's PATH, offer fixes, don't take it over. [`adr/0002`](adr/0002-hermetic-environment.md) |
| "Never expose raw Gradle logs first" | Hiding logs destroys trust with senior developers — the exact contributors the project needs | Explanation on top, full log always one click away, never buried |
| "AI Diagnostics" as the mechanism | LLM-first diagnosis is non-deterministic (untestable in CI), costs money per failure, needs network, and cannot emit reliable structured repairs | Deterministic rule KB first; LLM only for unmatched errors. [`adr/0004`](adr/0004-diagnostics-engine.md) |
| "Everything should be a plugin" from day one | A plugin API with exactly one implementation encodes that implementation's assumptions | Build the contract, but keep it `0.x`-unstable until two independent implementations (Expo + RN CLI bare) validate it |
| Separate `VISION.md` and `MISSION.md` | Redundant; they drift apart and contradict each other | Merged into [`VISION.md`](VISION.md) |
| Telemetry (opt-in) listed as a core feature | Correct instinct — but developer tools that default telemetry on get punished severely | Opt-in, off by default, fully documented payloads, no dark patterns. [`adr/0012`](adr/0012-telemetry.md) |

---

## 5. Open questions carried into Phase 2

1. **Gradle daemon lifecycle under hermetic envs.** Gradle daemons are keyed partly by JVM identity. Switching JDKs
   per project may strand daemons and consume RAM. Needs a spike: does Catalyst manage daemon lifecycle explicitly?
2. **Coexistence with an existing Android Studio install.** Should Catalyst *adopt* an existing `ANDROID_HOME` SDK
   (saving 10+ GB of re-download) or insist on its own? Adoption is friendlier but means Catalyst no longer controls
   integrity. Proposal: adopt read-only, with an "import into store" migration path.
3. **NDK size.** The NDK is ~3 GB per version. Content-addressed dedup helps across projects, but store growth needs
   a GC policy and a UI for it before v1 ships.
4. **Emulator acceleration detection** across WHPX / AEHD / Hyper-V / KVM / macOS Virtualization.framework is
   genuinely intricate and deserves its own spike.
5. **Metro / dev-server integration.** Out of MVP scope, but the architecture should not preclude it.

---

## Sources

- [Expo Orbit documentation](https://docs.expo.dev/build/orbit/) · [expo/orbit on GitHub](https://github.com/expo/orbit)
- [Expo SDK 55 changelog](https://expo.dev/changelog/sdk-55) · [Expo SDK 54 changelog](https://expo.dev/changelog/sdk-54) · [Expo SDK upgrade guide](https://expo.dev/blog/expo-sdk-upgrade-guide)
- [Expo tools for development](https://docs.expo.dev/develop/tools/) · [expo/expo#39380 — SDK 53 vs AGP 8.5.1 + Gradle 8.7](https://github.com/expo/expo/issues/39380)
- [Meet Doctor, a new React Native command](https://reactnative.dev/blog/2019/11/18/react-native-doctor)
- [Gradle compatibility matrix](https://docs.gradle.org/current/userguide/compatibility.html)
- [gradle/foojay-toolchains](https://github.com/gradle/foojay-toolchains) · [foojay-resolver-convention plugin](https://plugins.gradle.org/plugin/org.gradle.toolchains.foojay-resolver-convention) · [Android Studio Panda + Foojay Resolver](https://android.benigumo.com/20260211/panda-foojay-resolver/)
- [Android command-line tools](https://developer.android.com/tools) · [mise-plugins/mise-android-sdk](https://github.com/mise-plugins/mise-android-sdk)
- [XcodesOrg/xcodes](https://github.com/XcodesOrg/xcodes) · [XcodesOrg/XcodesApp](https://github.com/XcodesOrg/XcodesApp) · [sebsto/xcodeinstall](https://github.com/sebsto/xcodeinstall)
- [Tauri: Linux Graphics Issues](https://v2.tauri.app/develop/debug/linux-graphics/) · [Tauri sidecar / external binaries](https://v2.tauri.app/develop/sidecar/) · [tauri#9662 — libwebkit2gtk-4.0 unavailable on Ubuntu 24/Debian 13](https://github.com/tauri-apps/tauri/issues/9662) · [Tauri discussion #8524 — WebKit stability](https://github.com/orgs/tauri-apps/discussions/8524)
- [Electron vs Tauri 2026: bundle size, RAM, security, team fit](https://www.pkgpulse.com/guides/electron-vs-tauri-2026) · [Tauri v2 vs Electron 2026: the honest comparison](https://www.buildmvpfast.com/blog/tauri-v2-vs-electron-desktop-apps-2026) · [Tauri vs Electron vs Neutralino decision guide](https://www.pkgpulse.com/guides/tauri-vs-electron-vs-neutralino-desktop-apps-javascript-2026)
- [Reproducible dev environments in 2026 — Nix, Devbox, mise, devcontainers](https://blog.rajpoot.dev/posts/devops/nix-devbox-dev-environments-2026/) · [Best dev environment managers in 2026](https://briandetering.net/2026/05/28/best-dev-environment-managers-2026/)
- [Building for Android on Windows — React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/docs/guides/building-on-windows/)
