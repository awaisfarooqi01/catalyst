# ADR 0004 — Deterministic rule KB before LLM diagnosis

**Status:** Accepted · 2026-07

## Context

The brief specified "AI Diagnostics": translate `Execution failed for task ':app:compileDebugJavaWithJavac'` into
an explanation, a likely cause, a confidence score, and a one-click fix.

The goal is right. The implied mechanism — send the log to a model — has properties that conflict with several of
the project's own stated principles (testable, observable, offline-capable, maintainable):

- **Non-deterministic**, therefore untestable in CI. There is no way to assert that a diagnosis is correct.
- **Requires network.** Corporate and air-gapped environments get nothing.
- **Costs money on every failed build**, paid by the user, at the moment they are already frustrated.
- **Adds seconds of latency** to a failure the user wants explained immediately.
- **Cannot reliably emit structured, executable repairs** — which is what "one click fix" actually requires.

There is also a contribution argument. An LLM-first design gives a contributor who lost a day to a bad error
message nothing to contribute.

## Decision

**A deterministic rule knowledge base is the primary engine. The LLM is a fallback for unmatched errors only.**

- Rules are versioned YAML data in `data/rules/`, not code. They ship bundled and update independently of releases.
- Every rule requires at least one positive and one negative golden fixture. CI enforces this.
- Rules receive full context — `ProjectFacts`, `ObservedState`, and the
  [compatibility matrix](../COMPATIBILITY.md) — not just the log text. Context is what makes the diagnosis specific
  and correct rather than merely plausible.
- Repairs are typed `RepairAction`s that emit Plans ([ADR 0003](0003-plan-apply.md)), never scripts.
- LLM fallback is **off by default**, bring-your-own-key, behind a fail-closed redaction pipeline with a mandatory
  full-payload preview. Its diagnoses are capped at confidence 0.7, are visibly labelled, and can never trigger a
  one-click repair.
- **Every LLM hit produces a rule draft.** The tail feeds the head.

Details: [`ERROR_ENGINE.md`](../ERROR_ENGINE.md) and [`AI_ENGINE.md`](../AI_ENGINE.md).

## Consequences

**Positive**
- Deterministic, offline, instant, free, and testable — the diagnostic engine is covered by ordinary CI.
- **The contribution on-ramp is a YAML file and a log fixture.** No Rust, no build, no Android SDK. This is the
  single best contribution path the project can offer, and it is only possible because rules are data.
- Reliable structured repairs, because a rule names a typed action rather than emitting prose.
- The KB compounds permanently. A model call does not.
- Works in corporate and air-gapped environments, which is where much enterprise adoption lives.

**Negative**
- **Novel errors get nothing** until a rule exists (or the user enables AI).
- Someone must curate the KB. Rule quality is a maintenance obligation, not a one-time cost.
- Over-broad rules are actively harmful — a confident wrong answer is worse than no answer.

**Mitigations**
- Negative fixtures are mandatory, specifically to catch over-broad matching.
- Confidence must be justified by *corroborating context*, not pattern-matching alone; a rule matching only a
  generic string is capped at 0.5 by a schema lint. Below 0.6, one-click repair is disabled.
- A "wrong diagnosis?" report button on every diagnosis, feeding rule ids and signals back to maintainers.
- Automated watchers open PRs when upstream projects publish changes ([`COMPATIBILITY.md §5`](../COMPATIBILITY.md#5-maintenance)).

## Metric

**The AI engine's success metric is that it gets called less often over time.** This is unusual for an AI feature
and it is correct here: the fast, free, offline, testable path should continuously absorb the slow, costly,
uncertain one.

## Alternatives considered

**LLM-first with BYO key.** Fastest to build, handles novel errors from day one. Rejected for the properties above,
principally untestability and the loss of the contribution on-ramp.

**Hosted Catalyst AI service.** Would enable aggregate learning and a business model. Rejected for v1: requires
accounts, infrastructure, a privacy policy, and GDPR posture on day one — for a payload (build logs) that routinely
contains keystore paths, tokens, and usernames.

**Rules only, no AI at all.** Tempting for purity. Rejected because the drafting loop is what makes KB growth
sustainable rather than dependent on maintainer heroics.
