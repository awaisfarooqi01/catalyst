# ADR 0009 — Apache-2.0 with DCO sign-off

**Status:** Accepted · 2026-07

## Context

The brief requires the project to be open source and to attract hundreds of contributors, including from agencies,
startups, and enterprise teams. Two decisions follow: which license, and what contributor agreement.

Catalyst is a developer tool that enterprises will want to deploy internally — often with corporate mirrors,
offline installers, and internal plugins. Legal review at those companies is a real gate on adoption.

## Decision

**License: Apache-2.0. Contributor agreement: DCO sign-off (`git commit -s`). No CLA.**

## Rationale

**Why Apache-2.0 over MIT.** MIT is shorter and more familiar, but Apache-2.0 provides two things that matter here:

1. **An explicit patent grant.** Contributors grant a patent license to users. Corporate legal teams treat this as
   materially safer than MIT's silence on patents — and this project touches build tooling, an area with meaningful
   patent activity.
2. **Explicit trademark and attribution terms**, which protect the project name against a rebadged commercial fork
   presented as the original.

The permissiveness developers expect from MIT is preserved. This is the license of Kubernetes, Rust, Android, and
most of the ecosystem Catalyst integrates with — which also means no license-compatibility friction.

**Why not a copyleft license.** GPL or MPL would prevent proprietary forks, but would also block the internal
enterprise use that is a target adoption path, and would complicate distribution of a desktop binary that links
platform libraries.

**Why DCO and not a CLA.** A CLA (copyright assignment or a broad grant to a single entity) is the standard
mechanism for preserving the option to relicense — usually to go commercial later. It also measurably suppresses
contribution: individuals hesitate, and corporate contributors need legal sign-off before their first PR.

DCO is a one-line certification in the commit trailer:

```
Signed-off-by: Jane Doe <jane@example.com>
```

It is enforced automatically by a CI bot, requires no lawyer, and is what the Linux kernel and CNCF projects use.

**The tradeoff is deliberate and worth naming: choosing DCO means the project cannot unilaterally relicense later.**
Every contributor would have to agree. That is a real constraint, and it is the point — it is a credible commitment
that the project will not be rug-pulled, which is exactly the assurance that makes people contribute.

## Consequences

**Positive**
- Enterprise-friendly; passes legal review at most companies without negotiation.
- Patent grant protects users and contributors.
- No contribution friction — no forms, no waiting on legal.
- A credible anti-rug-pull signal, which matters for a tool people are asked to install with filesystem access.

**Negative**
- Proprietary forks are permitted. Someone may build a commercial product on this.
- Relicensing later is effectively impossible.
- Apache-2.0's `NOTICE` file requirements add minor release overhead.

**Accepted.** Permissive licensing is the correct default for developer infrastructure that wants to become
ubiquitous. Competing with a fork on maintenance velocity and data quality (the
[compatibility matrix](../COMPATIBILITY.md) and the [rule KB](../ERROR_ENGINE.md)) is a stronger position than
competing via license restrictions.

## Implementation

- `LICENSE` at repository root — **not** `LICENSE.md`, which breaks GitHub's license detection and several
  automated scanners. (The brief listed `LICENSE.md`; this is a deliberate correction.)
- `NOTICE` for third-party attributions
- SPDX headers on source files: `// SPDX-License-Identifier: Apache-2.0`
- DCO bot required on all PRs
- `cargo-deny` enforces license compatibility for all dependencies, failing the build on a copyleft transitive
  dependency
- Third-party licenses bundled in release artifacts and surfaced in the app's About screen
