# Specs — <phase name and what it covers>

These are **context documents, not plans.** Each one describes what <user> wants built or
fixed and why. None of them prescribe code, function names, or technical solutions — that
is deliberate. Each spec is the raw material for a **grilling session**
(`/mattpocock-skills:grilling`), and the grill's job is to turn it into decisions.

## The pipeline

```
spec-N.md  →  grilling session  →  /to-plan  →  plans/new/  →  /orchestrate-loop
```

## Order

Grill and build in this order. Each section is blocked by the one before it.

| # | Spec | Covers | Blocked by |
|---|------|--------|------------|
| 1 | `spec-1-<subject>.md` | <one line> | — |
| 2 | `spec-2-<subject>.md` | <one line> | 1 |

## Why the plans must run one at a time

<Only if true for this project. State the real reason — e.g. a single shared file that
three parallel subagents would overwrite. Then:>
Every plan produced from these specs must declare the previous plan as a **blocker** so
the loop runs them strictly in sequence.

## Locked across all sections

<Pull these from the project's CLAUDE.md and HANDOFF.md. They are binding and not up for
re-opening in a grill.>

- <Design rule and the file that holds it.>
- <Scope rule — what the app will never do.>
- <Proof rule — what counts as "done".>
