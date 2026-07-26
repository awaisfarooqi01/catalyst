# AGENTS.md — instructions for AI coding agents

**This is the canonical agent instruction file.** `CLAUDE.md`, `.github/copilot-instructions.md`,
`.cursor/rules/*.mdc`, and `.agents/AGENTS.md` are thin pointers to this document. Edit **this file**; do not
duplicate content into the others.

---

## 🛑 Read this before writing any code

**The project is in Phase 1 → 2. There is no implementation yet, and none should be written.**

```
Phase 1 ✅  Research & architecture        ← delivered
Phase 2 ⏳  API contracts + risk spikes    ← current
Phase 3 ⬜  Repo scaffolding + CI          ← no product code yet
Phase 4 ⬜  MVP implementation             ← feature code starts HERE
```

Everything in `docs/` describes a **specification of a system that does not exist**. Commands such as
`catalyst doctor`, `catalyst rule new`, and `catalyst env sync` are designed, not built. Rust types shown in the
docs are illustrative sketches, not existing code.

**If asked to "implement", "build", or "add a feature":** say that the repository is pre-implementation, name the
phase gate ([`docs/ROADMAP.md`](docs/ROADMAP.md)), and ask whether the intent is to start Phase 3 scaffolding. Do
not silently begin creating crates.

Work that **is** appropriate right now: refining documentation, designing API contracts, writing ADRs, designing
the Phase 2 spikes, and drafting rule/matrix data schemas.

---

## What Catalyst is

A cross-platform desktop app + CLI that manages mobile development environments: detect → acquire → pin →
diagnose → repair → build. v1 targets Expo projects building for Android on Windows, macOS, and Linux.

