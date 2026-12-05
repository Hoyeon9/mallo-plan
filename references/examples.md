# Worked example: a tool with a screen

Read this when the request has visual output and you want to see how the pieces fit, from the first question to the closing guidance. It shows the shape and level of detail. Derive the actual wording, values, and checks from the user's own request and write them in the user's language. For a tool without a screen, see the [CSV example](handoff.md#worked-example-first-usable-csv-report).

**Request.** “I run a small study room. I want to tap each student's name on a tablet when they arrive and see who hasn't come today.”

## During the interview

Restate what you understood, then ask the next question with options the user can pick from. [Interview flow](interview.md#make-each-question-easy-to-answer)

> So you want a list for today where one tap marks a student as arrived.
>
> If you tap the wrong student, what should happen?
>
> 1. Tap again to undo (recommended)
> 2. Ask “Did this student arrive?” before every mark
> 3. No undo on the row, with a separate edit button
>
> Any other way works too. Just describe it.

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

## AGENTS.md excerpt

The rules that must hold in every session and the working habits live here, so the start message stays short. This is one screen, so there is no `TODO.md`.

```markdown
# Project instructions

Before editing, read [plan.md](plan.md). It is the source for scope and checks.
Change its scope or rules only after the user agrees. Update a check's status
when you have run it.

## Always

- Keep every attendance record on the tablet. Do not add a server, an outside
  script, or analytics.
- Use the fictional student names in plan.md for examples and checks.
- Use only the token values in the plan's "Look and feel" section. Define them
  as CSS variables before building the screen.

## How to work

- When the user reports a problem, ask what they did, what they expected, and
  what they saw. Reproduce it before changing code and say what caused it.
- Make one change at a time. Say what changed and how to check it.
- Save each working state with git and tell the user. If git is missing, ask
  before installing it. Without git, keep one copy of the last working state
  in `_last-working/`, replaced each time, and say how to restore it. Keep real
  data and secrets out of saves, and do not push unless the user asks. Never
  discard their work without asking.
- Report which checks actually ran. Do not report a planned check as done.
```

## Start message

The plan's opening summary ends with this, and the closing reply repeats it.

```text
Read AGENTS.md and plan.md, then build today's list from plan.md: tap a row to
mark the student arrived, tap again to undo, and show how many have not arrived.
When it works, tell me how to run it and which checks you actually ran.
```

## Closing

> I wrote two documents.
>
> - `mallo-plan/attendance-check/plan.md`: what we are building and how to check it
> - `mallo-plan/attendance-check/AGENTS.md`: the rules the coding agent follows every time
>
> Will you build this in this folder, or somewhere else?

The user answers that the project will live in `D:\study-room`, which this session cannot reach.

> Move `plan.md` and `AGENTS.md` into `D:\study-room`, directly inside it and not in a subfolder. Then open your coding tool in that folder and paste this:
>
> “Read AGENTS.md and plan.md, then build today's list from plan.md: tap a row to mark the student arrived, tap again to undo, and show how many have not arrived. When it works, tell me how to run it and which checks you actually ran.”
>
> The first thing you should be able to try is today's list with a working tap.
>
> Three habits will help from there. If something looks wrong, tell it what you did, what you expected, and what you saw. Ask for one change at a time. When something works, ask it to save that state so you can come back to it.
