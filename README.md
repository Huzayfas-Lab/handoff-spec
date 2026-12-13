# handoff-spec — two skills for Claude Code

- **/handoff** — saves where you are to `HANDOFF.md`. Say "resume work" in the next session to pick it back up. It only runs when you ask.
- **/to-spec** — turns a messy list of wants into ordered spec files in `plans/specs/`.

## Install

Type these two lines into Claude Code, one at a time:

```
/plugin marketplace add Huzayfas-Lab/handoff-spec
/plugin install handoff-spec@handoff-spec
```

Then restart Claude Code.

## Use

- Type `/handoff` (or say "handoff") to save. Next time, say "resume work".
- Type `/to-spec`, then describe everything you want built.

## Update later

```
/plugin marketplace update handoff-spec
```

## Also recommended: grill-me (by Matt Pocock)

Pairs well with /to-spec: it interviews you about each spec. Source: https://github.com/mattpocock/skills

This installs only grill-me, not all of Matt's skills. It needs Node.js.

1. Open a terminal (not Claude Code) and run:
   ```
   npx skills@latest add mattpocock/skills
   ```
2. In the list, tick only **grill-me** and **grilling**. grill-me needs grilling to work.
3. When it asks which agent, pick **Claude Code**.
4. Restart Claude Code, then type `/grill-me`.
