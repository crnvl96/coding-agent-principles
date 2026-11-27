---
name: Outcome oriented execution
description: "Use when a planned rewrite or migration would otherwise need temporary compatibility code to keep every step working."
tags: [Simplicity]
source: https://app.notion.com/p/41b019c963d081eeb847d777d4ce65ef
---

# Outcome oriented execution

Optimize for the intended, verifiable end state rather than preserving smooth intermediate states.

Keeping every intermediate step fully stable often creates temporary compatibility code that becomes long-lived debt. Converge on the target architecture and prove correctness at explicit verification boundaries.

Use [Sequence verifiable units](sequence-verifiable-units.md) to define the green checkpoints at phase boundaries. Keep planned intermediate breakage inside those units.

Core rules:

- Prioritize end-state integrity over transitional stability
- Intermediate breakage is acceptable when it is planned, scoped, and reversible

Guardrails:

- Use this for planned rewrites and migrations with explicit phase boundaries
- Declare where temporary breakage is acceptable
- Keep high-signal checks for actively touched areas while migrating
- Require full static and runtime verification at plan completion
