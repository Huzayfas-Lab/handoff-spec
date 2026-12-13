---
name: handoff
description: Use ONLY when the user types /handoff or says the word "handoff" (save state), or says "resume work" (pick state back up). Never run on its own, never at session end, never proactively.
---

# Handoff — session state lives in a file, not in your head

`HANDOFF.md` in the project root carries the state from one session to the next. "Resume work" then costs zero re-explaining.

**Run only when the user asks.** Do not write or update `HANDOFF.md` on your own — not at the end of a session, not when work is half-done, not when the user says goodbye.

## Mode 1 — Saving ("handoff" or /handoff)

Write or **overwrite** `HANDOFF.md` in the project root. Replace old content. This file is a snapshot, not a log.

```markdown
# Handoff — updated <today's real date>

## Active goal
One sentence: what we are trying to ship and why.

## Done this session
- Short bullets, only what changed.

## In flight / partially done
- What is half-finished and exactly where it stands (file, function, step number).

## Exact next action
The literal first thing the next session should do. One item, specific:
"Run `npm run build` in web/ and fix the TypeScript error in src/lib/audio.ts", not "continue the work".

## Suggested skills
- Skills the next session should use and why — or "None".

## Running processes
- Dev servers / tunnels with port and how they were started — or "None".

## Watch out for
- Decisions already made (do not re-argue), gotchas hit, constraints the user stated.
```

Rules:
- Use today's real date. Never a placeholder.
- Pull facts from the actual session. Never write "TBD".
- Do not copy content that lives elsewhere (specs, plans, PR diffs, commits, issues). Point to it by file path or URL.
- Never write API keys, passwords or other secrets into this file. Write env var **names** and file paths only.
- Confirm in one line: "Handoff saved to HANDOFF.md — next session, just say 'resume work'."

## Mode 2 — Resuming ("resume work")

1. Read `HANDOFF.md` **before** exploring the code or asking anything.
2. Check "Running processes" against reality. Notes may be stale.
3. Tell the user in one or two plain sentences what you are picking up, then do the "Exact next action". Use the "Suggested skills" if any are listed.
4. If `HANDOFF.md` is missing or clearly out of date (it contradicts the files on disk), say so. Rebuild the state from the files. Then ask whether to save a fresh handoff.

## Common mistakes

| Mistake | Fix |
|---|---|
| Writing a handoff nobody asked for | Only on "handoff" or /handoff |
| Appending to HANDOFF.md forever | Overwrite. Keep it under one screen |
| Vague next action ("keep going") | Name the file, command or button |
| Resuming by re-exploring the whole repo | Read HANDOFF.md first. Explore only what it points at |
| Writing the handoff only in chat | Chat dies with the session. The file is the handoff |
| Pasting a whole spec or plan in | Link to it by path |
