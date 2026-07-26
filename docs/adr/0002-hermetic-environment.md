# ADR 0002 — Hermetic toolchain store; never mutate global environment

**Status:** Accepted · 2026-07

## Context

The original brief listed "configure PATH", "configure JAVA_HOME", and "Repair PATH" as headline one-click features.

Research contradicted this. The failures Catalyst exists to fix are overwhelmingly *caused by* global environment
mutation ([`RESEARCH.md §2.4`](../RESEARCH.md#24-windows)):

- `PATH` accumulates duplicate `platform-tools` entries from years of installs; the wrong one wins
- `JAVA_HOME` points at a JDK removed long ago
- Projects needing different JDKs force a manual switching ritual
- On Windows, user `PATH` has a practical ~2047-character limit that appending tools eventually corrupt
- Uninstalling any of it is archaeology

A tool that fixes these by writing global state becomes one more uncoordinated writer of the same global mutable
variable.

## Decision

**Catalyst maintains a content-addressed toolchain store and constructs the environment per child process. It never
writes global environment state unless the user explicitly asks.**

- `~/.catalyst/store/` — immutable, content-addressed, shared across projects
- `~/.catalyst/envs/<hash>/` — derived, disposable per-workspace views
- Child processes are spawned with a fully-resolved `env.json`
- Global `PATH` / `JAVA_HOME` / `ANDROID_HOME`: untouched by default

"Repair PATH" is reframed as **PATH Analysis**: inspect the user's `PATH`, identify shadowed and stale entries,
explain where each came from, and offer to fix the ones the user approves. Diagnosis, not dominion.

Terminal parity is provided at three opt-in levels: `catalyst exec` / `catalyst shell`, a `direnv`-style shell hook,
and an explicit, previewed, reversible `catalyst env export --global`.

Full design: [`ENVIRONMENT_MODEL.md`](../ENVIRONMENT_MODEL.md).

## Consequences

**Positive**
- Per-project versions coexist. JDK 17 and JDK 21 projects build simultaneously with no switching.
- **Uninstall is `rm -rf ~/.catalyst`.** Nothing else on the machine was modified.
- Reproducible: a committed `catalyst.toml` + `catalyst.lock` gives a team identical toolchains on three OSes.
- **No privilege escalation is ever needed**, because nothing is written to system locations.
- Cannot corrupt an existing Android Studio, nvm, or SDKMAN setup.
- Enables `isolated` vs `inherit` A/B diagnosis — if a build passes isolated and fails inherited, something on the
  user's `PATH` is interfering, and Catalyst can name it.
- Sidesteps the Windows `PATH` length limit entirely.

**Negative**
- The user's own terminal does not inherit the environment by default. This is a genuine UX cliff.
- Possible duplicate disk usage against an existing SDK.
- Store growth requires garbage collection.
- Substantially more machinery than `setx JAVA_HOME`.

**Mitigations**
- Three opt-in terminal-parity levels ([`ENVIRONMENT_MODEL.md §5`](../ENVIRONMENT_MODEL.md#5-terminal-parity)).
- Adopt-in-place is the default for an existing Android Studio SDK — read-only, no re-download.
- `catalyst store gc` with previewed plans and a size indicator in the UI.
- All complexity is contained in `catalyst-store`, behind ports, heavily tested.

## Alternatives considered

**System-first (as the brief implied).** Install to system locations, own global `PATH` and `JAVA_HOME`. Rejected:
invasive, hard to reverse, collides with existing installs, no per-project pinning, and known to corrupt Windows
`PATH`. It reproduces the disease.

**Strictly hermetic with no export path.** Purest, and rejected as user-hostile: `npx expo run:android` failing in
the user's own terminal is not an acceptable steady state.

**Containers (Docker/WSL).** Genuinely hermetic, but Android emulators need hardware acceleration, GUI forwarding
is painful, and file-system performance for `node_modules` on Windows bind mounts is poor. A heavier answer to a
problem that native isolation solves.

**Delegate to Nix or mise.** Nix's Windows story is a non-starter for the primary audience; mise is Unix-shell
shaped and provides no license consent flow, diagnosis, or build orchestration. Both remain useful *inspirations* —
pnpm's content-addressed store and Nix's immutability directly informed this design.
