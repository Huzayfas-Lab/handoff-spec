---
name: to-spec
description: Use when a pile of wants, bugs or ideas needs breaking into ordered spec files before any grilling or planning has happened — "spec this", "turn this into specs", "break this up", or a long ramble of things that should be built.
disable-model-invocation: true
---

This skill turns a raw ramble into a set of **spec files**: context documents that say what the user wants and why, and deliberately say nothing about how to build it. Each spec is the raw material for a grilling session. This skill stops there — it does not grill, does not plan, does not write code.

The pipeline it feeds:

```
ramble  →  /to-spec  →  grilling session  →  /to-plan  →  plans/new/  →  /orchestrate-loop
```

## Two standing rules

1. **Specs describe wants, never solutions.** No function names, no file layout, no "store it in localStorage". Naming the solution robs the grill of the decision it exists to make. Describe what happens today and what the user wants instead — nothing more.
2. **Every spec carries a `Blocked by:` line**, even when the answer is `—`. The grill, `/to-plan` and `/orchestrate-loop` all read it.

## Process

1. **Number the ramble.** Split what the user said into numbered wants — one number per distinct thing. Show the numbered list back before going further. Every spec later names the point numbers it covers, so nothing can silently vanish.

2. **Group the points into sections by dependency, not by topic.** A section is one thing that must be *right* before the next section is worth building. Three to six sections is the healthy range; fewer means the sections are too big to grill in one sitting, more means they are being split by subject instead of by order.

3. **Explore the repo** enough to fill in the Boundaries section honestly — which spec owns what, and which existing files hold the locked decisions. Read the project's CLAUDE.md, HANDOFF.md and any design or notes files it points at.

4. **Write one file per section**, from `templates/spec.md`. Name them `spec-N-subject.md` in kebab-case. Put them in `plans/specs/`, creating it if missing.

5. **Write the index** from `templates/specs-readme.md` into `plans/specs/README.md`: the order table, and a "locked across all sections" block pulled from the project's own rule files.

6. **Stop.** Report the section order and which spec to grill first. Do not start grilling.

## What the grill writes back

Say this in every spec's Output section, and tell the user at the end:

- The grilling session appends its decisions to the **same spec file**, under `## Grilled — decided <date>`. One file then holds the want, the boundary and the decision — so `/to-plan` reads one file, and the reasoning survives.
- When a grill invalidates something an earlier spec assumed, it adds a `## Correction from spec N's grilling (<date>)` block to the affected spec, above Boundaries. It does not silently rewrite the original want.

## Templates

- `templates/spec.md` — the spec file
- `templates/specs-readme.md` — the index

Fill every placeholder. A spec that leans on the conversation to be understood has failed.
