# ADR 0007 — Foojay Disco API and Temurin for JDK acquisition

**Status:** Accepted · 2026-07

## Context

JDK version mismatch is the single most common cause of Android build failure. Catalyst must therefore install and
manage JDKs — which raises a licensing question and a sourcing question.

**Licensing:** Oracle JDK's terms make unattended download and redistribution a liability. The freely
redistributable builds are Eclipse Temurin (GPLv2+CPE), Azul Zulu, Amazon Corretto, and the Microsoft Build of
OpenJDK.

**Sourcing:** each vendor has its own download URLs, naming schemes, and archive layouts. Scraping them
individually is fragile, and every vendor change breaks users.

## Decision

**Use the [Foojay Disco API](https://api.foojay.io) for JDK discovery and download metadata, with Eclipse Temurin
as the default distribution and per-project override.**

The decisive fact: **Foojay Disco is what Gradle's own toolchain resolver uses**
(`org.gradle.toolchains.foojay-resolver-convention`), and Android Studio adopted it for automatic JDK provisioning.
When the entire purpose of the feature is to stop Gradle and the environment from disagreeing about Java, resolving
JDKs *the same way Gradle does* is the obviously correct choice.

Temurin as the default matches Gradle's own resolver ordering (Temurin first, then AOJ) and is the most widely
deployed OpenJDK build.

Downloads are verified against digests pinned in `data/sources/` and reviewed in PRs
([`SECURITY.md` T1/T2](../SECURITY.md#threat-model)).

## Consequences

**Positive**
- One vendor-neutral API instead of N scrapers. Vendor URL changes are absorbed upstream.
- Alignment with Gradle and Android Studio behaviour reduces the class of "Catalyst picked a different JDK than
  Gradle would have" bugs to near zero.
- No Oracle licensing exposure.
- Users can pin a specific distribution when a project or employer requires one (`jdk = "corretto@17"`).

**Negative**
- A network dependency on `api.foojay.io` for *resolution*. If it is unavailable, new resolutions fail.
- Trusting a third-party metadata service to point at the correct artifacts.

**Mitigations**
- Resolutions are recorded in `catalyst.lock` with pinned digests, so **an existing project never needs Foojay
  again** — only new or changed version requests do. Offline and CI operation is unaffected.
- A pinned fallback source list in `data/sources/` covers direct Temurin/Adoptium endpoints if Foojay is
  unreachable.
- Foojay compromise cannot cause an unverified download: digests come from the reviewed in-repo manifest, and a
  mismatch is a hard failure.

## Related

Node is acquired directly from `nodejs.org/dist` with `SHASUMS256.txt` verification (and GPG signature
verification where available) — no equivalent brokering service is needed or useful there.

The Android SDK is acquired via Google's official `cmdline-tools` and `sdkmanager`, which is the only supported and
scriptable mechanism. See [ADR 0008](0008-license-consent.md) for the licensing dimension.

## Alternatives considered

**Direct Adoptium API only.** Simpler and one less dependency, but locks users to Temurin and diverges from
Gradle's resolution behaviour.

**Bundle a JDK with Catalyst.** Rejected: massively inflates the installer, and one bundled version cannot serve
projects needing 17 and 21 simultaneously — which is the whole point of the
[environment model](../ENVIRONMENT_MODEL.md).

**Delegate to SDKMAN! or `mise`.** Adds a dependency on a Unix-shell-oriented tool with a weak Windows story, and
surrenders control of verification and the store layout.
