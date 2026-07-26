# ADR 0012 — Telemetry opt-in and off by default

**Status:** Accepted · 2026-07

## Context

The brief listed "Telemetry (opt-in)" as a core feature — the right instinct, and worth making binding rather than
aspirational.

Telemetry would genuinely help. Knowing which build failures are most common would directly prioritise the
[rule KB](../ERROR_ENGINE.md); knowing which toolchain combinations users actually run would focus the
[compatibility matrix](../COMPATIBILITY.md).

But developer tools that ship telemetry on by default get punished severely and permanently. The reputational
damage substantially outlives the policy change, and it is inflicted precisely on the audience Catalyst needs most:
experienced developers who read release notes and pay attention to what runs on their machines.

There is a specific aggravating factor here. Catalyst's payload is **build logs and machine inventory** — data that
routinely contains usernames, absolute paths, keystore locations, and tokens
([`RESEARCH.md §2.5`](../RESEARCH.md#25-log-privacy)). This is not page-view analytics.

## Decision

**All outbound data is opt-in and off by default. No exceptions, including for crash reports.**

| Channel | Default | Contains |
|---|---|---|
| Usage telemetry | **Off** | Anonymous: feature usage, tool versions in aggregate, diagnosis hit rates |
| Crash reports | **Off** | Stack trace, Catalyst version, OS — never project paths or logs |
| Wrong-diagnosis reports | **Off** (per-report prompt) | Rule id, extracted signals, redacted log |
| AI diagnosis | **Off** | Redacted log + structured context ([`AI_ENGINE.md`](../AI_ENGINE.md)) |
| Update checks | **On** | Version string only; disableable |

Binding rules:

1. **No pre-checked boxes. No consent bundled with another action.** Each channel is separately enabled and
   separately revocable.
2. **Every payload is previewable in full** before the first send, and afterwards from Settings. Not a summary —
   the actual bytes.
3. **All payloads pass the redaction pipeline** ([`AI_ENGINE.md §3`](../AI_ENGINE.md#3-redaction--the-non-negotiable-part)),
   fail-closed.
4. **No persistent identifier.** No device id, no user id, no fingerprint. This forgoes cohort analysis
   deliberately.
5. **The payload schema is documented in the repository** and reviewed like code. A PR that adds a field is a
   visible, discussable change.
6. **`CATALYST_TELEMETRY=0` and enterprise policy files** disable everything, permanently, regardless of UI state.
7. Update checks are the sole default-on network call, and they are disableable.

## Consequences

**Positive**
- Trustworthy by construction, which matters disproportionately for a tool granted filesystem access and asked to
  install software.
- Enterprise-deployable without a security review escalating into a negotiation.
- The documented, reviewed schema means the community can audit exactly what would be sent.

**Negative**
- **Opt-in rates will be low.** Prioritisation will be driven by a self-selected minority.
- No persistent identifier means no retention, funnel, or cohort analysis. Some questions become unanswerable.
- Debugging user-reported issues is harder without automatic diagnostics.

**Accepted, and partially mitigated by design.** The local-first alternative covers much of the need:

- **Local build history** ([`ARCHITECTURE.md §6`](../ARCHITECTURE.md#6-persistence)) gives *the user* their own
  analytics — arguably more useful to them than aggregate data is to us.
- **`catalyst report bundle`** produces a redacted, previewable diagnostic archive the user can attach to an issue
  voluntarily. High-quality data from motivated reporters, with no ambient collection.
- Rule coverage is measurable without telemetry: the nightly matrix verification and the fixture corpus already
  tell us where the KB is thin.

## Alternatives considered

**On by default with easy opt-out.** Industry-common and would produce far better data. Rejected: the reputational
risk is asymmetric and permanent, and the payload's sensitivity makes it worse here than for a typical application.

**Anonymous aggregate with a persistent install id.** A middle ground. Rejected: a persistent id is a persistent
id, and defending "it's anonymous" is a debate the project should not need to have.

**No telemetry mechanism at all.** Considered seriously and rejected — the wrong-diagnosis report loop is
genuinely valuable for rule quality, and users who *want* to help should have a well-designed way to do so.

## Note on the success metric

[`MVP.md`](../MVP.md#success-metrics-post-launch) deliberately excludes daily active use as a metric. Catalyst
succeeding means developers stop thinking about their toolchain and go build products. Optimising for engagement
would corrupt every other decision in this project — and telemetry designed to measure engagement is the first step
down that path.
