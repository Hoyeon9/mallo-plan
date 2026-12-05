# Starter plan and project instructions

Read this when the purpose, first usable workflow, and acceptance examples are understood. Write user-facing explanations and all generated project documents in the user's chosen language. Infer the language from the conversation if the user leaves it unspecified. Keep filenames, commands, code identifiers, and existing repository conventions.

## Default deliverables

1. **Starter plan, `plan.md`.** Describe the goal, user, representative input and desired output, what the first version includes, how it runs, and how to recognize success. State any setup, cost, sharing, or data-handling consequence the user needs to know. This is what the user agreed to. It is the source of truth for scope and checks.
2. **Short `AGENTS.md`.** Create it at the project root by default, even for small projects. It holds what the coding agent must follow in every session: the instruction to read the plan before editing, the rules that must always hold, the warnings for sensitive steps, and the working habits. See [what goes in it](#project-instructions-in-agentsmd).
3. **Start message.** Two or three lines the user pastes into their coding tool to begin. Put it in the plan's opening summary and repeat it in the closing reply. It is not a separate file. See [the start message](#start-message).
4. **`TODO.md`, only when the work needs it.** A task list for work with more than one milestone. A small tool keeps its checklist in the plan. See [when to add it](#task-list-in-todomd).

Each fact lives in one document. The plan says what to build and how to check it. `AGENTS.md` says how to work and what never to break. `TODO.md` says where the work stands. Link between them instead of repeating.

If the project already has an `AGENTS.md` or equivalent, reuse it. Add the pointer to the plan and the rules that must always hold where they fit, preserving current rules and conventions. Use the existing specification and tracker where they already serve that role.

## Where the documents go

| Situation | Write to |
| --- | --- |
| The user named a project location | That folder. If it already has a specification, docs folder, or agent instructions, follow its conventions |
| No location was named | One dedicated folder under the current working directory, `mallo-plan/<project-name>/`, holding every generated document. Use a short lowercase name with hyphens |
| The session cannot write files | The conversation itself. Give each document as a separate block with a suggested filename |
| A write is refused or fails | The conversation itself, in the same reply. Do not stop at the error, retry the same path, or pick another location on your own |

The deliverable is the content of the documents. A file is only how it is delivered. When the documents cannot be saved, give the full text of each one in the conversation as a separate block with its filename, say plainly that nothing was saved and why, and carry on with the rest of the handoff. In the closing step, tell the user to save each block under its filename directly inside the project folder instead of moving files.

Use `plan.md`, `AGENTS.md`, and `TODO.md` unless the project has its own conventions. The dedicated folder is only a holding place until the project location is known. The documents themselves move to the project, and the folder does not. Write every path inside the documents and the start message as it will read once the documents sit at the top level of the project folder, so `plan.md` and not `mallo-plan/<project-name>/plan.md`. Leave files outside that folder untouched unless the user named the project location.

## Starter plan outline

| Section | What to record |
| --- | --- |
| Goal and first use | Who starts the task, why, and what they should see at the end |
| Scope and behavior | Representative input and output, key rules, failure behavior, out-of-scope work |
| Environment and decisions | Where it runs, what the user must set up, internal choices that implementation depends on, and for a new project a short [layout tree](architecture.md#project-layout) |
| Look and feel, when there is visual output | Audience and first task, the design brief, the token list for color, type, spacing, radius, and elevation, required states, and the visual review. See [visual design](visual-design.md) |
| Work and proof | First end-to-end step, dependent work, success and meaningful failure checks |
| Data and open decisions | Data flow, applicable safeguards, who can see or send what, unresolved choices and the work they block |

A requirement ID is useful when one requirement has several implementation or verification tasks. In a one-page plan, a clear link from the expected behavior to the check is enough. Separate confirmed facts, defaults, assumptions, and unresolved items. Record expected verification as planned until evidence exists.

For visual output, the plan carries the design brief and token values. Tell the agent in the look-and-feel section to define the tokens before building screens, reuse them instead of one-off values, and review one finished screen against them.

## Size the plan

The user reads the plan before anyone builds from it, so every extra line costs them attention.

| Work | Plan length | Checks | Task list |
| --- | --- | --- | --- |
| One screen, one file flow, or one script | About one page, roughly 40 to 60 lines | 3 to 6 | In the plan |
| Several screens or steps, shared data, login, or public access | Two to three pages | One or two for each requirement that carries risk | `TODO.md` |
| An existing or larger project | Only what is new, added to its own specification and tracker | As that project tracks them | The project's own tracker |

Open the plan with a summary for the user in five to eight plain lines: what is being built, the first result, what is left out, what the user has to do, and anything pending. End the summary with the [start message](#start-message). Put the detail for the coding agent below it.

Give something its own line only when it is one of these:

- A decision that changes what gets built
- A rule the user stated
- An exception where a wrong result would cause loss, exposure, or a misleading output
- Something the user has to do or decide

Leave out behavior that any competent implementation would have anyway. Combine minor defaults into one sentence. Give a later phase one line until it starts.

## Project instructions in `AGENTS.md`

The coding agent reads this file in every session, so each line has to earn its place. Keep it to about 15 to 30 lines. Use these parts and leave out one that has nothing to say.

| Part | What to write |
| --- | --- |
| Where to start | Read `plan.md` before editing, with a link to the actual file. Name it as the source for scope and checks. When there is a `TODO.md`, say it shows the current step. Say that the scope and rules in the plan change only after the user agrees, while check and task status may be updated as work is verified |
| Always | The rules that must hold in every session. Three to seven lines |
| Before a sensitive step | One instruction for each sensitive step this project has. See [safety instructions](#safety-instructions-carried-by-the-project-instructions) |
| How to work | The three habits for [after the first result](#after-the-first-result), and reporting only checks that actually ran |

A rule belongs under Always only when it is one of these:

- A condition the user stated as absolute, such as “nothing leaves this PC”
- A boundary where breaking it causes loss, exposure, or a misleading result, such as changing the original file, using real personal data in examples, or adding an outside service
- A choice the rest of the project depends on and that a later session could undo without noticing, such as “one file, no install” or “the rules file has no screen or file access”

State each rule as something the agent does or never does, in one line, and add the reason when it is not obvious. Business rules that decide the output, such as which rows are kept, stay in the plan. So do defaults that are safe to change. If nothing qualifies beyond synthetic samples and protecting the user's work, write those two and stop.

Never label proposed commands as tested commands. Mention architecture terms only when they directly constrain the work. Keep every needed rule in the generated project so a later agent can work without the original chat or installed skill.

## Task list in `TODO.md`

Add it when at least one of these is true:

- The work has more than one milestone, or will clearly take more than one session
- A pending decision blocks part of the work while the rest can proceed
- Several requirements each need their own task and check

Skip it for a one-page plan. There the plan's checks are the task list, and the agent updates their status in place.

| Part | What to write |
| --- | --- |
| Milestones | In order, one line each with a checkbox. Mark the first one as current. Break only the current milestone into tasks, and leave later ones as one line until they start |
| Checks | For each task, the plan check or requirement ID that proves it. When a check has run, record what was run and what was seen next to the task |
| Waiting on the user | Each pending decision and the tasks it blocks |

Tell the agent in `AGENTS.md` to read `TODO.md` at the start of a session, work on the current step, and update the file when a step is verified. Keep scope out of this file. If a task needs something the plan does not cover, the agent asks the user and the plan changes first.

## Start message

The start message is the only thing the user has to paste. Keep it to two or three lines in the user's language. It names the files to read and the first step, and asks for a report. It does not repeat rules, checks, or scope.

```text
Read AGENTS.md and plan.md, then build <the first end-to-end step> from plan.md.
When it works, tell me how to run it and which checks you actually ran.
```

Name the files explicitly, because some coding tools do not read `AGENTS.md` on their own. Add `TODO.md` when it exists. Put the message at the end of the plan's opening summary under a plain label such as “To start,” and give it again in the closing reply.

## When the coding tool has no project files

Some users build in a chat tool with no folder to hold the documents. Give one self-contained prompt in the conversation instead, and say that it replaces the files. Localize this structure, fill it with concrete project facts, keep the safeguards that apply, and remove placeholders.

```text
Build <goal and scope>. Start with <first end-to-end task>.
<Key rules, expected results, and what is out of scope>
Always: <the rules that must hold>. Use synthetic samples unless real-data use
is confirmed. Leave <unresolved feature> disabled until <decision or check>.
Before guiding me through <applicable sensitive step>, explain the safe place or
scope, the risky option to avoid, and how to verify the step without exposing data.
Confirm <normal expected result> and <important failure or permission case>.
Report how to run it, what you actually verified, and anything still pending.
When I report a problem, ask what I did, what I expected, and what I saw, and
reproduce it before changing code. Make one change at a time.
```

## Safety instructions carried by the project instructions

Put an explicit instruction in `AGENTS.md` for each sensitive step the user is expected to perform, such as adding a secret, uploading real data, granting access, or deploying publicly. These steps often come up sessions after the first one, so the instruction has to be where the agent reads it every time. Tie the instruction to the action. Tell the agent to give a brief warning **before** the setup steps, in the user's language, and to provide a concrete safe alternative and a check. Write the instruction in full so the receiving agent can act on it without the source skill.

Example instruction to include for a private API key:

> Before telling the user how to register the API key, explain that the key belongs in the deployment provider's verified private, server-side secret setting for the intended environment. Tell them to avoid public or browser-exposed settings and to keep the value out of chat, screenshots, source files, and the repository. Give the platform-specific steps after checking the official instructions. Verify the setup without requesting or displaying the value. If the private setting cannot be verified, keep the integration disabled and explain what needs to be checked.

Use a short instruction tailored to the step. If the user says a key was placed in public settings, follow the [secret exposure guidance](security.md#4-safety-guidance-when-the-user-takes-action) before retrying setup.

## After the first result

The user keeps working with the coding agent after the first session, and the first result is often not quite right. Give the user these three habits in plain language at the end of the handoff. Put the matching instruction in `AGENTS.md` so the receiving agent supports each habit in every session without this skill.

| Habit | What to tell the user | What `AGENTS.md` tells the agent |
| --- | --- | --- |
| Report a wrong result clearly | Say what you did, what you expected, and what happened instead. Paste the message or result as it appeared, after removing passwords, keys, and real personal details | When a report is vague, ask for those three things. Reproduce the problem before changing code, and say what caused it |
| One change at a time | Ask for one fix or addition, check it, and then ask for the next | Keep each change small. Say what changed and how to check it. Leave unrequested changes out |
| Save each working state | When something works, ask the agent to save that state so you can return to it | Save each working state as described in [saving working states](#saving-working-states). Before a larger change, say how to get back, and never discard the user's work without asking |

Use everyday words with the user, such as “save this state,” and keep the version control commands in `AGENTS.md`.

### Saving working states

The user's computer may not have git, and some coding tools only offer their own undo, which may be off by default or work only inside that tool. Put these rules in `AGENTS.md` so the agent handles each case:

- **Check first.** At the start, check whether git is available and whether the project already has a repository. Use an existing repository as it is.
- **Ask before installing.** If git is missing, explain in one line what it does for the user, such as “it lets us return to any version that worked,” and ask before installing it. Do not install it without a yes.
- **Without git.** When the user declines or installation is not possible, keep one copy of the last working state in a single backup folder inside the project, such as `_last-working/`, and replace it each time something works. Do not keep a series of backups. Leave out the backup folder itself, real data, generated results, and libraries that can be downloaded again. Never edit files in the backup. Tell the user where it is and how to restore it. If returning to older states becomes a need, suggest git again. A coding tool's own undo can be used as well, but not instead of this.
- **What a save contains.** Save only the changes that belong to the working state, with a plain description. Keep real data, secrets, and generated results out of the repository and backups, and add them to `.gitignore` when git is used.
- **Stay local.** Do not connect a remote repository or push unless the user asks.

## Worked example: first usable CSV report

**Confirmed request.** “On one PC, select rows whose Status is exactly Pending, keep all columns, and save a separate CSV. If Status is missing, tell me.”

**Starter plan excerpt.** Select an input file, validate its header, filter matching rows, and save a new CSV. The original stays untouched. A valid file with no matches produces a header-only result. A file without Status produces an error naming the missing column and creates no output. The first milestone is completing that flow from the normal entry point using fictional records. The header-only behavior is an explicit default unless the user confirmed it.

The plan's checks, all marked as planned: a file with one Pending row and one Done row gives only the Pending row with the original columns. A file with no Pending rows gives a header-only result. A file missing Status reports the missing column and creates no result.

**`AGENTS.md` excerpt.**

```markdown
Before editing, read [plan.md](plan.md). It is the source for scope and checks.
Change its scope or rules only after the user agrees. Update a check's status
when you have run it.

## Always

- Never modify or overwrite the input file. Write results to a separate file.
- Use fictional CSV examples in tests and samples. Do not ask the user to
  paste real rows.
- Everything runs on this PC. Do not add a network call or outside service.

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

**Start message.**

```text
Read AGENTS.md and plan.md, then build the CSV filter flow in plan.md from
choosing a file to saving the result. When it works, tell me how to run it and
which checks you actually ran.
```

This tool is one file flow, so it has no `TODO.md`. For a larger handoff, link each affected requirement to a task and a check in `TODO.md`. For example, `REQ-04: Only authorized team members can export a report` links to the export permission task and its own-team allowed and cross-team denied checks. Keep verification evidence next to the relevant task. [Addy Osmani's task breakdown](https://github.com/addyosmani/agent-skills/blob/main/skills/planning-and-task-breakdown/SKILL.md) · [Superpowers planning](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md) · [OpenAI's repository guidance](https://openai.com/index/harness-engineering/)

For a request with a screen, the [screen example](examples.md) shows the confirmation summary, the look-and-feel tokens in the plan, `AGENTS.md`, the start message, and the closing guidance together.

## Closing question and next step

Once the documents exist, list each one with its path and a one-line purpose. Then ask one question in plain language: will the project be built in this folder, or somewhere else? Skip the question when the user already named the location, and go straight to the matching guidance.

| Answer | Next step to give |
| --- | --- |
| Here, in this location | Move the generated documents out of the holding folder to the top level of this location and report the new paths. Tell the user they can continue here by pasting the start message. If they also asked for implementation, continue from the plan's first step |
| A new location elsewhere | Only the generated documents move. When the session can reach the destination, offer to move them to its top level and report the new paths. Otherwise list the files by name and tell the user to move just those files into the project folder, directly inside it and not in a subfolder, then start the coding session there. Say that the paths in the documents already assume that placement, so nothing needs editing |
| An existing project elsewhere | Fit the plan into the project's existing specification and task tracker. Update document links to match the destination and tell the receiving agent to follow the project's conventions |
| Not decided yet | Leave the documents in the holding folder, repeat their location, and explain that only those files need to be moved into the project later |

Move files only into a destination the user stated, and never overwrite an existing file there without asking. If the destination has agent instructions, add the pointer to the plan and the rules that must always hold there instead of moving the draft `AGENTS.md` over them. If the destination is an existing project you cannot inspect, tell the user to reuse any instructions they already have and use the draft `AGENTS.md` only if they have none. After moving every document, remove the holding folder if it is empty. Report the final paths and give the start message.

## Final handoff check

- The user knows where each document is and what to do next for the location they chose.
- Paths inside the documents and the start message resolve once the documents sit at the top level of the project folder.
- The user has the start message, in the plan's summary and in the closing reply, and knows what the first result should look like.
- The project's `AGENTS.md` or equivalent tells the coding agent to read the plan before editing, links to the actual file, and lists the rules that must always hold.
- The user has the three habits for after the first result, and `AGENTS.md` carries the matching instructions.
- For any applicable sensitive step, `AGENTS.md` tells a fresh agent what to warn the user about before the action, what safe option to give, and how to verify it without asking for sensitive values.
- Work with more than one milestone has a `TODO.md` with the current step marked. A one-page plan has none.
- Any unresolved permission, external transfer, or release check is attached to the affected task.
- No rule, check, or scope item is written out in two documents. The documents use the same language and agree on scope, choices, and verification status.
- The user has the full text of every document, as saved files or in the conversation.
- The plan fits the length for its size of work and opens with the summary for the user.
