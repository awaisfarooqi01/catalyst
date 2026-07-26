# Error Engine

The diagnostic and repair subsystem. This is the feature the brief called "AI Diagnostics" — deliberately built so
that the overwhelming majority of it involves no AI at all.

---

## 1. Why a rule engine and not a language model

The brief's instinct — turn `Execution failed for task ':app:compileDebugJavaWithJavac'` into a human explanation —
is exactly right. The proposed mechanism was wrong.

| Property | LLM-first | Rule KB first |
|---|---|---|
| Deterministic | ✗ | ✓ |
| Testable in CI | ✗ | ✓ (golden fixtures) |
| Works offline | ✗ | ✓ |
| Latency | seconds | microseconds |
| Cost per failed build | real money | zero |
| Emits *structured, executable* repairs | unreliable | ✓ by construction |
| Handles novel errors | ✓ | ✗ |
| Improves over time | only by vendor | ✓ every contributed rule, permanently |

The last two rows are the trade, and they resolve cleanly: **rules handle the long-known head of the distribution;
the LLM handles the unknown tail — and every tail hit becomes a candidate rule.** The knowledge base compounds.
A model call does not.

There is a second argument that matters more for an open-source project. A rule is a YAML file plus a log fixture.
**A first-time contributor who lost a day to a bad Gradle error can fix it for everyone in a pull request that
contains no Rust.** That is the highest-quality contribution on-ramp this project can offer, and an LLM-first
design throws it away.

---

## 2. Pipeline

```
                    raw stdout/stderr from gradlew, npx, sdkmanager, adb…
                                        │
                    ┌───────────────────▼───────────────────┐
                    │ 1. NORMALISE                          │
                    │    strip ANSI · unify line endings ·  │
                    │    join stack frames · de-interleave  │
                    └───────────────────┬───────────────────┘
                    ┌───────────────────▼───────────────────┐
                    │ 2. EXTRACT SIGNALS                    │
                    │    failing task · exception classes · │
                    │    versions · file paths · exit code  │
                    └───────────────────┬───────────────────┘
                    ┌───────────────────▼───────────────────┐
                    │ 3. BUILD CONTEXT                      │
                    │    ProjectFacts + ObservedState +     │
                    │    compatibility matrix + env.json    │
                    └───────────────────┬───────────────────┘
                    ┌───────────────────▼───────────────────┐
                    │ 4. MATCH RULES                        │
                    │    all matches, ranked by confidence  │
                    └───────────┬───────────────┬───────────┘
                       matched  │               │  no match
                                ▼               ▼
                        ┌──────────────┐  ┌─────────────────────────┐
                        │ Diagnosis    │  │ [opt-in] redact → LLM   │
                        │ + repair Plan│  │ → Diagnosis (no auto-   │
                        └──────┬───────┘  │   repair) + rule draft  │
                               │          └───────────┬─────────────┘
                               └───────┬──────────────┘
                                       ▼
                        ┌──────────────────────────────┐
                        │ 5. PRESENT                   │
                        │ explanation · evidence ·     │
                        │ repair button · FULL LOG     │
                        └──────────────────────────────┘
```

**Step 3 is what makes this better than searching Stack Overflow.** `Unsupported class file major version 67`
alone tells you a JDK is too new. Combined with *this project needs AGP 8.7*, *your active JDK is 23*, and *the
matrix says AGP 8.7 requires JDK 17*, it produces a specific, correct, executable answer. Context is the product.

---

## 3. Rule format

Rules are data, not code. They ship in `data/rules/` and can be updated independently of the application binary.

