---
name: Laziness protocol
description: "Use when refactoring, evaluating diff size, or tempted to add abstractions, layers, or signal threading."
tags: [Simplicity]
source: https://app.notion.com/p/41b019c963d081fa98a3d5fd9fec8981
---

# Laziness protocol

Consolidate decisions. Do not repeat the same choice in several places. Put it behind one source of truth and pass the result as a simple flag.

Minimize the diff. Make the smallest change that solves the problem. Fewer lines beat "elegant" boilerplate. Removed lines don't count against the diff. Minimize what you add.

DRY the structure, not every line. Three similar statements still beat a premature abstraction.
