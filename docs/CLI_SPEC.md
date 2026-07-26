# CLI Specification

The CLI is not a companion to the GUI. **It is the engine's primary interface**, and the GUI is a second client
over the same API ([`ARCHITECTURE.md` P1](ARCHITECTURE.md#p1--the-engine-is-a-library-the-gui-is-a-client)).

Practical consequence: **no engine operation may be GUI-only.** This is a merge-blocking rule, and it is what
makes the product usable in CI, scriptable by power users, and testable without a display server.

---

## Principles

1. **Every command supports `--json`.** Stable, schema-versioned, documented. Human output may change freely;
   JSON output is a contract.
2. **Every mutating command supports `--dry-run`**, printing the Plan. Free, because of Plan/Apply.
3. **Exit codes are meaningful.** `0` ok · `1` operation failed · `2` usage error · `3` findings present
   (so `catalyst doctor` works in a CI gate) · `4` consent required · `5` cancelled.
4. **Nothing is interactive unless a TTY is present.** In CI, missing input is an error with a clear message
   naming the flag that would supply it — never a hang.
5. **`--offline` works everywhere.** Air-gapped and corporate environments are a first-class case.
6. Respects `NO_COLOR`, `CI`, `CATALYST_HOME`.

---

## Command surface

```
catalyst
├── doctor              [--fix] [--json] [--offline]
│
├── detect
│   ├── machine         what is installed on this computer
│   └── project [PATH]  what this project requires
│
├── env
│   ├── sync            materialise the env from catalyst.toml/lock     [--dry-run]
│   ├── show            print the resolved environment                  [--json]
│   ├── exec -- CMD…    run a command inside the env
│   ├── shell           subshell with the env applied
│   ├── export          write global PATH/JAVA_HOME  (opt-in, previewed) [--global]
│   ├── unexport        reverse it
│   └── path-analysis   inspect the user's PATH for shadowing and stale entries
│
├── install TOOL[@VER]  e.g. `jdk temurin@17`, `node 20.19.4`           [--dry-run]
├── uninstall TOOL
├── list                installed toolchains, managed and adopted        [--json]
├── pin TOOL@VER        write to catalyst.toml and re-sync
│
├── build TARGET        android-apk | android-aab | ios-ipa              [--release] [--dry-run]
├── run [--device ID]   build, install, launch
├── clean               gradle | metro | node-modules | all             [--dry-run]
│
├── devices
│   ├── list                                                            [--json]
│   ├── launch ID
│   ├── create SPEC     create an AVD                                   [--dry-run]
│   └── acceleration    diagnose emulator acceleration
│
├── history             [--limit N] [--json]
├── logs [RUN_ID]       [--follow] [--redact]
│
├── licenses
│   ├── show            display license text for pending consents
│   └── accept          [--all]   records consent; required in CI
│
├── rule
│   ├── new SLUG        [--from-diagnosis ID] [--from-last-failure]
│   ├── test [SLUG]     [--all]
│   └── list                                                            [--json]
│
├── matrix
│   ├── show FRAMEWORK@VER                                              [--json]
│   ├── status          verification state per entry
│   └── update          refresh from the signed manifest
│
├── store
│   ├── info            size breakdown                                  [--json]
│   ├── gc              [--dry-run] [--retain DAYS]
│   └── verify          re-hash entries, detect corruption
│
├── hook SHELL          [--uninstall]   directory activation (bash|zsh|fish|pwsh)
├── explain CODE        documentation for CAT-Ennnn
└── doctor --fix        apply all safe repairs
```

---

## Worked examples

**The CI gate.** This is the reason `doctor` has its own exit code.

```bash
$ catalyst doctor --json
{
  "schema": 1,
  "findings": [
    {
      "id": "f_01j9",
      "rule": "jdk/version-mismatch-agp",
      "severity": "error",
      "confidence": 0.97,
      "title": "Java version too new for this project",
      "detected": { "jdk": "23.0.1" },
      "required": { "jdk": "17" },
      "repair": { "id": "pin-jdk", "risk": "safe", "plan": "p_7fa2" }
    }
  ],
  "summary": { "error": 1, "warning": 0, "info": 2 }
}
$ echo $?
3
```

**Dry-run before touching anything.**

```bash
$ catalyst install jdk temurin@17 --dry-run

Plan p_7fa2 — 4 steps · 182 MB download · +412 MB disk · reversible

  1  Download   temurin 17.0.13+11 (windows-x64)          182 MB
                api.foojay.io → sha256:a3f19c…
  2  Verify     sha256
  3  Extract    → ~/.catalyst/store/jdk-temurin-17.0.13+11-a3f19c
  4  Link       → ~/.catalyst/envs/4f2a9c1e/bin  (junction)

Global PATH and JAVA_HOME: unchanged.
Run without --dry-run to apply.
```

**Terminal parity.**

```bash
$ npx expo run:android
✗ JAVA_HOME is not set

$ catalyst env exec -- npx expo run:android
✓ using temurin 17.0.13 · android-sdk 35 · node 20.19.4
…

$ eval "$(catalyst hook zsh)"     # or opt into automatic activation
```

**CI usage — the same lock file as every developer.**

```yaml
- run: catalyst env sync --offline || catalyst env sync
- run: catalyst licenses accept --all      # explicit: the operator represents this machine
- run: catalyst doctor                     # exit 3 fails the job
- run: catalyst build android-aab --release
```

**Honest delegation on Windows.**

```bash
$ catalyst build ios-ipa

✗ Cannot build iOS locally on windows-x64.
  IPA builds require macOS and Xcode. This is an Apple platform restriction.

  Options:
    • catalyst build ios-ipa --delegate eas     build on EAS
    • run this command on a macOS machine

  See: catalyst explain CAT-E0210
```

The `Support::RequiresHost` variant from [`PLUGIN_SYSTEM.md §2.3`](PLUGIN_SYSTEM.md#23-buildtarget--produce-an-artifact)
makes this the *only* possible behaviour — the message is generated from the type, so it cannot rot into a
four-minute failure.

---

## Output modes

| Mode | Trigger | Behaviour |
|---|---|---|
| Rich | TTY, `NO_COLOR` unset | Colour, spinners, progress bars, live log |
| Plain | Non-TTY or `NO_COLOR` | Line-oriented, no control characters, no spinners |
| JSON | `--json` | One JSON document to stdout; logs to stderr; schema-versioned |
| Stream | `--json --stream` | Newline-delimited events — the same event bus the GUI consumes |

`--json --stream` deserves emphasis: a third party can build an alternative frontend against the documented event
stream without touching Rust. That is the plugin story's smaller sibling, and it costs nothing because the event
bus already exists.

---

## Stability policy

- JSON schemas are versioned (`"schema": N`) and additive within a major version.
- Rule ids and error codes are permanent once released — they appear in user bug reports.
- Human-readable output carries no stability guarantee. Parsing it is unsupported; `--json` exists for that.
- Command removal follows a deprecation cycle: warn for one minor release, remove at the next major.
