---
name: Subtract before you add
description: "Use before adding code, layers, features, guards or validation to an existing system, and when editing prompts or docs."
tags: [Simplicity]
disable-model-invocation: true
---

# Subtract before you add

When evolving a system, remove complexity first, then build. Default to subtraction.

Make simplification a continual investment. Leave the design slightly simpler and more capable behind the same or smaller surface than you found it.

- Sequence removal before construction
- Land removals as their own first commit, so the change that adds stays small.
- Cut before you polish (get to the minimum before investing in quality)
- Design for observed usage, not speculative edge cases
- No speculative validators, parsers, or guards beyond what the spec demands
- Simplify prompts (remove redundant instructions, excessive templates)
- When a reference has no novel content, delete it rather than leaving a stub
