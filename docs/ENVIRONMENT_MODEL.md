# Environment Model

**This is the most consequential design document in the project.** Read it before proposing changes to anything
that touches the filesystem or process spawning.

---

## 1. The thesis

> Global environment state is the disease. A tool that manages the environment by mutating global state is the
> disease wearing a lab coat.

Consider what actually goes wrong on a developer machine:

- `PATH` accumulates three `platform-tools` directories from three different Android SDK installs; the wrong one wins
- `JAVA_HOME` points at a JDK removed eighteen months ago
- One project needs JDK 17, another needs 21, and the developer maintains a shell alias to swap them by hand
- A teammate's machine has a subtly different SDK build-tools version, and only their builds fail
- On Windows, `PATH` hits its length limit and silently truncates, breaking everything at once
- Uninstalling any of this is archaeology

Every one of these is a symptom of **the same global mutable variable being written by multiple uncoordinated
processes over years.** The original brief proposed that Catalyst fix `PATH` and `JAVA_HOME`. That makes Catalyst
one more uncoordinated writer.

**Catalyst inverts this. It never writes global environment state. It constructs the environment per child process.**

```
             THE OLD MODEL                          THE CATALYST MODEL

   ┌──────────────────────────┐            ┌──────────────────────────┐
   │  global PATH, JAVA_HOME  │            │  global PATH, JAVA_HOME  │
   │  ANDROID_HOME            │            │  ANDROID_HOME            │
   │      ▲    ▲    ▲    ▲    │            │       (untouched)        │
   └──────│────│────│────│────┘            └──────────────────────────┘
     nvm ─┘    │    │    └─ Android Studio
   SDKMAN ─────┘    └─ your tool                    ~/.catalyst/store
                                                          │
   one value. many writers.                    ┌──────────┴──────────┐
   last writer wins. forever.                  ▼                     ▼
                                          Project A              Project B
                                       spawn(gradlew,         spawn(gradlew,
                                         JAVA_HOME=17)          JAVA_HOME=21)

                                          both correct. simultaneously.
```

The mental model is **pnpm's content-addressed store, applied to native toolchains** — with the reversibility
guarantees of Nix but without requiring Nix, and with a Windows story.

---

## 2. Layout

```
~/.catalyst/                      (%LOCALAPPDATA%\Catalyst on Windows)
│
├── store/                        immutable · content-addressed · shared by all projects
│   ├── jdk-temurin-17.0.13+11-a3f19c/
│   ├── jdk-temurin-21.0.5+11-77bd21/
│   ├── node-20.19.4-9e4c02/
│   ├── android-cmdline-tools-13.0-4b81ee/
│   ├── android-platform-tools-35.0.2-1c9a77/
│   ├── android-platform-35-c04e18/
│   ├── android-build-tools-35.0.0-8ff203/
│   └── android-ndk-27.1.12297006-de5510/
│
├── envs/                         cheap · derived · always safe to delete
│   └── 4f2a9c1e/                 = hash(workspace path + resolved lock)
│       ├── bin/                  links to the exact binaries this project uses
│       ├── android-sdk/          a composed SDK root (links into store)
│       └── env.json              the fully-resolved environment for spawning
│
├── cache/
│   └── downloads/                resumable; .partial until verified
│
├── state/
│   ├── history.db                build history (SQLite)
│   ├── journal/                  apply journals, for rollback and bug reports
│   ├── consents/                 license acceptance records
│   └── locks/                    store mutation lock
│
├── logs/                         JSONL, rotated
└── config.toml                   user settings
```

**Store entries are immutable.** Nothing is ever written into an existing store entry. Upgrading produces a new
entry; the old one remains until GC. This is what makes rollback trivial and corruption detectable.

**Naming:** `<tool>-<distribution>-<version>-<sha8>`. The hash covers the verified archive digest plus the
extraction recipe, so two different sources that produce byte-identical trees dedup, and a changed recipe forces a
new entry.

### Why paths are short

`~/.catalyst`, not `~/.config/catalyst/toolchains/store`. On Windows, `MAX_PATH` is 260 characters and Gradle
caches plus `node_modules` will consume most of that budget on their own. Every character in the store prefix is a
character the Android build system doesn't get. This is not premature optimisation; it is a documented failure mode.

---

## 3. Environment materialisation

An **env** is a derived, disposable view over the store for one workspace.

