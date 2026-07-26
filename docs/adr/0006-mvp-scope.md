# ADR 0006 — MVP: three OSes, Android target, iOS detect-and-delegate

**Status:** Accepted · 2026-07

## Context

The brief scoped v1 to Expo but did not scope operating systems or build targets. It listed "Build IPA" as a
first-class button alongside "Build APK".

Research established that iOS is constrained by Apple's licensing, not by our engineering
([`RESEARCH.md §2.1`](../RESEARCH.md#21-ios)):

- IPA builds require macOS and Xcode. There is no workaround.
- Xcode cannot be redistributed or bundled, requires an authenticated Apple ID for a ~15 GB download, and its
  license acceptance requires `sudo`.
- Apple IDs cannot be added to Xcode programmatically; signing automation must use App Store Connect API keys.

Meanwhile, the population in the most pain is **Windows developers**, where `PATH` limits, `MAX_PATH`, Defender
interference, and emulator acceleration conflicts compound on top of the ordinary problems, and where the existing
tooling ecosystem (`mise`, `asdf`, Nix, most blog posts) assumes Unix.

## Decision

**v1 ships on Windows, macOS, and Linux. Local builds target Android only. iOS is detect-and-delegate.**

| Host | Android | iOS |
|---|---|---|
| Windows | Build locally ✓ | Delegate to EAS, with an honest explanation |
| macOS | Build locally ✓ | Detect Xcode/CocoaPods/simulators, report state, delegate builds |
| Linux | Build locally ✓ | Delegate to EAS |

The constraint is encoded in the type system, not in documentation. `BuildTarget::supports()` returns
`Support::RequiresHost(MacOS)` for `ios-ipa` on non-macOS hosts, so the UI and CLI *cannot* render a button that
fails four minutes later ([`PLUGIN_SYSTEM.md §2.3`](../PLUGIN_SYSTEM.md#23-buildtarget--produce-an-artifact)).

## Consequences

**Positive**
- Serves the largest hurting population from day one.
- Never promises something Apple's licensing forbids — the fastest way to lose credibility would be an IPA button
  on Windows that cannot work.
- A single build target keeps the MVP genuinely achievable at high quality.
- Cross-platform from the start forces the hard portability problems (linking strategies, process-tree kill, path
  handling) to be solved in the architecture rather than retrofitted.

**Negative**
- macOS users get less than they might expect from a mobile dev tool.
- Three OSes means a 3× CI matrix and 3× the platform-specific bugs, from the first release.
- iOS developers may dismiss v1 as not for them.

**Mitigations**
- macOS still gets full Android support plus honest iOS *detection* — which alone resolves a meaningful class of
  "why won't my simulator start" issues.
- iOS depth is the first post-1.0 item in [`ROADMAP.md`](../ROADMAP.md#beyond).
- The portability cost is paid deliberately: retrofitting Windows support onto a Unix-shaped tool is how most
  tools in this space ended up with a weak Windows story.

## Alternatives considered

**macOS-first with both build targets.** Deepest single-platform experience, smallest support matrix. Rejected: it
abandons the developers who suffer most, and macOS users already have the best existing tooling — the marginal
value there is lowest.

**Windows-first, Android only.** Tightest scope, clearest marketing story, targets the sharpest pain. Rejected: it
alienates the macOS-heavy React Native community early, and a tool that only works on one OS struggles to attract
the contributor base this project needs.
