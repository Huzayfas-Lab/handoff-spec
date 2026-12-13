# Spec <N> — <short title>

**Covers:** ramble points <X, Y, Z>
**Blocked by:** <spec N-1, or "—">
**Blocks:** <spec N+1, and anything downstream>

---

## What this section is

<Paragraph 1 — what is broken, missing or fake today. Plain words, present tense.
Name the real symptom the user sees, not the code behind it.>

<Paragraph 2 — what this section creates, stated in **bold**. One sentence.
If later specs read from what this builds, say so plainly: "This is the spine of
the whole phase — specs 4 and 5 both read from what this section builds. It has
to be right before anything downstream is worth doing.">

---

## <point number>. <the want, as a heading>

**What happens today:** <the current behaviour, plainly. If it is a hardcoded
placeholder or a bug, say which.>

**What I want:** <the wanted behaviour, from the user's side of the screen.
No solution, no file names, no technical mechanism.>

<Optional: one bolded line naming the part that matters most —
"The important part: **moving between exercises never loses what's logged.**">

<repeat one block per ramble point this spec covers, keeping the original numbers>

---

## Boundaries — what this section does NOT touch

- **Not** <adjacent thing>. That is spec <M>. This section stops at "<the exact
  line where it stops>".
- **Not** <another adjacent thing>. That is spec <M>.
- <Any whole feature area ruled out: "No new tabs.">
- Design language stays as-is: `<path to design doc>`. `<locked token>` locked.

---

## Things the grill should get to the bottom of

Seed topics, not answers:

- <An open question about scope — what counts as X? is there ever more than one Y?>
- <An open question about failure or escape — how does the user get out of this?>
- <An open question about time, state or edge case — what happens overnight, at zero,
  past an hour, when the list is empty?>
- <A question about what an existing control should now do, given this change.>
- <A visual question.> **This is a UI question — prototype the options rather than
  describing them.**

---

## How to run the grilling session

Two standing instructions:

1. **Stop when we understand each other.** Ask questions until the picture is genuinely
   shared, then stop. Do not keep interviewing for thoroughness' sake — a drawn-out
   interview that produces no new information is wasted time. Once the remaining questions
   would only confirm what's already agreed, end the session and summarise.
2. **When a question is about exact UI, build it instead of asking.** Some choices are too
   visual to settle in words — placement, layout, what a state actually looks like. For
   those, use `/mattpocock-skills:prototype` and present an **array of options** to choose
   between, rather than describing them.

<User name> is a non-coder. Questions come as a numbered list with lettered options
("1: A, 2: C").

---

## Output of this section

One plan file, produced with `/to-plan`, declaring <spec N-1>'s plan as its blocker.

---

<!-- Everything below is appended by the grilling session. Leave it out until then. -->

## Correction from spec <M>'s grilling (<date>)

<Only when a later grill invalidated something this spec assumed. State what was
believed, state what is actually true, and state what changes as a result. Do not
edit the original want above — the correction sits beside it.>

## Grilled — decided <date>

<Prototype file used, and which options were chosen.>

### 1. <decision area>

- <The decision, and the reason it went that way.>