```
catalyst.toml + catalyst.lock ──▶ resolve ──▶ store paths ──▶ materialise ──▶ envs/<hash>/
                                                                                    │
                                                                                    ▼
                                                                                 env.json
```

`env.json` is the complete spawn environment — computed once, reused for every child process:

```json
{
  "schema": 1,
  "workspace": "D:\\Projects\\my-app",
  "lock_digest": "sha256:9c1e…",
  "vars": {
    "JAVA_HOME":    "…/store/jdk-temurin-17.0.13+11-a3f19c",
    "ANDROID_HOME": "…/envs/4f2a9c1e/android-sdk",
    "ANDROID_SDK_ROOT": "…/envs/4f2a9c1e/android-sdk",
    "GRADLE_USER_HOME": "…/envs/4f2a9c1e/gradle"
  },
  "path_prepend": [
    "…/envs/4f2a9c1e/bin",
    "…/envs/4f2a9c1e/android-sdk/platform-tools"
  ],
  "path_policy": "prepend-inherit"
}
```

### `path_policy`

| Policy | Behaviour | Use |
|---|---|---|
| `prepend-inherit` | Catalyst entries first, then the user's `PATH` | **Default.** Predictable, and `git`/`curl` still work |
| `isolated` | Only Catalyst entries plus a minimal OS set | Reproducibility investigations, CI |
| `inherit-only` | No Catalyst entries | Diagnosing "does this work without us?" |

`isolated` is what makes "works on my machine" debuggable: if a build passes isolated but fails inherited,
something on the user's `PATH` is interfering, and Catalyst can name it.

### Linking strategy — the Windows problem

Materialising an env means linking store contents into `envs/<hash>/`. Symlinks on Windows require Developer Mode
or administrator privileges, which we refuse to demand.

```
LinkStrategy resolution order:
  1. Directory junction   (Windows, no privilege required)      ← primary on Windows
  2. Symlink              (Unix, or Windows w/ Developer Mode)  ← primary on Unix
  3. Hardlink             (files only, same volume)
  4. Copy                 (last resort; logged as a degradation)
```

The chosen strategy is recorded in the env manifest and surfaced in `catalyst doctor`, because a store on a
different volume from the project silently degrading to copy mode is a disk-usage surprise worth reporting.

---

## 4. Project pinning

`catalyst.toml` is committed to the repository. It is the durable answer to "onboarding a new developer."

```toml
# catalyst.toml — committed. Human-authored.
[project]
name      = "my-app"
framework = "expo"

[toolchain]
node = "20.19.4"
jdk  = "temurin@17"
package-manager = "pnpm@9"

[toolchain.android]
cmdline-tools  = "13.0"
platform-tools = "latest"
platforms      = ["android-35"]
build-tools     = ["35.0.0"]
ndk            = "27.1.12297006"

[env]
path-policy = "prepend-inherit"

[env.vars]
GRADLE_OPTS = "-Xmx4g"
```

```toml
# catalyst.lock — committed. Machine-generated. Never hand-edited.
[[resolved]]
tool         = "jdk"
requested    = "temurin@17"
version      = "17.0.13+11"
distribution = "temurin"
source       = "https://api.foojay.io/disco/v3.0/ids/…"
sha256       = "a3f19c…"
platforms    = ["windows-x64", "macos-arm64", "macos-x64", "linux-x64"]
```

The lock records resolutions for **all** supported platforms, not just the current one. A macOS developer running
`catalyst env sync` must produce a lock a Windows teammate can use unchanged — otherwise the lock is worse than no
lock, because it creates a false sense of parity.

**Requested vs resolved is deliberate.** `catalyst.toml` says `temurin@17` (intent). `catalyst.lock` says
`17.0.13+11` with a digest (fact). Upgrades change the lock in a reviewable diff.

The result:

```
git clone …  &&  open in Catalyst  &&  click "Set up environment"
```

Identical toolchains across the whole team, on three operating systems, with no wiki page.

---

## 5. Terminal parity

Hermeticity has one real cost: the developer's own terminal knows nothing about it.

```
$ npx expo run:android
✗ ERROR: JAVA_HOME is not set
```

This is a genuine UX cliff and must be solved, not tolerated. Three levels, each opt-in:

**Level 1 — explicit wrapper.** Always available, zero side effects.
```
$ catalyst exec -- npx expo run:android
$ catalyst shell                 # subshell with the env applied
```

