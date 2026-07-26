# Vision

*(This document merges what the brief specified as separate `VISION.md` and `MISSION.md`. Two documents describing
the same thing drift apart and eventually contradict each other. One document, one source of truth.)*

---

## The problem, precisely

Mobile development has an unusual property: **the tooling is harder to install than the product is to build.**

A competent developer can build a working Expo screen in twenty minutes. Getting to the point where they can *run*
it on Android takes a day — sometimes several — and none of that time teaches them anything they will ever use
again. It is pure friction:

- a JDK that is either missing, too old, too new, or three JDKs where the wrong one is first on `PATH`
- an Android SDK that requires an IDE to install and licenses nobody has accepted
- a `PATH` that has accumulated entries for years and now silently resolves the wrong binary
- a Gradle error message that names a Java class file version number instead of saying "your Java is too new"
- a teammate whose machine works, for reasons neither of you can identify

**This friction is regressive.** An experienced developer with a working machine barely notices it. A student on
Windows, a bootcamp graduate, a freelancer setting up a new laptop, or an agency onboarding a contractor absorbs
the full cost. The people least equipped to debug a toolchain are the ones who pay the most to use it.

---

## What Catalyst is

> **The intelligent layer above the mobile toolchain.**

Not a replacement for Expo, React Native, Flutter, Gradle, Android Studio, Xcode, or EAS. Those are good tools
solving hard problems. Catalyst owns the thing none of them own — **the developer's environment** — and does four
things with it:

**Detect** everything, honestly, including the failure modes nobody reports (a correct version that is shadowed on
`PATH` by an incorrect one).

**Acquire** what is missing, verified, without manual downloads or IDE installs.

**Diagnose** failures in human language, with a cause, a confidence score, and evidence — because
`Unsupported class file major version 67` is a fact about a file format, not an explanation.

**Repair** with one click, as a previewed, reversible plan — never a mystery script.

---

## Beliefs that shape the design

Each of these is contestable. They are stated so contributors can argue with them explicitly rather than discover
them by surprise in code review.

**1. Environment problems are a data problem, not a UI problem.**
Anyone can build a nice window with an "Install" button. The hard part is knowing that Expo 55 needs AGP 8.7.3
which needs JDK 17, and that JDK 21 will fail in a specific way. That knowledge does not exist in machine-readable
form anywhere ([`RESEARCH.md §1.3`](RESEARCH.md#13-the-finding-that-matters-most)). Building and maintaining it is
the actual work. See [`COMPATIBILITY.md`](COMPATIBILITY.md).

**2. A tool that manages global state becomes part of the problem.**
The reason environments break is that `PATH` and `JAVA_HOME` are global mutable variables written by many
uncoordinated processes over years. Catalyst refuses to become another writer. It owns its own store and
constructs environments per process. See [`ENVIRONMENT_MODEL.md`](ENVIRONMENT_MODEL.md).

**3. Magic must be inspectable or it is indistinguishable from malware.**
"One click and everything works" is only trustworthy if the user can see what the click will do and undo it
afterwards. Every mutation is a previewed Plan with a rollback journal. Magic that cannot be inspected is a thing
developers correctly refuse to install.

**4. Deterministic beats plausible.**
An LLM guessing at a Gradle error is impressive once and unreliable forever. A tested rule that fires the same way
every time, offline, in microseconds, is genuinely useful. AI handles the tail and converts it into rules — and
its success metric is being called less often. See [`ERROR_ENGINE.md`](ERROR_ENGINE.md).

**5. Honesty about limits is a feature.**
Catalyst cannot install Xcode; Apple forbids it. It cannot build IPAs on Windows. Saying so plainly, in the UI,
at the moment it matters, builds more trust than a button that fails after four minutes. Every constraint we
encode in a type is a lie we cannot accidentally tell.

**6. Success means being needed less.**
The goal is that developers spend zero time thinking about their toolchain — including zero time thinking about
Catalyst. This rules out engagement metrics, growth loops, and anything that makes the tool sticky rather than
useful. See [`MVP.md`](MVP.md#success-metrics-post-launch).

---

## Who this is for

Ordered by how much the current situation costs them:

1. **Developers on Windows** — where the pain is worst and the existing tooling assumes Unix
2. **Students, bootcamp graduates, and self-taught developers** — no senior colleague to unblock them
3. **Freelancers and agencies** — new machine, new client, new toolchain, repeatedly
4. **Teams onboarding** — the committed `catalyst.toml` replaces a wiki page that was already out of date
5. **Experienced developers** — who know how to fix all of this and are tired of doing it

---

## What "done" looks like

A developer on a fresh Windows laptop, who has never installed Java, clones an Expo repository. They install one
application. They open the project. They click one button. Twenty minutes later — almost all of it downloading —
they have an APK on their phone.

They never opened a terminal. They never read documentation. They never learned what `JAVA_HOME` is.

**They should not have to. That was never their job.**

---

[`RESEARCH.md`](RESEARCH.md) · [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`MVP.md`](MVP.md) · [`ROADMAP.md`](ROADMAP.md)
