# ADR 0011 — Monorepo; TanStack Query + Zustand

**Status:** Accepted · 2026-07

## Context

Two related decisions the brief asked to be justified rather than assumed: "monorepo if justified", and a choice
among Zustand, Redux, TanStack Store, Jotai, and signals for frontend state.

## Decision A — Monorepo

**One repository: a Cargo workspace for the engine, a pnpm workspace for the UI and docs.**

The justification is specific rather than fashionable: **the CLI and the GUI are the same engine**
([ADR 0001](0001-desktop-stack.md)). Splitting them would mean version-skewing a library against two consumers that
must ship together — all the coordination cost of multi-repo with none of the independence benefit.

Three further couplings reinforce it:

- The rule KB and compatibility data (`data/`) evolve with the engine that reads them. A rule schema change and its
  consumer must land atomically.
- TypeScript bindings are generated from Rust types. Cross-repo generation is a synchronisation problem nobody
  enjoys.
- The acceptance tests exercise CLI, GUI, and engine together.

Structure and the enforced dependency-direction rules: [`PROJECT_STRUCTURE.md`](../PROJECT_STRUCTURE.md).

**Consequences.** Atomic cross-cutting changes; one CI pipeline; one issue tracker. Costs: a larger clone, longer
full builds, and CI that must be path-filtered so a docs change does not trigger a three-platform build matrix.
Both costs are addressed with sccache, cargo caching, and path filters — standard, solved problems.

**Rejected:** separate repos for engine / GUI / CLI / data. The version coordination burden exceeds any benefit at
this scale. Revisit only if the data assets grow their own independent contributor community, at which point
`data/` splitting out is the natural first cut.

## Decision B — Frontend state

**TanStack Query for engine state. Zustand for local UI state.**

The evaluation is smaller than it appears, because with a Rust core **almost all application state lives in the
engine, not the UI.** Toolchain status, project facts, plans, build progress, and history are all out-of-process.
The UI is a view over streamed engine state, not an owner of state.

That reframes the question from "which state manager" to "how do we cache and invalidate remote state" — which is
exactly what TanStack Query is for.

| Library | Verdict |
|---|---|
| **TanStack Query** | **Adopted.** Right shape for request/response plus subscription over the Tauri IPC boundary; gives caching, invalidation, retry, and loading states for free. |
| **Zustand** | **Adopted** for genuinely local state: selected tab, panel sizes, modal stack, log-view filters. Small, unopinionated, no provider ceremony. |
| Redux (+ Toolkit) | Rejected. Substantial ceremony to manage state whose source of truth is another process. Its strengths — time-travel debugging, strict action logs — are already provided by the engine's event stream. |
| Jotai | Rejected. Atom-level granularity solves a re-render problem this UI will not have. |
| Signals | Rejected. Would mean fighting React's model, or adopting a different framework, for no benefit here. |
| TanStack Store | Rejected. Too new to bet a long-lived project's foundation on when Zustand covers the need. |

**Live engine events** (build progress, log lines) do not flow through Query. They arrive on a Tauri event channel
and are pushed into a bounded local buffer — a query cache is the wrong structure for a high-frequency append-only
stream.

**Consequences.** Two small libraries instead of one large one, and a clear rule for which is which: *if the engine
owns it, Query; if only this window cares, Zustand.* The risk is the boundary blurring over time — mitigated by
lint rules preventing engine data from being copied into Zustand stores, where it would immediately go stale.

**Stack, for completeness:** React 19 + TypeScript (strict) + Tailwind + Radix primitives for accessible
components + Vite. Radix is chosen specifically because [`MVP.md`](../MVP.md#definition-of-done) gates the release
on full keyboard navigation and screen-reader support, and hand-rolled dialogs and menus reliably fail that bar.