**Level 2 — directory activation.** Shell hook that applies the env on `cd`, like `direnv`/`mise`.
```
$ eval "$(catalyst hook zsh)"        # or bash / fish / pwsh
```
Modifies only the user's shell rc, only on explicit request, and `catalyst hook --uninstall` removes it cleanly.

**Level 3 — system export.** For developers who want a normal global setup. Catalyst writes global `PATH` /
`JAVA_HOME` / `ANDROID_HOME` entries pointing into its store.

```
$ catalyst env export --global
```

Level 3 is **off by default, never automatic, always previewed as a Plan, and fully reversible**
(`catalyst env unexport`). Before writing, it checks the Windows `PATH` length budget and refuses rather than
truncating. The user is told, in plain language, that they are opting out of per-project isolation.

---

## 6. Coexistence with existing installs

Most target users already have Android Studio and 10+ GB of SDK. Re-downloading it would be hostile.

```
Detected: Android SDK at C:\Users\hh\AppData\Local\Android\Sdk   (Android Studio)
          platform-tools 35.0.2 · platforms: 34, 35 · build-tools: 34.0.0, 35.0.0

  ○ Adopt (read-only)   use it as-is; Catalyst won't modify it        [recommended]
  ○ Import to store     copy into the managed store; full control     +8.2 GB
  ○ Ignore              install a separate managed SDK                +8.2 GB
```

**Adopt (read-only)** is the default: Catalyst references the existing SDK from the env but never writes to it, so
Android Studio keeps working exactly as before. The tradeoff is honest and stated in the UI — Catalyst can no
longer guarantee that SDK's integrity, and `doctor` labels findings there as `unmanaged`.

If a write becomes necessary (installing a missing build-tools version into an adopted SDK), Catalyst asks first
and explains that Android Studio shares this directory.

---

## 7. Garbage collection

Toolchains are large — an NDK is ~3 GB, an SDK platform ~1 GB. Unbounded growth is a support problem.

- A store entry is **live** if any `envs/*/` references it, or it is pinned, or it was used within the retention
  window (default 30 days).
- `catalyst store gc` emits a **Plan** listing exactly what would be deleted and how much would be reclaimed —
  it never silently deletes.
- The GUI shows store size with a breakdown, and prompts when it crosses a configurable threshold.
- `envs/` is always safe to delete wholesale; it rebuilds from the lock in seconds.

---

## 8. Consequences of this model

**What we gain**

| | |
|---|---|
| Per-project versions | JDK 17 and JDK 21 projects coexist with no switching ritual |
| Reversibility | Uninstall is `rm -rf ~/.catalyst`. Nothing else on the machine was touched. |
| Reproducibility | Committed lock ⇒ identical toolchains across the team and CI |
| No privilege escalation | v1 never needs admin, because it never writes to system locations |
| Debuggability | `isolated` vs `inherit` A/B testing names the interfering entry on the user's `PATH` |
| Safety | Cannot corrupt an existing Android Studio, nvm, or SDKMAN setup |

**What we pay**

| | Mitigation |
|---|---|
| Terminal doesn't inherit the env by default | Three opt-in levels (§5) |
| Possible duplicate disk usage vs an existing SDK | Adopt-in-place is the default (§6) |
| Store growth | GC with previewed plans (§7) |
| Copy fallback where junctions/hardlinks are unavailable | Detected, reported by `doctor`, rare |
| More moving parts than `setx JAVA_HOME` | Contained entirely in `catalyst-store`, behind ports, heavily tested |

**What this does to "Repair PATH"**

The brief listed "Repair PATH" as a one-click fix. In this model it becomes something more useful and far less
dangerous:

> **PATH Analysis** — Catalyst inspects your shell `PATH`, identifies shadowed and stale entries, explains what
> each one does and which tool it came from, and offers to fix the ones you approve. It does not take ownership.

Diagnosis over dominion. Catalyst's own builds never depend on the user's `PATH` being correct — which is precisely
why it can afford to be honest about it.

---

## Related

[`ARCHITECTURE.md`](ARCHITECTURE.md) · [`adr/0002-hermetic-environment.md`](adr/0002-hermetic-environment.md) ·
[`adr/0003-plan-apply.md`](adr/0003-plan-apply.md) · [`SECURITY.md`](SECURITY.md) · [`CLI_SPEC.md`](CLI_SPEC.md)
