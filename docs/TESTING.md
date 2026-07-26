# Testing Strategy

Catalyst installs software, mutates filesystems, and spawns build tools. That is the hardest category of program to
test — and the architecture in [`ARCHITECTURE.md`](ARCHITECTURE.md) exists largely to make it tractable.

**The target:** `cargo test` passes on a machine with **no JDK, no Android SDK, no Node, and no network.**

If that ever stops being true, contribution throughput collapses. It is a CI-enforced invariant, not an aspiration.

---

## How the architecture makes this possible

Two properties do all the work:

| Property | Testing consequence |
|---|---|
| **Planners are pure** (`(desired, observed) → Plan`) | The hardest logic in the product is tested with plain function calls and no I/O |
| **All I/O is behind ports** | Detection, download, and execution are tested against fakes with recorded responses |

The result: mutation is confined to the Apply engine, which is small, and everything else is a pure function over
data. Test difficulty concentrates in one place instead of being smeared across the codebase.

---

## The pyramid

```
        ╱╲          L5  Acceptance         3 scenarios × 3 OS, clean images, nightly
       ╱  ╲             ~30 min
      ╱────╲        L4  Integration        real downloads into a temp store, gated, nightly
     ╱      ╲            ~5 min
    ╱────────╲      L3  Contract           every provider impl runs one shared suite
   ╱          ╲          seconds
  ╱────────────╲    L2  Golden/fixture     rules · log parsers · matrix · redaction
 ╱              ╲        seconds            ← the contributor's tier
╱────────────────╲  L1  Unit               planners, resolvers, pure logic
                         < 10s              ← where most tests live
```

**L1–L3 run on every push, offline, in under a minute.** L4–L5 run nightly and pre-release.

---

## L1 — Unit: planners and pure logic

```rust
#[test]
fn plans_jdk_install_when_absent() {
    let observed = ObservedState::builder().no_jdk().build();
    let desired  = DesiredState::from_lock(fixture_lock("expo-55-windows"));

    let plan = plan_env(&desired, &observed).unwrap();

    assert_plan_steps!(plan, [Download, Verify, Extract, Link]);
    assert!(plan.reversible());
    assert_eq!(plan.requires_elevation, false);
}

#[test]
fn reuses_store_entry_when_already_present() {
    let observed = ObservedState::builder().with_store_jdk("17.0.13+11").build();
    let plan = plan_env(&DesiredState::from_lock(fixture_lock("expo-55-windows")), &observed).unwrap();
    assert_plan_steps!(plan, [Link]);          // no re-download
}
```

Plans are serialisable, so **golden-diff assertions** work: snapshot a plan, and any change to planning logic shows
as a reviewable diff in the PR rather than an opaque assertion failure.

## L2 — Golden fixtures: the contributor's tier

Data-driven, no Rust required to add a case. This is deliberately the easiest tier to contribute to.

```
fixtures/gradle/jdk23-agp87-mismatch.log   ──▶  data/rules/gradle/unsupported-class-file-major-version.yaml
                                                  tests:
                                                    - fixture: …    expect: { matched: true, repair: pin-jdk }
                                                    - fixture: …    expect: { matched: false }
```

Covers: rule matching, log parsers (Gradle output → structured events), compatibility resolution, and the
[redaction pipeline](AI_ENGINE.md#3-redaction--the-non-negotiable-part) — where the fixture corpus is real-world
logs paired with their expected redactions.

**CI gates:**
- Every rule has ≥1 positive **and** ≥1 negative fixture
- No rule exceeds confidence 0.5 on a generic pattern alone
- Every fixture is redacted (a scanner checks for token shapes, emails, and real home paths in `fixtures/`)

## L3 — Contract tests: shared suites per capability

Every `ToolchainProvider` implementation runs the *same* test suite against fakes:

```rust
toolchain_contract_tests!(JdkProvider);
toolchain_contract_tests!(NodeProvider);
toolchain_contract_tests!(AndroidSdkProvider);
```

The macro asserts the invariants every provider must satisfy: `detect` never mutates; `plan_install` is
deterministic and returns identical plans for identical inputs; `plan_install` against an already-satisfied state
returns an empty plan (idempotence); `env_contribution` is pure; `health` distinguishes `Missing` from `Corrupt`.

This is how the plugin API stays honest as contributors add providers — the contract is executable, not prose.

## L4 — Integration: real I/O, gated

Nightly and pre-release. Real network, real archives, into a throwaway `CATALYST_HOME`.

Covers what fakes cannot: actual Foojay and nodejs.org responses, real archive extraction, junction/hardlink
behaviour on real Windows filesystems, resume after interrupted download, atomic rename across volumes,
zip-slip protection against crafted archives.

```rust
#[test]
#[ignore = "integration"]        // cargo test -- --ignored
fn installs_real_jdk_and_reports_version() { … }
```

## L5 — Acceptance: the validating scenarios

The scenarios from [`MVP.md`](MVP.md#the-validating-scenario), on clean CI images, Windows + macOS + Linux.

1. Clean machine → environment → APK
2. Broken environment → correct diagnosis → repair → APK
3. Uninstall → no residue, global env unmodified

Scenario 3 is easy to forget and important: it verifies the central promise of the
[environment model](ENVIRONMENT_MODEL.md). It diffs registry `PATH`, shell profiles, and environment variables
before and after, and fails on any delta.

---

## UI testing

- **Component tests** (Vitest + Testing Library) — logic-bearing components against fixture props.
- **E2E** (Playwright) — the UI runs against a **fake engine** that replays recorded event streams. Full flows
  including a 12-minute build compress to seconds, deterministically, with no Android SDK.
- **Visual regression** on the design-system primitives, light and dark.
- **Accessibility** — automated axe checks on every screen, plus a manual keyboard-only pass per release.

Driving the UI from recorded event streams is a direct dividend of the single-event-bus design in
[`ARCHITECTURE.md §4`](ARCHITECTURE.md#4-engine-api).

---

## What we deliberately do not test

- Third-party tool behaviour. We do not test that Gradle builds correctly; we test that we invoke it correctly and
  interpret its output correctly.
- Exact human-readable CLI output. Unstable by policy — assert on `--json` instead.
- Download speeds, network conditions, or anything else non-deterministic.

---

## Coverage policy

Line coverage is a weak signal, so it is not the gate. The gates that matter:

| Gate | Threshold |
|---|---|
| Planner branch coverage | ≥ 90% — this is where correctness lives |
| Every rule has positive + negative fixtures | 100% |
| Every error code has a test that produces it | 100% |
| Contract suite passes for every provider | 100% |
| Overall line coverage | tracked, reported, **not** gated |

---

## Local workflow

```bash
cargo test                       # L1–L3, offline, < 1 min
cargo test -- --ignored          # + L4, needs network
catalyst rule test --all         # L2 rules only, seconds
pnpm test                        # UI unit
pnpm e2e                         # UI against the fake engine
```

A contributor fixing a bad error message runs one command, `catalyst rule test --all`, and never compiles the GUI.
That is the intended experience, and any change that breaks it is a regression in the project's contribution model.
