# AI Engine

The LLM fallback path. It handles the tail of unknown errors that the [rule KB](ERROR_ENGINE.md) does not match,
and it converts those into new rules so the tail shrinks over time.

**Default state: disabled.** Catalyst is fully functional with no AI, no network, and no API key.

---

## 1. Scope

The AI engine does exactly three things:

1. **Diagnose unmatched failures** — when no rule matches, offer an explanation.
2. **Summarise long logs** — condense a 4,000-line build log into what changed and what broke.
3. **Draft rules** — turn a successful diagnosis into a YAML rule draft a human can review and submit.

It does **not**: apply repairs autonomously, write to the filesystem, modify project source, run commands, or make
decisions the user did not initiate. The LLM produces *text and a rule draft*. Every action still routes through
the Plan/Apply engine with human approval.

This boundary is deliberate. A model that can execute repairs on a developer machine, based on its own reading of
a log, is a fundamentally different risk product from one that explains and suggests.

---

## 2. Trust model

```
                       rule KB match?
                    ┌────────┴────────┐
                  yes                 no
                    │                  │
       confidence ≤ 0.99          AI enabled?
       repair: executable        ┌─────┴─────┐
       source: deterministic    no          yes
                                 │           │
                    "No known cause.    redact → preview → send
                     Here's the log     confidence ≤ 0.7 (hard cap)
                     + how to report"   repair: NEVER auto-executable
                                        source: labelled AI-generated
```

**Hard rules, enforced in code rather than convention:**

- AI diagnoses are capped at confidence 0.7 and can never trigger a one-click repair. They may *suggest* a known
  repair action by id, which the user then previews as a normal Plan.
- Every AI-sourced diagnosis is visibly labelled in the UI. Users must always know which engine spoke.
- A rule-KB match always wins over an AI diagnosis, even a low-confidence one. Deterministic beats plausible.

---

## 3. Redaction — the non-negotiable part

Build logs routinely contain material that must never leave the machine. From [`RESEARCH.md §2.5`](RESEARCH.md#25-log-privacy):
absolute paths with real usernames, keystore paths and passwords, `EXPO_TOKEN` and `EAS_*` credentials, API keys
injected as env vars, git remotes with embedded tokens, internal hostnames.

The redaction pipeline runs **before** anything is displayed as "what will be sent," and it is a pure, heavily
tested function — a fixture corpus of real-world logs with expected redactions, run in CI.

| Class | Detection | Replacement |
|---|---|---|
| Home directory | Path prefix match | `~` |
| Username | OS username, plus occurrences inside paths | `<user>` |
| Env vars matching `*(TOKEN\|KEY\|SECRET\|PASSWORD\|CREDENTIAL)*` | Name pattern | `<redacted:NAME>` |
| Known token shapes | Expo, EAS, GitHub, Google API, AWS, JWT prefixes | `<redacted:kind>` |
| Keystore paths & passwords | `-storepass`, `-keypass`, `.jks`/`.keystore` args | `<redacted>` |
| Git remotes with credentials | `https://user:tok@host` | `https://<redacted>@host` |
| Email addresses | RFC-ish pattern | `<email>` |
| IPs and internal hostnames | Pattern + private ranges | `<ip>` / `<host>` |
| Absolute project path | Workspace root | `<project>` |

**Redaction is fail-closed.** If the pipeline errors, nothing is sent. If a line cannot be confidently classified
and it matches a high-entropy-secret heuristic, it is redacted rather than transmitted.

### Mandatory preview

The user sees the exact payload before the first transmission of a session, rendered as a diff:

```
┌─ Send to Claude? ──────────────────────────────────────────────┐
│  Provider: Anthropic (your API key)   ·  ~2,100 tokens         │
│                                                                │
│  - FAILURE: /Users/jane.doe/work/acme-app/android/gradlew     │
│  + FAILURE: ~/<project>/android/gradlew                        │
│  - EXPO_TOKEN=Zx8Kq...                                         │
│  + EXPO_TOKEN=<redacted:expo-token>                            │
│                                                                │
│  47 items redacted                          [ Show full text ] │
│                                                                │
│  [ Cancel ]   [ Send once ]   [ Send, don't ask again ]        │
└────────────────────────────────────────────────────────────────┘
```

"Don't ask again" is per-provider and revocable in settings. "Show full text" shows the complete outgoing payload,
not a summary — a preview the user cannot fully inspect is theatre.

---

## 4. Providers

Bring-your-own-key. No Catalyst backend, no proxy, no account.

| Provider | Notes |
|---|---|
| Anthropic (Claude) | Default when configured; model id from settings |
| OpenAI-compatible endpoint | Covers OpenAI and most self-hosted gateways |
| Ollama / local | Fully offline; no redaction preview required after opt-in, though redaction still runs |
| None | **Default** |

Keys are stored in the OS keychain via the `Keychain` port — never in `config.toml`, never in the repo, never in
logs. The provider abstraction lives behind a trait so a local model and a hosted one are interchangeable.

Cost control: token budget per diagnosis, a monthly cap with a hard stop, and per-call token counts shown in the UI.
A tool that quietly spends the user's money on every failed build will be uninstalled after the first bill.

---

## 5. Prompt construction

Structured context, not a log dump:

```
SYSTEM: You diagnose mobile build failures. Reply as JSON matching the Diagnosis schema.
        State uncertainty explicitly. Never invent version numbers or file paths.

CONTEXT (structured, redacted):
  framework:     expo 55.0.7
  react_native:  0.81.0
  active_jdk:    temurin 17.0.13
  agp:           8.7.3      gradle: 8.14.3      node: 20.19.4
  host:          windows-x64
  failing_task:  :app:mergeDebugNativeLibs
  exit_code:     1

MATRIX SAYS: expo 55 → node >=20.19.4, jdk 17, gradle >=8.14.3, agp 8.7.3   [all satisfied]

RULES CHECKED: 61 rules, no match. Nearest partial: gradle/ndk-missing (0.31)

LOG (redacted, last 200 relevant lines):
  …
```

Passing the resolved environment and the matrix verdict is what separates this from pasting into a chat window.
The model is told what has already been ruled out, which sharply reduces confident-but-wrong answers about version
mismatches that Catalyst has already verified are fine.

The response is parsed against a strict schema and rejected if malformed — no free-text rendering of model output
directly into the diagnosis UI.

---

## 6. The feedback loop

This is the part that makes the AI engine worth building at all:

```
unmatched failure ──▶ AI diagnosis ──▶ user confirms it was right
                                              │
                                              ▼
                                    draft a rule (YAML + fixture
                                    from the redacted log)
                                              │
                                              ▼
                          catalyst rule new --from-diagnosis <id>
                                              │
                                              ▼
                                   contributor reviews → PR → CI
                                              │
                                              ▼
                            every future user gets it instantly,
                            deterministically, offline, for free
```

Each rule promoted this way permanently removes a class of failure from the AI path. **The AI engine's success
metric is that it gets called less often over time.** That is an unusual goal for an AI feature and it is the
correct one here: the fast, free, offline, testable path should keep absorbing the slow, costly, uncertain one.

Nothing is submitted automatically. Rule drafts land in the user's local `data/rules/drafts/` for them to inspect,
edit, and choose to contribute.

---

## Related

[`ERROR_ENGINE.md`](ERROR_ENGINE.md) · [`SECURITY.md`](SECURITY.md) ·
[`adr/0004-diagnostics-engine.md`](adr/0004-diagnostics-engine.md) · [`adr/0012-telemetry.md`](adr/0012-telemetry.md)
