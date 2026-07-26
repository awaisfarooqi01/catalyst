# ADR 0013 — Rename before public launch

**Status:** Proposed · 2026-07 · *Requires a decision before the repository is made public*

## Context

"Catalyst" was specified as a working title, with renaming acknowledged as a later possibility. Research suggests
it should happen **earlier than later**, because the collision is unusually bad for this specific product.

### The collisions

| Existing use | Severity for us |
|---|---|
| **Mac Catalyst** — Apple's framework for running iPad apps on macOS | **Critical.** A mobile-development technology, from the platform vendor we integrate with, in the exact domain we occupy. |
| Cisco Catalyst — networking hardware | High. Enormous SEO footprint. |
| Catalyst (Perl web framework) | Moderate. Developer-tools adjacent. |
| Catalyst Elements, Catalyst by Zoho, AMD Catalyst (legacy drivers) | Low individually, cumulative. |

### Why the Mac Catalyst collision is worse than a normal name clash

An ordinary collision costs search ranking. This one causes **active confusion in our own domain**:

- A developer searching "catalyst ios build" gets Apple's documentation. That is the correct result for the query,
  and it is not a fight we can win.
- Our own documentation becomes ambiguous: "Catalyst supports iOS builds" reads as a statement about Apple's
  framework.
- Users may reasonably assume an official Apple relationship — a misapprehension we would have to correct
  repeatedly, and one with trademark implications.
- Community support becomes noisy: "Catalyst build failed" is unanswerable without disambiguation.

### Why renaming later is expensive

The cost of a rename compounds with every one of these:

```
repository URL  ·  crate names (catalyst-core, catalyst-cli, …)  ·  binary name in
scripts and CI  ·  ~/.catalyst  ·  catalyst.toml in users' repositories  ·  CATALYST_*
env vars  ·  CAT-Ennnn error codes  ·  documentation links  ·  package registries  ·
blog posts and Stack Overflow answers  ·  muscle memory
```

`catalyst.toml` is the sharpest edge. Once it is committed to users' repositories, renaming it means either a
migration path maintained indefinitely or breaking every existing project. **The window closes at first public
release, not at 1.0.**

## Decision (proposed)

**Choose a final name before the repository is made public.** Phase 3 (scaffolding) is the last cheap moment —
crate names, the store directory, the config filename, and error-code prefixes are all created there.

### Criteria

1. **No collision in developer tooling, mobile development, or Apple/Google platform terminology** — check first,
   creatively second.
2. Available: `.dev` domain, GitHub organisation, npm, crates.io, Homebrew formula, winget.
3. Short enough to be a comfortable CLI verb — ideally ≤ 8 characters typed many times a day.
4. Pronounceable and spellable after hearing it once. It will be said aloud in support conversations.
5. Not a common English word (unsearchable), not a misspelled one (annoying forever).
6. Trademark-clearable in software.
7. No unfortunate meaning in major languages.

### Process

1. Generate candidates against the criteria.
2. Screen: web search, GitHub, npm, crates.io, and a basic trademark search per candidate.
3. Shortlist 3–5, check domain and org availability.
4. Register defensively before announcing.
5. Record the final choice as an ADR superseding this one.

### If the name is kept

That is a legitimate decision, and it should then be made deliberately with mitigations planned: consistent use of
a distinguishing qualifier in all public material, an SEO strategy that concedes the head terms, and a documented
FAQ entry disclaiming any Apple relationship. What should not happen is drifting into the name by default because
renaming kept feeling premature.

## Consequences

**If renamed now:** a few hours of work in Phase 3, and the problem disappears permanently.

**If renamed after launch:** migration shims for `catalyst.toml` and `~/.catalyst`, deprecated crate names,
redirects, a confusing period for the community, and a permanent trail of stale references.

**If never renamed:** persistent SEO disadvantage, recurring user confusion in the exact domain the product serves,
and a small but non-zero trademark risk.
