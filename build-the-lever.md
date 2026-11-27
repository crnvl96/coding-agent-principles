---
name: Build the lever
description: "Use for any non-trivial work, not just bulk work (edits, migrations, analyses, checks): build a codemod, generator, or script instead of doing it by hand. The bar is triviality, not repetition."
tags: [Leverage]
source: https://app.notion.com/p/41b019c963d0813ea63ec02529be59ae
---

# Build the lever

A codemod, generator, or script does the work the same way every time and reruns for free. The tool is one artifact a reviewer can read and rerun to check the work. Hand-done changes can only be re-verified by redoing them. A deterministic script turns "trust me" into "run this".

- Do the first unit by hand to learn the recipe, then build the tool. Prove it by rerunning it on that unit and diffing against your hand-done version. Follow [Make operations idempotent](make-operations-idempotent.md) to make the lever safe to rerun.
- Codemod or script for edits, generator for repetitive files, a dump-to-sqlite query for analysis, a rerunnable check for verification.
- A deterministic lever beats fan-out. If the tool can process every unit in one pass, run it yourself. Don't fan out delegates to hand-apply what a script can do.
- Applying this principle produces a file. If you cited it and there is no codemod, script, generator, or delegate skill in the diff, you didn't apply it.

Follow [Laziness protocol](laziness-protocol.md). Build the smallest script that does or proves the job, never a framework.
