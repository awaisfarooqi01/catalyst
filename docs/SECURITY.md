# Security & Threat Model

Catalyst downloads executables from the internet, extracts archives, spawns processes, and writes to the
filesystem — on developer machines that hold source code, signing keys, and cloud credentials.

**It is precisely the kind of program a supply-chain attack wants to be inside.** This document is therefore a
design constraint, not a compliance appendix.

---

## Assets we are protecting

| Asset | Why an attacker wants it |
|---|---|
| The developer's machine | Code execution on a trusted endpoint |
| Signing keys and keystores | Ship malware as the victim's app to their users |
| Cloud credentials (`EXPO_TOKEN`, `EAS_*`, cloud CLIs) | Pivot into CI and production |
| Source code | Theft, and injection of backdoors upstream |
| **The apps built by Catalyst users** | The highest-value target. Compromise the tool, compromise every app built with it. |

The last row governs everything below. Catalyst sits inside the build pipeline of other people's products.

---

## Threat model

| # | Threat | Mitigation |
|---|---|---|
| T1 | Malicious or tampered toolchain download | Pinned SHA-256 in a signed source manifest; verify **before** extraction; HTTPS + cert validation; TOFU-pinned hosts. A hash mismatch is a hard failure — never a warning. |
| T2 | Compromised upstream host (nodejs.org, Foojay, dl.google.com) | Digests pinned in-repo and reviewed in PRs. A silently-changed upstream artifact fails verification. Vendor signatures checked where published (Node's `SHASUMS256.txt.sig`). |
| T3 | Archive path traversal / zip-slip | Every entry path canonicalised and confined to the destination root before write. Symlink entries rejected. Extraction fuzzed in CI. |
| T4 | Malicious diagnostic rule proposing a harmful repair | Rules are data, but repairs are **not arbitrary commands** — they select from a fixed set of `RepairAction` types with typed parameters. Rule bundles are signature-verified. Destructive repairs require confirmation. |
| T5 | Poisoned compatibility matrix directing installs to attacker versions | Signed manifest; resolutions still verified against pinned digests, so a bad matrix cannot cause an unverified download. |
| T6 | Malicious third-party plugin | **v1: no dynamic plugin loading at all.** v2: WASI capability sandbox + signed manifests + explicit trust prompt ([`adr/0005`](adr/0005-plugin-model.md)). |
| T7 | Secret exfiltration via AI diagnosis | Redaction pipeline is fail-closed, fixture-tested, and the payload is previewed in full before the first send. Off by default. ([`AI_ENGINE.md §3`](AI_ENGINE.md#3-redaction--the-non-negotiable-part)) |
| T8 | Secrets leaking into logs, crash reports, or bug reports | Same redaction pipeline applied to every outbound artifact. Local logs are redacted at write time for secret-shaped values. |
| T9 | Compromised Catalyst release | Reproducible builds where achievable, signed artifacts, SLSA provenance, published checksums, protected release branch, mandatory review, no unreviewed direct push. |
| T10 | Dependency compromise in our own supply chain | `cargo-deny` + `pnpm audit` in CI, lockfiles committed, Dependabot with review, minimal dependency surface as an explicit review criterion. |
| T11 | Privilege escalation | **v1 never requires elevation.** The hermetic model means no writes to system locations. The only elevation-adjacent path is opt-in `env export --global`, which writes user-scope settings only. |
| T12 | Malicious project file (`catalyst.toml`) in a cloned repo | Treated as untrusted input: schema-validated, no command execution, no arbitrary paths, no URL overrides for download sources. Opening a project must never execute anything. |
| T13 | Local privilege boundary — another process reading the store | Store is user-scoped with restrictive permissions; secrets never stored there (keychain only). |

T12 deserves emphasis. Developers clone untrusted repositories constantly. **Opening a project in Catalyst must be
as safe as opening it in a text editor.** No project-supplied value may become a command, a download URL, or a path
outside the workspace. Nothing in a project file can trigger network access without user action.

---

## Design rules

These are non-negotiable and reviewable:

1. **No `curl | sh`. Ever.** Not in the installer, not in documentation, not in a repair action.
2. **Verify before use, always.** Downloads are verified before extraction; store entries are verified before
   linking; `catalyst store verify` re-hashes on demand.
3. **Fail closed.** Verification failure, redaction failure, or signature failure aborts. There is no
   "continue anyway" for integrity checks.
4. **Least privilege by construction.** The Tauri capability allowlist grants the UI no filesystem, shell, or
   network access. Every privileged operation goes through a typed core command that validates its inputs.
5. **Secrets live in the OS keychain**, reached through the `Keychain` port. Never in `config.toml`, never in the
   repo, never in logs, never in environment dumps.
6. **Consent is explicit and recorded.** License acceptance, AI transmission, crash reporting, and global env
   export each require a distinct, revocable action. No bundled consents, no pre-checked boxes.
7. **Nothing leaves the machine without a preview.** Every outbound payload is shown in full first.
8. **Repairs are typed, not scripted.** A `RepairAction` is a Rust enum with validated parameters. There is no
   `Step::RunShellScript`, and adding one requires an ADR.

---

## Supply-chain posture for our own releases

- Conventional commits → automated, reviewable changelog
- Protected `main`; required review; required green CI; no force-push
- Release artifacts built in CI from a tagged commit, never from a developer machine
- **Windows:** Azure Trusted Signing (avoids EV hardware tokens, works in CI)
- **macOS:** Developer ID signing + notarisation. *Requires Apple Developer Program membership at $99/year —
  a real, recurring cost for an OSS project that must be budgeted before launch, not discovered at release.*
- **Linux:** signed AppImage/deb/rpm; published checksums
- Auto-update: signature verified before any update is applied; rollback on failed verification
- SBOM published per release; SLSA provenance attestation

---

## Reporting a vulnerability

**Do not open a public issue.** Use GitHub Private Vulnerability Reporting on this repository, or email the address
in `SECURITY.md` at the repository root once the project is public.

Commitments: acknowledgement within 72 hours; assessment within 7 days; coordinated disclosure with a 90-day
default; credit unless anonymity is requested.

---

## Deliberate limitations

Stated so they are choices rather than oversights:

- **Catalyst does not sandbox the build tools it runs.** Gradle, Metro, and npm scripts execute with the user's
  full privileges — as they would if invoked directly. Catalyst does not increase this exposure, but it does not
  reduce it either. Sandboxing third-party build systems is out of scope.
- **Adopted (unmanaged) SDKs cannot be integrity-guaranteed.** When a user adopts an existing Android Studio SDK
  ([`ENVIRONMENT_MODEL.md §6`](ENVIRONMENT_MODEL.md#6-coexistence-with-existing-installs)), Catalyst did not
  install it and cannot vouch for it. Findings there are labelled `unmanaged`.
- **Trust in upstream vendors is a dependency.** If Google signs a malicious `platform-tools`, digest pinning
  detects a *change*, not malice. Pinning plus PR review of digest updates is the practical mitigation.
