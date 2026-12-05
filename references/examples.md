# Worked example: a tool with a screen

Read this when the request has visual output and you want to see how the pieces fit, from the first question to the closing guidance. It shows the shape and level of detail. Derive the actual wording, values, and checks from the user's own request and write them in the user's language. For a tool without a screen, see the [CSV example](handoff.md#worked-example-first-usable-csv-report).

**Request.** “I run a small study room. I want to tap each student's name on a tablet when they arrive and see who hasn't come today.”

## During the interview

Restate what you understood, then ask the next question. [Interview flow](interview.md#choose-the-next-question)

> So you want a list for today where one tap marks a student as arrived.
>
> If you tap the wrong student, should a second tap undo it?

## Confirm before writing

> Here is what I am about to write up.
>
> - A one-screen attendance page that you use on the study room tablet
> - First result: today's student list, tap to mark arrived, and a count of who has not arrived yet
> - Left out for now: monthly reports, messages to parents, and login
> - I chose these for you: it opens in the tablet's browser with nothing to install, and the records stay on that tablet only. The screen is calm and roomy, with large rows that are easy to tap
> - Still open: whether to keep past days. Until you decide, it keeps today only
>
> Is this what you want to build, or should anything change?

## Plan excerpt: look and feel

The plan carries the design brief and tokens because the coding agent will not have this skill. In a real plan every color is an actual value, such as a hex code, chosen from the project's own character. They are shown here as descriptions in angle brackets so that no value is copied from this example. [Visual design](visual-design.md#baseline-craft-defaults)

```text
Audience and first task: the teacher, standing, marks an arrival with one tap.
Character: calm, roomy, readable at arm's length.

Tokens
  color      surface <light neutral tinted toward the accent>, card <lighter
             than the surface>, text <softened near-black>, muted text
             <mid neutral that still passes contrast>, border <low-contrast
             neutral>, accent <one hue that fits a calm study room>,
             error <a red kept for failures only>
  type       One sans-serif family that fully covers the user's language.
             16 body, 20 student name, 28 heading.
             Weights 400 and 600. Line height 1.5
  spacing    4, 8, 12, 16, 24, 32
  radius     8 for controls, 12 for cards, fully round for the status pill
  elevation  none on rows, one soft shadow for the undo message

States: empty list, not arrived, arrived, save failed
Review: 30 fictional names including one long name, the narrowest tablet
width, every row at least 44 px tall, arrived shown by icon and text as
well as color, text contrast checked on the real backgrounds
```

## Prompt excerpt

```text
Build the attendance page described in plan.md. Read AGENTS.md and plan.md before editing.
Start with today's list: tap a row to mark the student arrived, tap again to
undo, and show how many have not arrived. Keep every record on the device
and use the fictional student names in plan.md.

Define the tokens in the "Look and feel" section as CSS variables first and
use only those values. When the screen works, compare it with that section
and fix any spacing, color, or radius that does not come from a token.

Verify that marking and undoing change the count, that an empty list shows
its own message, and that a failed save tells the user and keeps the
previous state. Report how to run it and which checks actually ran.

When I report a problem, ask what I did, what I expected, and what I saw,
and reproduce it before changing code. Make one change at a time. Save each
working state with version control and tell me when you have done so.
```

## AGENTS.md excerpt

```markdown
# Project instructions

Before editing, read [plan.md](plan.md) for the scope and checks and
[prompt.md](prompt.md) for the first milestone. In later sessions, check the
current task and use the prompt as context for how the project began.

Keep attendance records on the device and use fictional names in examples
and checks.
```

## Closing

> I wrote three documents.
>
> - `mallo-plan/attendance-check/plan.md`: what we are building and how to check it
> - `mallo-plan/attendance-check/prompt.md`: the text to paste into your coding tool
> - `mallo-plan/attendance-check/AGENTS.md`: where the coding agent starts and the rules it follows
>
> Will you build this in this folder, or somewhere else?

The user answers that the project will live in `D:\study-room`, which this session cannot reach.

> Move `plan.md`, `prompt.md`, and `AGENTS.md` into `D:\study-room`, directly inside it and not in a subfolder. Then open your coding tool in that folder and paste the contents of `prompt.md`. The first thing you should be able to try is today's list with a working tap.
>
> Three habits will help from there. If something looks wrong, tell it what you did, what you expected, and what you saw. Ask for one change at a time. When something works, ask it to save that state so you can come back to it.
