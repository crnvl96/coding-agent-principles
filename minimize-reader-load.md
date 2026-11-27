---
name: Minimize reader load
description: "Use when reviewing or shaping code that is hard to trace, choosing abstractions, or managing hidden or mutable state."
tags: [Clarity]
source: https://app.notion.com/p/41b019c963d081fd9ddadafe6e6b84c3
---

# Minimize reader load

Minimize the work a reader must do to understand code. Track layers to trace and state to hold.

- Layers to trace are the indirections between a question and its answer.
- State to hold is the hidden or mutable context the reader must keep in their head.

The two axes are independent. A flat file with 50 globals can be as hard to reason about as a six-layer adapter stack. Line counts, cyclomatic complexity, and "clean architecture" are proxies for reader load. Guard both axes.

- Collapse layers that cost more than they save. Candidates include wrappers with one caller, adapters with no second implementation, and speculative indirection. Inline them when they add no value.
- Make adjacent layers change the abstraction. A layer that repeats the same methods and arguments adds reader load without hiding complexity. Collapse pass-through layers.
- Demand interface compression. A broad interface that hides little complexity makes readers learn both the interface and the implementation. Prefer boundaries that hide meaningful decisions.
- Shrink state scope. Prefer pure functions that return values over mutations, locals over fields, fields over module state, and module state over globals. Derive values instead of keeping copies in sync.
- Name the invariant at the boundary, not in every consumer, so the reader learns it once.
- Prefer explicit over clever. A trick the reader has to decode costs more than the lines it saves.
- Before adding a layer or a piece of state, ask whether it reduces reader load elsewhere by at least as much.

Use this practical heuristic. Can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds? If not, cut layers or cut state.