```yaml
# data/rules/gradle/unsupported-class-file-major-version.yaml
id: gradle/unsupported-class-file-major-version
schema: 1
severity: error
tags: [gradle, jdk, android]

match:
  all:
    - regex: 'Unsupported class file major version (?<major>\d+)'
      source: stderr
  any:
    - regex: 'Execution failed for task'
    - exit_code: 1

context:
  require: [project.agp_version, env.active_jdk]

# Non-obvious derivations get computed here rather than duplicated in prose.
compute:
  detected_jdk:  "{{ major | class_file_major_to_jdk }}"    # 67 → 23
  required_jdk:  "{{ matrix.agp[project.agp_version].jdk }}"

explain: |
  Gradle ran under **JDK {{ detected_jdk }}**, but this project's Android Gradle Plugin
  ({{ project.agp_version }}) only supports up to **JDK {{ required_jdk }}**.

  Java class files carry a version number — 67 means JDK {{ detected_jdk }}. AGP refuses to
  read class files newer than it understands, so the build fails before compiling your code.
  Nothing is wrong with your source.

cause: jdk-newer-than-agp-supports

repair:
  action: pin-jdk
  params:
    version: "{{ required_jdk }}"
    scope: project
  risk: safe

confidence:
  base: 0.90
  boost:
    - when: "env.active_jdk.major == detected_jdk"       # our reading of the env agrees
      by: 0.07

references:
  - https://docs.gradle.org/current/userguide/compatibility.html

tests:
  - fixture: fixtures/gradle/jdk23-agp87-mismatch.log
    expect:
      matched: true
      captures: { major: "67" }
      repair: pin-jdk
  - fixture: fixtures/gradle/ndk-missing.log
    expect: { matched: false }          # negative tests are mandatory
```

### Rules must not lie about confidence

`confidence` is shown to the user, so it has to mean something. Rules that assert high confidence without
corroborating context are the fastest way to destroy trust in the whole feature.

- `base` is the confidence from the log pattern alone.
- `boost` requires *independent corroboration* — the environment agreeing with what the log implied.
- A rule matching only a generic string (`BUILD FAILED`) may not exceed `0.5`. CI enforces this via a lint on the
  rule schema.
- Below `0.6`, the UI presents the diagnosis as "possible cause" and disables one-click repair.

### Every rule needs a negative test

A rule that matches too broadly is worse than no rule, because it sends people confidently in the wrong direction.
CI rejects any rule without at least one `matched: false` fixture.

---

## 4. Repairs are Plans

