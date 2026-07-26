# ADR 0008 — Explicit, recorded consent for Android SDK licenses

**Status:** Accepted · 2026-07

## Context

Android SDK packages cannot be installed until their licenses are accepted. The universal workaround in CI guides
and blog posts is:

```bash
yes | sdkmanager --licenses
```

or copying `licenses/android-sdk-license` hash files into a repository.

These are pragmatic hacks for build machines, where an operator is knowingly representing the environment. **A
shipped desktop product doing this silently on a developer's behalf is different in kind.** License acceptance is
a legal act performed by a person. Automating it invisibly means Catalyst asserts agreement to Google's terms on
behalf of a user who was never shown them.

This is not a hypothetical concern. It is the kind of detail that determines whether a tool is permitted inside a
company.

## Decision

**Catalyst never accepts a license on the user's behalf without an explicit, informed, recorded action.**

The flow:

1. The plan preview declares that consent is required (`Plan.requires_consent`), before anything is downloaded.
2. The **actual license text** is rendered in the UI — not a summary, not a link.
3. The user takes a distinct affirmative action to accept. Not a pre-checked box, not bundled with another consent.
4. The acceptance is recorded in `~/.catalyst/state/consents/` — license id, text hash, timestamp, and the Catalyst
   version that presented it.
5. Only then are the acceptance hash files written and installation proceeds.

For CI, where an operator legitimately represents the machine, an explicit escape hatch exists:

```bash
catalyst licenses accept --all      # deliberately verbose; records consent with a CI marker
```

There is no flag that silently accepts licenses as a side effect of another command.

## Consequences

**Positive**
- Legally sound. Users actually see what they agree to.
- Auditable — the consent record answers "who accepted what, when" for enterprise review.
- Removes a genuine adoption blocker in corporate environments.
- Costs one screen.

**Negative**
- One more step in the "one click and everything works" flow, which is in mild tension with the product's core
  promise.
- Users will click through it without reading, as with all license screens.

**Mitigations**
- Consent is requested **once**, batched for all pending licenses in a single plan — not once per package.
- It appears inside the plan preview the user is already reviewing, so it adds a step to a screen rather than a
  screen to the flow.
- That users may not read it is not a reason to deny them the opportunity. Presenting it is our obligation;
  reading it is theirs.

## Generalisation

The consent mechanism is not Android-specific. It covers every point where Catalyst acts on the user's behalf in a
way that carries legal or privacy weight:

| Consent | Where |
|---|---|
| Android SDK licenses | This ADR |
| Transmitting a log to an AI provider | [`AI_ENGINE.md §3`](../AI_ENGINE.md#3-redaction--the-non-negotiable-part) |
| Sending a crash report | [ADR 0012](0012-telemetry.md) |
| Writing global environment variables | [`ENVIRONMENT_MODEL.md §5`](../ENVIRONMENT_MODEL.md#5-terminal-parity) |
| Apple ID credentials for Xcode (post-v1) | Keychain only, never stored by Catalyst |

Each is separate, individually revocable, and never bundled. **Bundled consent is dark-pattern consent.**

## Alternatives considered

**Auto-accept silently.** What most tooling does. Rejected on the reasoning above.

**Auto-accept with a settings toggle to disable.** Rejected — default-on consent is not consent.

**Refuse to handle licenses at all; require the user to run `sdkmanager` manually.** Maximally conservative and
defeats the product's purpose. The chosen design keeps the automation while preserving the user's agency.
