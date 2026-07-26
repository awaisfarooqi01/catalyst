# ADR 0003 — Plan/Apply execution model

**Status:** Accepted · 2026-07

## Context

Catalyst's core promise is "one click and everything works." That promise has two failure modes:

1. **Users don't trust it.** A button that downloads 2.4 GB and modifies the filesystem, with no indication of what
   it will do, is something developers correctly refuse to press.
2. **We can't test it.** Logic that decides *and* mutates in one pass can only be tested by actually mutating a
   machine — which means slow, flaky, platform-specific tests, and a contribution barrier requiring a full Android
   SDK.

Both problems are shapes of the same underlying issue: deciding and doing are entangled.

## Decision

**Every mutation is split into a pure planning phase and an executing phase.**

```
plan(desired, observed) -> Plan          pure function · zero I/O · fully testable
apply(Plan)             -> Journal       the ONLY code permitted to mutate
```

A `Plan` is a serialisable, topologically-ordered DAG of typed `Step`s, carrying download size, disk delta,
reversibility, and any required consents. `Apply` writes a journal as it goes and unwinds it on failure.

Crucially, **this applies to repairs too.** A "fix this" button does not run a script; it produces a Plan that
flows through the same preview → apply → journal machinery.

Details: [`ARCHITECTURE.md §3`](../ARCHITECTURE.md#3-the-four-verbs).

## Consequences

**Positive**
- **Trust.** The user sees exactly what will happen, with sizes and reversibility, before anything moves.
- **Testability.** The hardest logic in the product — version resolution, install planning, repair selection — is a
  pure function tested with plain calls and no filesystem. This is what makes the
  [no-SDK-required test suite](../TESTING.md) possible.
- **`--dry-run` is free** on every mutating command.
- **Rollback is structural**, not bolted on.
- **UI/CLI parity is structural**: both render the same `Plan`.
- Plans are serialisable, so they can be diffed in golden tests and attached to bug reports.

**Negative**
- More ceremony than calling `install()` directly. Contributors will occasionally want to bypass it.
- Planning requires an accurate `ObservedState`, so detection must be thorough and correct.
- Some operations resist clean planning — anything whose steps depend on intermediate results (e.g. `sdkmanager`
  resolving transitive package dependencies).

**Mitigations**
- The disallowed-types lint and CI grep from [`PROJECT_STRUCTURE.md`](../PROJECT_STRUCTURE.md#dependency-direction)
  make bypassing the model fail the build rather than fail review.
- For genuinely dynamic operations, the plan contains a `RunTool` step with a declared *effect envelope* — what it
  is allowed to touch — and the journal records what actually happened. The preview is honest about the estimate.
- Adding a `Step` variant requires review; adding `Step::RunShellScript` requires an ADR
  ([`SECURITY.md`](../SECURITY.md#design-rules)).

## Alternatives considered

**Direct imperative execution with progress callbacks.** Simplest, and what most installers do. Rejected: no
preview, no rollback, and it makes the core logic untestable without a real machine — which would have collapsed
the whole contribution model.

**Transactional filesystem / snapshot-and-restore.** Stronger guarantees, but requires filesystem support that does
not exist portably across NTFS, APFS, and ext4.

**Declarative-only, Nix-style.** Elegant, but requires expressing every operation in a pure evaluation model, which
is a poor fit for wrapping imperative third-party tools like `sdkmanager`.

## Prior art

Terraform's plan/apply is the direct inspiration, and the analogy is close: both manage external resources whose
real state must be observed rather than assumed. Kubernetes' reconciliation loop and Nix's derivation model informed
the immutable-store aspects ([ADR 0002](0002-hermetic-environment.md)).