A repair never runs a script. It emits a `Plan`, which goes through the same preview → apply → journal → rollback
machinery as everything else ([`ARCHITECTURE.md §3`](ARCHITECTURE.md#3-the-four-verbs)).

```
  Diagnosis                    Plan preview                     Apply
┌──────────────┐        ┌──────────────────────────┐      ┌──────────────┐
│ JDK 23 vs    │───────▶│ 1 Download Temurin 17     │─────▶│ journal +    │
│ AGP 8.7      │        │   17.0.13+11    ~180 MB   │      │ rollback on  │
│ conf. 0.97   │        │ 2 Verify sha256           │      │ failure      │
│ [Fix this]   │        │ 3 Extract to store        │      └──────────────┘
└──────────────┘        │ 4 Pin jdk in catalyst.toml│
                        │ 5 Rebuild env             │
                        │                           │
                        │ +180 MB · reversible      │
                        │      [Apply]  [Cancel]    │
                        └──────────────────────────┘
```

Consequences: repairs are dry-runnable, scriptable from CI, unit-testable as pure functions, and reversible. And
the user always knows what a button will do before pressing it.

### Risk levels

| Risk | Examples | UI behaviour |
|---|---|---|
| `Safe` | Install a JDK, pin a version, rebuild env | One-click, with plan preview |
| `Destructive` | Clear Gradle cache, delete an AVD, wipe `node_modules` | Requires explicit confirmation naming what is deleted |
| `Irreversible` | Modify project source, rewrite `build.gradle` | Requires confirmation **and** a backup step in the plan |

**Catalyst never edits a user's source files without an explicit, separate confirmation** — even at confidence 0.99.
Environment repair is our domain; a developer's code is not.

---

## 5. Presentation

The brief said "never expose raw Gradle logs first." Half right, and the correction matters:

> **Explanation first. Evidence second. Full log always exactly one click away, never buried, never truncated.**

Hiding logs from senior developers is how a tool gets dismissed as a toy by the exact people whose adoption it needs.
The failure mode to design against is *dumping 4,000 lines as the primary interface*, not *making logs available*.

```
┌────────────────────────────────────────────────────────────────────┐
│  ⚠  Build failed                                       2m 14s      │
│                                                                    │
│  Your Java version is too new for this project                     │
│  ────────────────────────────────────────────────────────          │
│  Gradle ran under JDK 23, but this project's Android Gradle        │
│  Plugin (8.7.3) supports up to JDK 17.                             │
│                                                                    │
│  Nothing is wrong with your code.                       97% conf.  │
│                                                                    │
│  ▸ Why this happens                                                │
│  ▸ Evidence (3 signals)                                            │
│  ▸ Full build log (1,284 lines)                     [Copy] [Open]  │
│                                                                    │
│  ┌──────────────────────────────────────┐                          │
│  │  Fix: install and pin JDK 17         │  ~180 MB · reversible    │
│  │  [ Preview plan ]   [ Apply fix ]    │                          │
│  └──────────────────────────────────────┘                          │
│                                                                    │
│  Wrong diagnosis?  [Report]  — helps improve the rule              │
└────────────────────────────────────────────────────────────────────┘
```

"Report" matters as much as "Apply." A wrong diagnosis that nobody can report is a bug that never gets fixed, and
the report ships the rule id, the signals, and (with consent) the redacted log — everything a contributor needs to
write a better rule.

---

## 6. Contributing a rule

The intended experience, start to finish:

```bash
catalyst rule new gradle/my-issue          # scaffolds YAML + fixture from your last failed build
catalyst rule test gradle/my-issue         # run against fixtures
catalyst rule test --all                   # full KB regression, ~seconds
```

Then open a PR. No Rust, no build, no Android SDK required. CI runs the same commands.

**Rule review checklist** (mirrored in the PR template):

- [ ] At least one positive and one negative fixture
- [ ] Explanation says *what happened* and *why*, in plain language, without jargon a beginner won't know
- [ ] Explanation says whether the user's code is at fault
- [ ] Confidence is justified by corroborating context, not pattern-matching alone
- [ ] Repair (if any) is a Plan with a correct risk level
- [ ] Fixture log is redacted — no real usernames, tokens, or paths

---

## 7. The rule KB as a shipped data asset

The KB is versioned separately from the application and can update without a release:

- Bundled with the app, so a fresh offline install has full diagnostics on day one
- Optionally refreshed from a signed manifest (see [`SECURITY.md`](SECURITY.md)) — signature verification is
  mandatory, since a malicious rule could propose a malicious repair
- `catalyst rules update` / `--offline` for air-gapped and corporate environments

Together with the [compatibility matrix](COMPATIBILITY.md), this is the part of Catalyst that is genuinely hard to
replicate. UIs get cloned in a weekend. Two years of accumulated, tested, community-contributed knowledge about how
the Android build system actually fails does not.

---

## 8. Seed rules for MVP

The v1 KB targets the highest-frequency failures, drawn from the pain points in [`RESEARCH.md`](RESEARCH.md):

| Area | Rules |
|---|---|
| JDK | class-file major version mismatch · `JAVA_HOME` unset · `JAVA_HOME` stale · Gradle-vs-JDK incompatibility |
| Android SDK | licenses not accepted · missing platform · missing build-tools · missing NDK · `ANDROID_HOME` unset |
| Gradle | daemon OOM · corrupt cache · wrapper download failure · offline-mode conflict · lock held by dead daemon |
| Expo | SDK/RN version mismatch · prebuild required · autolinking failures · `app.config` errors |
| Node | version below project minimum · package-manager mismatch · corrupt `node_modules` |
| Windows | `MAX_PATH` exceeded · Defender interference · space in username · `PATH` length limit |
| Emulator | no acceleration · Hyper-V conflict · AVD corrupt · ADB port conflict · unauthorized device |

Target: **~60 rules at v1**, each with fixtures. Coverage of real-world build failures is a tracked release metric.

---

## Related

[`AI_ENGINE.md`](AI_ENGINE.md) · [`COMPATIBILITY.md`](COMPATIBILITY.md) · [`PLUGIN_SYSTEM.md`](PLUGIN_SYSTEM.md) ·
[`adr/0004-diagnostics-engine.md`](adr/0004-diagnostics-engine.md) · [`TESTING.md`](TESTING.md)
