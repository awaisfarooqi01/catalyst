# The Compatibility Matrix

**This is the most valuable asset in the project.** Not the UI, not the installer, not the AI.

---

## 1. Why it exists

During Phase 1 research, an attempt was made to find a consolidated, machine-readable mapping of
Expo SDK ↔ Node ↔ JDK ↔ Gradle ↔ AGP ↔ Kotlin ↔ NDK versions. **No such thing exists.** The information is real but
scattered:

- Expo changelogs mention minimum Node in prose (SDK 54 → Node 20.19.4)
- Gradle publishes its own JVM compatibility table
- AGP release notes list Gradle, build-tools, JDK, and default NDK per version
- The remainder is discovered by users in GitHub issues, after their builds break
  (e.g. `expo/expo#39380` — SDK 53 fails on AGP 8.5.1 + Gradle 8.7)

Every "one-click fix" Catalyst offers depends on knowing the correct target version. Without this data the product
is a pretty wrapper around guesswork. **With it, the product is correct.**

It is also the piece competitors cannot clone in a weekend. A UI can be reimplemented; two years of tested,
community-corrected knowledge about which combinations actually work cannot.

---

## 2. Shape

Versioned YAML in `data/compatibility/`, loaded as data — never hardcoded in Rust.

```yaml
# data/compatibility/expo.yaml
schema: 1
updated: 2026-07-20

expo:
  "55":
    react_native: "0.81.x"
    requires:
      node:   ">=20.19.4"
      jdk:    "17"                 # exact major — AGP is strict here
      gradle: ">=8.14.3"
      agp:    "8.7.3"
      kotlin: ">=2.0.21"
      ndk:    "27.1.12297006"
    recommends:
      node: "20.19.4"
      package_manager: "npm>=10"
    notes:
      - "JDK 21+ fails with 'Unsupported class file major version' under AGP 8.7."
    verified:
      - { host: windows-x64,  on: 2026-07-18, result: pass }
      - { host: macos-arm64,  on: 2026-07-18, result: pass }
      - { host: linux-x64,    on: 2026-07-18, result: pass }

  "54":
    react_native: "0.79.x"
    requires:
      node:   ">=20.19.4"
      jdk:    "17"
      gradle: ">=8.13"
      agp:    "8.6.x"
    known_issues:
      - id: expo/39380
        applies_when: { agp: "8.5.1", gradle: "8.7" }
        symptom: "Unresolved reference in expo-modules-autolinking"
        url: https://github.com/expo/expo/issues/39380
```

Separate files for the layers beneath, because they have independent release cadences and independent truth:

```
data/compatibility/
├── expo.yaml            Expo SDK → everything
├── react-native.yaml    RN version → AGP/Gradle/Kotlin/NDK
├── agp.yaml             AGP → Gradle, JDK, build-tools, default NDK
├── gradle.yaml          Gradle → supported JVM range
├── android-sdk.yaml     compileSdk/targetSdk → build-tools, platform-tools
└── node.yaml            Node LTS windows, EOL dates
```

Resolution composes these. A project declaring Expo 55 resolves through Expo → RN → AGP → Gradle → JDK, and any
contradiction along that chain is itself a reportable finding — often a genuine bug in the user's project where a
hand-edited `build.gradle` disagrees with the SDK.

---

## 3. `verified` is what makes this credible

Anyone can publish a version table. The `verified` block is the difference between documentation and data:

Nightly CI builds a canonical Expo app against each matrix entry on all three host platforms and records the
outcome. Entries that have never been verified are flagged as `unverified` and resolve with lower confidence.

```
catalyst matrix status

  expo 55  ●●●  verified 2026-07-18   win ✓  mac ✓  linux ✓
  expo 54  ●●●  verified 2026-07-18   win ✓  mac ✓  linux ✓
  expo 53  ●●○  verified 2026-06-02   win ✓  mac ✓  linux ✗  (see expo/39380)
  expo 56  ○○○  unverified — beta, requirements inferred from changelog
```

This closes the loop between the matrix and reality. A matrix that drifts from reality is worse than none, because
it produces confident wrong repairs.

---

## 4. Distribution

The matrix ships three ways, in ascending order of ambition:

1. **Bundled** with the app — full offline correctness on a fresh install.
2. **Updatable** independently of releases, from a signed manifest. Expo ships an SDK; users get support the same
   week, without waiting for a Catalyst release. Signature verification is mandatory
   ([`SECURITY.md`](SECURITY.md)) — a poisoned matrix could direct users to install attacker-chosen artifacts.
3. **Published as a standalone artifact** — plain JSON over HTTPS, plus an npm package and a crate.

Point 3 is a strategic choice, not an afterthought. **Publish the matrix for anyone to consume, including
competitors and the upstream projects themselves.** Rationale:

- It is the fastest route to community contributions — people fix data they use
- It makes Catalyst infrastructure rather than an application, which is a far more durable position
- Upstream adoption (an Expo or RN tool consuming it) would validate the data far harder than we can alone
- It costs nothing we can defend anyway; the value is in being the maintained canonical source, not in secrecy

---

## 5. Maintenance

The failure mode for this asset is staleness, so maintenance is designed in rather than hoped for:

- **Automated watchers** — a scheduled job monitors Expo changelogs, RN releases, AGP release notes, and Gradle
  compatibility pages, and opens a PR with a diff proposal when something changes. A human reviews it.
- **Nightly verification** — as §3.
- **Field corrections** — when a rule fires and the user reports the diagnosis was wrong, the report includes the
  matrix entry involved. Repeated reports against one entry auto-open an issue.
- **Ownership** — `data/compatibility/` gets its own `CODEOWNERS` entry. Data changes are reviewed by people who
  understand the toolchain, separately from application code review.

**Contribution policy:** matrix changes require either a `verified` CI result or a cited upstream source. "It works
on my machine" is not accepted, because a wrong entry silently misdirects every user who hits that path.

---

## Related

[`ERROR_ENGINE.md`](ERROR_ENGINE.md) · [`PLUGIN_SYSTEM.md`](PLUGIN_SYSTEM.md) ·
[`adr/0010-compatibility-matrix.md`](adr/0010-compatibility-matrix.md) · [`RESEARCH.md`](RESEARCH.md#13-the-finding-that-matters-most)
