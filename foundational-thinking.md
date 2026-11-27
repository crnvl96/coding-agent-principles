---
name: Foundational thinking
description: "Use when deciding what to build first in a multi-step task: shared scaffolding such as CI, test infrastructure and shared types, and the core data shape, before any feature logic."
tags: [Leverage]
source: https://app.notion.com/p/41b019c963d08153ae26f98844702332
---

# Foundational thinking

Structural decisions protect option value, so make them first.

Data structures first. Follow [Model the domain](model-the-domain.md) to get the data shape right before writing logic. Define core types early, trace every access pattern, and choose structures that match the dominant paths. Types and data models should converge.

Scaffold first. If something helps every later phase, do it first. Ask "does every subsequent phase benefit from this existing?" CI, linting, test infrastructure, and shared types are scaffold. Sequence for option value: setup before features, tests before fixes. Keep commits small and single-purpose.

Each increment should land a coherent abstraction or deepen one that exists. Do not spread a new capability across callers as special-case coordination.

Follow [Subtract before you add](subtract-before-you-add.md) before scaffolding. Remove dead code first, then lay foundations.