Read [`docs/VISION.md`](docs/VISION.md) for why, [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for how.

---

## The ten rules that will get a change rejected

These are not style preferences. Each traces to an ADR, and most are mechanically enforced in CI. **LLM training
data is full of code that violates rules 1, 2, 4, 5, and 8** — those are the common defaults in this domain and
they are exactly what this project rejects.

### 1. Never mutate global environment state

```rust
// ❌ NEVER — this is the disease Catalyst exists to cure
Command::new("setx").args(["JAVA_HOME", path]);
std::env::set_var("PATH", new_path);
// append to .zshrc / .bashrc / registry PATH
```

Catalyst owns `~/.catalyst/` and constructs the environment **per child process**. Global `PATH`, `JAVA_HOME`, and
`ANDROID_HOME` are untouched unless the user explicitly runs `catalyst env export --global`.
→ [ADR 0002](docs/adr/0002-hermetic-environment.md), [`docs/ENVIRONMENT_MODEL.md`](docs/ENVIRONMENT_MODEL.md)

### 2. Never hardcode version tables

```rust
// ❌ NEVER
if expo_version == 55 { required_jdk = 17 }
```

Version knowledge lives in `data/compatibility/*.yaml`, loaded at runtime. Hardcoding it means a release is needed
to fix a data error, and excludes non-Rust contributors from the project's most valuable asset.
→ [ADR 0010](docs/adr/0010-compatibility-matrix.md), [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md)

### 3. All I/O goes through ports

No `std::fs`, `std::process::Command`, or HTTP client outside `catalyst-adapters`. Use the traits in
`catalyst-ports`. This is what keeps `cargo test` runnable with no JDK, no Android SDK, and no network.
→ [`docs/ARCHITECTURE.md` P3](docs/ARCHITECTURE.md#1-four-principles-that-generate-everything-else)

### 4. Plan before you apply — never both at once

```rust
// ❌ NEVER
async fn install(&self) -> Result<()> { download().await?; extract().await?; }

// ✅ ALWAYS — pure, no I/O, returns steps
fn plan_install(&self, res: &Resolution, obs: &[Installation]) -> Result<Vec<Step>>
```

Only the Apply engine mutates. Providers *describe* work. This gives preview, `--dry-run`, rollback, and pure-
function testability. **Repairs are Plans too** — a "fix this" button never runs a script.
→ [ADR 0003](docs/adr/0003-plan-apply.md)

### 5. Never auto-accept licenses

```bash
# ❌ NEVER — the universal CI hack, and unacceptable in a shipped product
yes | sdkmanager --licenses
```

Show the license text, take an explicit action, record consent. `catalyst licenses accept --all` exists for CI,
where an operator knowingly represents the machine.
→ [ADR 0008](docs/adr/0008-license-consent.md)

### 6. No framework names in `catalyst-core`

`grep -ri "expo\|flutter\|capacitor\|ionic" crates/catalyst-core/src/ --exclude=plugins.rs` must return nothing.
Framework knowledge lives in `catalyst-plugin-*` crates behind capability traits. There is no `if is_expo()`.
→ [ADR 0005](docs/adr/0005-plugin-model.md), [`docs/PLUGIN_SYSTEM.md`](docs/PLUGIN_SYSTEM.md)

### 7. Diagnostics are rules first, LLM second

New diagnostics go in `data/rules/*.yaml` with a positive **and** a negative fixture — not into a prompt. The LLM
path is opt-in, off by default, capped at confidence 0.7, and can never trigger a one-click repair.
→ [ADR 0004](docs/adr/0004-diagnostics-engine.md), [`docs/ERROR_ENGINE.md`](docs/ERROR_ENGINE.md)

### 8. Nothing leaves the machine without redaction and consent

Build logs contain usernames, keystore paths, and tokens. Every outbound payload passes the fail-closed redaction
pipeline and is previewed in full. No new network call without a consent gate.
→ [ADR 0012](docs/adr/0012-telemetry.md), [`docs/AI_ENGINE.md` §3](docs/AI_ENGINE.md#3-redaction--the-non-negotiable-part)

### 9. No GUI-only features

Every engine operation is reachable from the CLI with `--json`. The CLI is the primary interface; the GUI is a
second client. → [`docs/CLI_SPEC.md`](docs/CLI_SPEC.md)

### 10. No arbitrary shell execution, ever

No `Step::RunShellScript`. No `curl | sh` — not in code, not in docs, not in a repair action. Repairs are typed
`RepairAction` enums with validated parameters. Adding an escape hatch requires an ADR.
→ [`docs/SECURITY.md`](docs/SECURITY.md)

---

## Where things go

| Adding… | Goes in | Language |
|---|---|---|
| A diagnostic for a bad error message | `data/rules/` + `fixtures/` | **YAML — no code** |
| A version compatibility fact | `data/compatibility/` | **YAML — no code** |
| Support for a new tool (Bun, CocoaPods) | `crates/catalyst-toolchains/` | Rust |
| Support for a new framework | new `crates/catalyst-plugin-*/` | Rust |
| A new engine operation | `catalyst-core` Engine API, **then CLI and GUI** | Rust + TS |
| A UI screen | `apps/ui/src/features/` | TypeScript |
| Anything touching filesystem/process/network | port in `catalyst-ports`, impl in `catalyst-adapters` | Rust |

Full layout and enforced dependency direction: [`docs/PROJECT_STRUCTURE.md`](docs/PROJECT_STRUCTURE.md).

---

## Architecture decisions are binding

`docs/adr/` records **why** each decision was made, including the alternatives rejected and the costs accepted.

- **Do not silently contradict an ADR.** If code or a proposal conflicts with one, stop and say so explicitly.
- **Do not edit an accepted ADR.** They are immutable. To change a decision, write a new ADR that supersedes it and
  update the status line in [`docs/adr/README.md`](docs/adr/README.md).
- **Write a new ADR** when a decision is expensive to reverse, will be questioned later, or was contested. Not for
  routine choices.

Several ADRs deliberately accept a cost (smaller Rust contributor pool, low telemetry opt-in rates, no relicensing
path). Those are decisions, not oversights — do not "fix" them.

---

## Writing conventions

### Documentation

This project's docs are its current product. Match the existing register:

- **State the cost of every decision.** A doc that only lists benefits is not trusted and is not useful.
- **Be concrete.** Real version numbers, real error strings, real file paths. Not "e.g. some tool".
- Lead with the conclusion; support it after.
- Use tables for comparisons, ASCII diagrams for structure, fenced blocks for anything a user would type.
- Cross-link with relative paths. **Verify links resolve** before finishing (see Verification below).
- No marketing voice, no emoji in body text, no "revolutionary"/"seamless"/"magical" as claims.
- When something is impossible (Xcode installation, IPA on Windows), say so plainly and say why.

### Code (from Phase 3 onward)

- **Rust:** edition 2021+, `rustfmt` defaults, `clippy -D warnings`. Typed errors with stable `CAT-Ennnn` codes —
  no `anyhow` bubbling to the UI. Panics are for invariant violations only. Public items documented.
- **TypeScript:** `strict: true`, no `any`, no non-null `!` without a comment. React function components.
  Accessibility is a merge gate: keyboard navigation, screen-reader labels, WCAG AA contrast, reduced motion.
- **Tests:** planners get unit tests with fakes; rules get golden fixtures; providers run the shared contract
  suite. → [`docs/TESTING.md`](docs/TESTING.md)

### Commits

[Conventional Commits](https://www.conventionalcommits.org/), with DCO sign-off:

```
feat(store): add junction fallback for Windows linking
fix(rules): narrow gradle/daemon-oom to avoid matching Metro OOM
docs(adr): supersede 0013 with final project name

Signed-off-by: Your Name <you@example.com>
```

Types: `feat` `fix` `docs` `refactor` `test` `chore` `perf` `build` `ci`.
Scopes match crate/area names: `core` `store` `rules` `matrix` `cli` `ui` `adr` `data`.
Commit with `git commit -s`. → [ADR 0009](docs/adr/0009-license-and-cla.md)

---

## Verification

**Now (Phase 1–2), the only build artifact is documentation.** Before finishing any doc change, check that every
relative link resolves:

```powershell
$root = "D:\Projects\Catalyst"
Get-ChildItem -Recurse -File $root -Filter *.md | ForEach-Object {
  $d = $_.Directory.FullName
  [regex]::Matches((Get-Content $_.FullName -Raw), '\]\(([^)]+)\)') | ForEach-Object {
    $t = $_.Groups[1].Value
    if ($t -notmatch '^(https?:|#|mailto:)') {
      $p = $t -replace '#.*$',''
      if ($p -and -not (Test-Path (Join-Path $d $p))) { "MISSING: $($_.Groups[1].Value)" }
    }
  }
}
```

**From Phase 3 onward:**

```bash
cargo fmt --check && cargo clippy -- -D warnings && cargo test   # must pass offline, no SDK
pnpm lint && pnpm test
catalyst rule test --all
```

Never claim work is verified without running the check. If something is unverified or was skipped, say so.

---

## Things agents get wrong here

Observed failure modes worth pre-empting:

1. **Starting to code.** The repository is pre-implementation. Confirm the phase gate first.
2. **Proposing `setx`/`export` to fix PATH.** It is the single most common answer to this problem domain, and it is
   the one thing this project refuses to do.
3. **Treating docs as descriptions of existing behaviour.** They are specifications. `catalyst doctor` does not run.
4. **Adding a "quick" helper that does I/O directly.** It breaks the offline test suite, which is a load-bearing
   property, not a nicety.
5. **Writing an LLM prompt where a rule belongs.** If the error has a recognisable signature, it is a YAML rule.
6. **Padding docs with generic advice.** Every claim should be specific to this project or it should be cut.
7. **Softening a stated limitation.** "Catalyst can't install Xcode" must not become "Catalyst streamlines Xcode
   setup". Honesty about limits is a documented feature.

---

## Quick doc map

| Question | Document |
|---|---|
| Why does this exist? | [`docs/VISION.md`](docs/VISION.md) |
| What already exists, and where's the gap? | [`docs/RESEARCH.md`](docs/RESEARCH.md) |
| How is it built? | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) |
| How does it avoid breaking my machine? | [`docs/ENVIRONMENT_MODEL.md`](docs/ENVIRONMENT_MODEL.md) |
| How do I extend it? | [`docs/PLUGIN_SYSTEM.md`](docs/PLUGIN_SYSTEM.md) |
| How does diagnosis work? | [`docs/ERROR_ENGINE.md`](docs/ERROR_ENGINE.md) · [`docs/AI_ENGINE.md`](docs/AI_ENGINE.md) |
| What ships in v1? | [`docs/MVP.md`](docs/MVP.md) · [`docs/ROADMAP.md`](docs/ROADMAP.md) |
| Why was X decided? | [`docs/adr/`](docs/adr/) |
| How do I contribute? | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

---

## Open items an agent may be asked about

- **The project needs renaming** before going public — "Catalyst" collides with Apple's Mac Catalyst.
  → [ADR 0013](docs/adr/0013-naming.md) (status: Proposed)
- **`CODE_OF_CONDUCT.md` has no enforcement contact yet.** Must be filled before the repo is public.
- **Four Phase 2 spikes are unanswered** (Windows linking, Gradle daemon lifecycle, SDK adoption, process-tree
  kill). Their outcomes may force ADR revisions. → [`docs/ROADMAP.md`](docs/ROADMAP.md#phase-2--api-design--risk-spikes)
