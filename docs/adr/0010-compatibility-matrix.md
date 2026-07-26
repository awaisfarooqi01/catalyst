# ADR 0010 — Compatibility matrix as versioned, published data

**Status:** Accepted · 2026-07

## Context

Every Catalyst feature that offers a fix depends on knowing the *correct* target version. "Install JDK 17" is only
useful if 17 is genuinely what this project needs.

Phase 1 research found that **no consolidated, machine-readable compatibility matrix exists** for the
Expo ↔ Node ↔ JDK ↔ Gradle ↔ AGP ↔ Kotlin ↔ NDK chain
([`RESEARCH.md §1.3`](../RESEARCH.md#13-the-finding-that-matters-most)). The information is real but fragmented
across Expo changelogs, Gradle's compatibility page, AGP release notes, and GitHub issues filed by users after
their builds broke.

Without this data, every "one-click fix" is guesswork with a nice UI.

## Decision

**Maintain the compatibility matrix as versioned YAML data in `data/compatibility/`, verified by nightly CI, and
publish it as a standalone artifact for anyone to consume.**

- Data, never hardcoded in Rust. Loaded at runtime; updatable independently of application releases.
- Layered files with independent cadences: `expo.yaml`, `react-native.yaml`, `agp.yaml`, `gradle.yaml`,
  `android-sdk.yaml`, `node.yaml`. Resolution composes them.
- A `verified` block per entry records nightly CI results per host platform. Unverified entries resolve at lower
  confidence and are labelled as such.
- Distributed three ways: bundled with the app (offline correctness on a fresh install), updatable from a signed
  manifest, and **published publicly as JSON over HTTPS plus an npm package and a crate**.
- Contribution policy: changes require either a `verified` CI result or a cited upstream source.

Details: [`COMPATIBILITY.md`](../COMPATIBILITY.md).

## Why publish it

Publishing the project's most valuable asset — including to competitors and to upstream projects — is a deliberate
strategic choice:

- **Data people use is data people fix.** Public consumption is the fastest route to contributions and corrections.
- **It makes Catalyst infrastructure rather than an application.** Being the maintained canonical source of truth
  is a far more durable position than being one app that happens to have a good table.
- **Upstream adoption would validate it harder than we can alone.** If an Expo or React Native tool consumes it,
  the data gets scrutiny no internal process would match.
- **The value is in maintenance, not secrecy.** A snapshot of the matrix is stale in weeks. The moat is the
  verification pipeline and the contributor flow around it, neither of which can be copied by downloading a file.

## Consequences

**Positive**
- Diagnoses and repairs are correct rather than plausible.
- The data can be corrected without shipping a new binary — when Expo releases an SDK, users get support the same
  week.
- A genuinely hard-to-replicate asset. UIs get cloned in a weekend; two years of tested, community-corrected
  knowledge does not.
- Nightly verification closes the loop between the matrix and reality.

**Negative**
- **Ongoing maintenance obligation.** A stale matrix is worse than none, because it produces confident wrong
  repairs.
- Nightly CI across three platforms and N matrix entries has real cost in time and compute.
- A published artifact implies a stability contract with external consumers.

**Mitigations**
- Automated watchers on Expo, RN, AGP, and Gradle release feeds open PRs proposing diffs; a human reviews.
- Field corrections: wrong-diagnosis reports include the matrix entry involved, and repeated reports auto-open an
  issue.
- `data/compatibility/` gets its own `CODEOWNERS` entry so data changes are reviewed by people who understand the
  toolchain, separately from application code review.
- Published schemas are versioned and additive within a major version.

## Alternatives considered

**Hardcode version tables in Rust.** Simpler initially. Rejected: requires a release to fix a data error, and
excludes non-Rust contributors from the highest-value contribution area.

**Query upstream APIs live at resolution time.** No such API exists — that absence is the entire finding.

**Keep the matrix private as a competitive moat.** Rejected on the reasoning above: a snapshot is stale in weeks,
so secrecy protects nothing while forgoing the contribution flywheel.
