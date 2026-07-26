# Contributing to Catalyst

> **Phase 1.** The repository currently contains research, architecture, and decision records — no code yet.
> This document describes how contribution will work, and it is itself open to review. If something here would
> make you *less* likely to contribute, that is a bug worth reporting.

---

## The one commitment we make to you

**`cargo test` passes on a machine with no JDK, no Android SDK, no Node, and no network.**

You do not need a working mobile development environment to improve a tool that fixes mobile development
environments. That sounds circular; it is deliberate, and it is enforced by CI. Everything below follows from it.

The architecture that makes it true: planners are pure functions, and every OS interaction goes through a trait
that tests replace with a fake ([`ARCHITECTURE.md` P2–P3](docs/ARCHITECTURE.md#1-four-principles-that-generate-everything-else)).

---

## Four ways to contribute, easiest first

### 1. Add a diagnostic rule — no code required

**This is the highest-value contribution in the project, and it needs no Rust, no build, and no Android SDK.**

If you have ever lost hours to a cryptic build error, you can make sure nobody loses hours to it again. A rule is a
YAML file and a log fixture.

```bash
catalyst rule new gradle/my-issue --from-last-failure   # scaffolds from your actual failure
catalyst rule test gradle/my-issue
```

Then open a PR. Requirements — every one exists because a bad rule is worse than no rule:

- [ ] At least one positive and one negative fixture (the negative catches over-broad matching)
- [ ] Explanation in plain language: what happened, why, and **whether the user's code is at fault**
- [ ] Confidence justified by corroborating context, not by pattern-matching alone
- [ ] Repair, if any, is a typed action with a correct risk level
- [ ] Fixture log redacted — no real usernames, tokens, or home paths

See [`ERROR_ENGINE.md`](docs/ERROR_ENGINE.md).

### 2. Correct the compatibility matrix

`data/compatibility/` is the project's most valuable asset ([`COMPATIBILITY.md`](docs/COMPATIBILITY.md)). If you
know that Expo *X* needs AGP *Y*, that is worth more than most code.

**Policy:** changes need either a `verified` CI result or a cited upstream source. "It works on my machine" is not
accepted — a wrong entry silently misdirects every user who hits that path.

### 3. UI work — TypeScript

`apps/ui/` is React + TypeScript + Tailwind + Radix. E2E tests run against a **fake engine** replaying recorded
event streams, so a full build flow tests in seconds with no Android SDK.

Accessibility is a release gate, not a polish pass: keyboard navigation, screen-reader labels, WCAG AA contrast,
and reduced-motion support are required for a UI PR to merge.

### 4. Engine work — Rust

The core. Start with [`ARCHITECTURE.md`](docs/ARCHITECTURE.md), then the ADR most relevant to your area.

---

## Rules that will block a PR

These are mechanical, checked by CI, and not matters of reviewer taste.

| Rule | Why |
|---|---|
| **No direct `std::fs`, `std::process`, or HTTP outside `catalyst-adapters`** | Breaks the offline test suite. Use a port. |
| **No framework names in `catalyst-core`** (except `plugins.rs`) | The core must stay framework-agnostic ([`PLUGIN_SYSTEM.md §3`](docs/PLUGIN_SYSTEM.md#3-registration)) |
| **No mutation outside Apply** | Everything goes through Plan/Apply ([ADR 0003](docs/adr/0003-plan-apply.md)) |
| **No engine operation that is GUI-only** | CLI parity is a hard requirement ([`CLI_SPEC.md`](docs/CLI_SPEC.md)) |
| **No new outbound network call without a consent gate** | [ADR 0012](docs/adr/0012-telemetry.md) |
| **No `Step::RunShellScript`** | Repairs are typed actions. Adding one requires an ADR. |
| **DCO sign-off** (`git commit -s`) | [ADR 0009](docs/adr/0009-license-and-cla.md) |

If one of these blocks something genuinely necessary, that is a design conversation — open an issue, and if the
rule should change, it changes via an ADR.

---

## Workflow

```bash
git clone … && cd catalyst
cargo test          # offline, < 1 min
pnpm install && pnpm test
```

- **Branches:** `feat/…`, `fix/…`, `docs/…`, `rule/…`
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) — they drive the changelog and
  semantic version
- **Sign off:** `git commit -s`
- **PRs:** small and focused. Describe *why*, not just *what*. Link the issue.

### When you need an ADR

Write one when a decision is expensive to reverse, will be questioned by a future contributor, or was contested.
Not for routine choices. Copy the format from an existing record in [`docs/adr/`](docs/adr/).

**ADRs are immutable once accepted.** To change a decision, write a new ADR that supersedes the old one — never
edit history. The record of *why we thought that at the time* is the whole point.

---

## Good first issues

Labelled `good-first-issue`. In rough order of ramp-up cost:

- **A diagnostic rule for an error you have personally hit** — genuinely the best starting point
- A compatibility matrix entry with a cited source
- An error message that could explain itself better
- A `ToolchainProvider` for a tool we don't cover yet (Bun, CocoaPods, Watchman)
- A UI component with a missing accessibility affordance

---

## Reporting a wrong diagnosis

**This is a first-class bug report, not a complaint.** A confidently wrong diagnosis is worse than no diagnosis, and
it is the failure mode we most want to hear about.

Use the "Report" button on any diagnosis, or the `wrong-diagnosis` issue template. Include the rule id, what
Catalyst said, and what was actually wrong. The redacted log helps enormously if you are willing to attach it.

---

## Code of conduct

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). It is enforced.

## Security

**Do not open a public issue for a vulnerability.** See [`SECURITY.md`](docs/SECURITY.md).

## License

Contributions are licensed under Apache-2.0 with DCO sign-off. No CLA — you keep your copyright, and the project
cannot unilaterally relicense your work ([ADR 0009](docs/adr/0009-license-and-cla.md)).
