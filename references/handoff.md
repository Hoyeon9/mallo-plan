# Starter plan and implementation prompt

Read this when the purpose, first usable workflow, and acceptance examples are understood. Write user-facing explanations and all generated project documents and prompts in the user's chosen language. Infer the language from the conversation if the user leaves it unspecified. Keep filenames, commands, code identifiers, and existing repository conventions.

## Default deliverables

1. **Starter plan.** Describe the goal, user, representative input and desired output, what the first version includes, how it runs, and how to recognize success. State any setup, cost, sharing, or data-handling consequence the user needs to know.
2. **Copy-ready implementation prompt.** Give a new agent enough context to implement and check the first useful step. Use the project plan as the source of truth. For a file-less handoff, include the required context inline.
3. **Short `AGENTS.md`.** Create it at the project root by default, even for small projects. Start with an instruction to read `plan.md` and `prompt.md` before editing, using links to the actual handoff files. Identify the plan as the source for scope and checks and the prompt as the starting instructions for the first milestone. In later sessions, use the prompt as context and follow the current task and project state. Keep enduring project rules here and link to details in the plan. A small tool can keep its specification and checklist in the plan.

If the project already has an `AGENTS.md` or equivalent, reuse it. Add a short pointer to the handoff where it fits, preserving current rules and conventions. Use the existing specification and tracker where they already serve that role.

## Where the documents go

| Situation | Write to |
| --- | --- |
| The user named a project location | That folder. If it already has a specification, docs folder, or agent instructions, follow its conventions |
| No location was named | One dedicated folder under the current working directory, `mallo-plan/<project-name>/`, holding every generated document. Use a short lowercase name with hyphens |
| The session cannot write files | The conversation itself. Give each document as a separate block with a suggested filename |
| A write is refused or fails | The conversation itself, in the same reply. Do not stop at the error, retry the same path, or pick another location on your own |

The deliverable is the content of the documents. A file is only how it is delivered. When the documents cannot be saved, give the full text of each one in the conversation as a separate block with its filename, say plainly that nothing was saved and why, and carry on with the rest of the handoff. In the closing step, tell the user to save each block under its filename directly inside the project folder instead of moving files.

Use `plan.md`, `prompt.md`, and `AGENTS.md` unless the project has its own conventions. The dedicated folder is only a holding place until the project location is known. The documents themselves move to the project, and the folder does not. Write every path inside the documents and the prompt as it will read once the documents sit at the top level of the project folder, so `plan.md` and not `mallo-plan/<project-name>/plan.md`. Leave files outside that folder untouched unless the user named the project location.

## Starter plan outline

| Section | What to record |
| --- | --- |
| Goal and first use | Who starts the task, why, and what they should see at the end |
| Scope and behavior | Representative input and output, key rules, failure behavior, out-of-scope work |
| Environment and decisions | Where it runs, what the user must set up, internal choices that implementation depends on |
| Look and feel, when there is visual output | Audience and first task, the design brief, the token list for color, type, spacing, radius, and elevation, required states, and the visual review. See [visual design](visual-design.md) |
| Work and proof | First end-to-end step, dependent work, success and meaningful failure checks |
| Data and open decisions | Data flow, applicable safeguards, who can see or send what, unresolved choices and the work they block |

A requirement ID is useful when one requirement has several implementation or verification tasks. In a one-page plan, a clear link from the expected behavior to the check is enough. Separate confirmed facts, defaults, assumptions, and unresolved items. Record expected verification as planned until evidence exists.

## Size the plan

The user reads the plan before anyone builds from it, so every extra line costs them attention.

| Work | Plan length | Checks |
| --- | --- | --- |
| One screen, one file flow, or one script | About one page, roughly 40 to 60 lines | 3 to 6 |
| Several screens or steps, shared data, login, or public access | Two to three pages | One or two for each requirement that carries risk |
| An existing or larger project | Only what is new, added to its own specification and tracker | As that project tracks them |

Open the plan with a summary for the user in five to eight plain lines: what is being built, the first result, what is left out, what the user has to do, and anything pending. Put the detail for the coding agent below it.

Give something its own line only when it is one of these:

- A decision that changes what gets built
- A rule the user stated
- An exception where a wrong result would cause loss, exposure, or a misleading output
- Something the user has to do or decide

Leave out behavior that any competent implementation would have anyway. Combine minor defaults into one sentence. Give a later phase one line until it starts.

The prompt points to the plan and does not repeat it. It carries the first task, the few checks that matter most, the safety instructions for steps the user will take, and the working habits. Repeat plan content in the prompt only for a handoff without files.

## Implementation prompt structure

Localize this structure. Fill it with concrete project facts, keep the safeguards that apply to the workflow, and remove placeholders before giving it to the user.

```text
Build the first usable workflow described in the project plan: <goal and scope>.
Read <project agent instructions> and <project-local plan> before editing.
Start with <first end-to-end task>. Preserve <existing constraints and data boundaries>.
Use synthetic samples unless real-data use is confirmed. Keep secrets in the supported
configuration mechanism. Leave <unresolved feature> disabled until <decision or check>.
Before guiding a user through <applicable sensitive step>, explain the safe place or
scope, the risky option to avoid, and how to verify the step without exposing data.
Confirm <normal expected result> and <important failure or permission case>.
Report how to run it, what you actually verified, and anything still pending.
When the user reports a problem, ask what they did, what they expected, and what
they saw, and reproduce it before changing code. Make one change at a time and
save each working state with version control.
```

For visual output, add the design brief and token values to the prompt or point to them in the plan. Tell the agent to define the tokens before building screens, reuse them instead of one-off values, and review one finished screen against them.

Never label proposed commands as tested commands. Include requirements for permissions, private data, source files, and external transfer where they apply. Keep any needed persistent rule in the generated project or inline so a later agent can work without the original chat or installed skill. Mention architecture terms in implementation instructions only when they directly constrain the work. Explain user-facing effects in ordinary language.

## Safety instructions carried by the prompt

Put an explicit instruction in the generated prompt for each sensitive step the user is expected to perform, such as adding a secret, uploading real data, granting access, or deploying publicly. Tie the instruction to the action. Tell the next agent to give a brief warning **before** the setup steps, in the user's language, and to provide a concrete safe alternative and a check. For steps repeated after the first session, also put the rule in the project instructions and have the prompt point to it. Embed the key instruction in the prompt so the receiving agent can act on it even without the source skill.

Example instruction to include for a private API key:

> Before telling the user how to register the API key, explain that the key belongs in the deployment provider's verified private, server-side secret setting for the intended environment. Tell them to avoid public or browser-exposed settings and to keep the value out of chat, screenshots, source files, and the repository. Give the platform-specific steps after checking the official instructions. Verify the setup without requesting or displaying the value. If the private setting cannot be verified, keep the integration disabled and explain what needs to be checked.

Use a short instruction tailored to the next step. If the user says a key was placed in public settings, follow the [secret exposure guidance](security.md#4-safety-guidance-when-the-user-takes-action) before retrying setup.

## After the first result

The user keeps working with the coding agent after the first prompt, and the first result is often not quite right. Give the user these three habits in plain language at the end of the handoff. Put the matching instruction in the prompt, and in the project rules when the project has them, so the receiving agent supports each habit without this skill.

| Habit | What to tell the user | What the prompt tells the agent |
| --- | --- | --- |
| Report a wrong result clearly | Say what you did, what you expected, and what happened instead. Paste the message or result as it appeared, after removing passwords, keys, and real personal details | When a report is vague, ask for those three things. Reproduce the problem before changing code, and say what caused it |
| One change at a time | Ask for one fix or addition, check it, and then ask for the next | Keep each change small. Say what changed and how to check it. Leave unrequested changes out |
| Save each working state | When something works, ask the agent to save that state so you can return to it | Use version control and save each working state with a plain description. Set it up if the project has none and tell the user. Before a larger change, say how to get back, and never discard the user's work without asking |

Use everyday words with the user, such as “save this state,” and keep the version control commands in the prompt and rules.

## Worked example: first usable CSV report

**Confirmed request.** “On one PC, select rows whose Status is exactly Pending, keep all columns, and save a separate CSV. If Status is missing, tell me.”

**Starter plan excerpt.** Select an input file, validate its header, filter matching rows, and save a new CSV. The original stays untouched. A valid file with no matches produces a header-only result. A file without Status produces an error naming the missing column and creates no output. The first milestone is completing that flow from the normal entry point using fictional records. The header-only behavior is an explicit default unless the user confirmed it.

**Copy-ready prompt excerpt.**

```text
Implement the local CSV flow in the project plan. Validate that the header
contains Status before writing. Keep rows whose Status is exactly Pending
and preserve every input column. Save a separate result and preserve the
original. Use fictional CSV examples.

Verify a file containing one Pending row and one Done row. The result
should contain only the Pending row and the original columns. Verify
a file with no Pending rows produces a header-only result. Verify a file
missing Status reports the missing column and creates no result. Report
how to run it and which checks actually ran.
```

For a larger handoff, link each affected requirement to a task and a check. For example, `REQ-04: Only authorized team members can export a report` links to the export permission task and its own-team allowed and cross-team denied checks. Use `AGENTS.md` as the route to durable rules and keep verification evidence next to the relevant task. [Addy Osmani's task breakdown](https://github.com/addyosmani/agent-skills/blob/main/skills/planning-and-task-breakdown/SKILL.md) · [Superpowers planning](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md) · [OpenAI's repository guidance](https://openai.com/index/harness-engineering/)

For a request with a screen, the [screen example](examples.md) shows the confirmation summary, the look-and-feel tokens in the plan, the prompt, `AGENTS.md`, and the closing guidance together.

## Closing question and next step

Once the documents exist, list each one with its path and a one-line purpose. Then ask one question in plain language: will the project be built in this folder, or somewhere else? Skip the question when the user already named the location, and go straight to the matching guidance.

| Answer | Next step to give |
| --- | --- |
| Here, in this location | Move the generated documents out of the holding folder to the top level of this location and report the new paths. Tell the user they can continue here by pasting the prompt, and name the file to open first. If they also asked for implementation, continue from the prompt |
| A new location elsewhere | Only the generated documents move. When the session can reach the destination, offer to move them to its top level and report the new paths. Otherwise list the files by name and tell the user to move just those files into the project folder, directly inside it and not in a subfolder, then start the coding session there. Say that the paths in the prompt already assume that placement, so nothing needs editing |
| An existing project elsewhere | Fit the plan and prompt into the project's existing specification and task tracker. Update document links to match the destination and tell the receiving agent to follow the project's conventions |
| Not decided yet | Leave the documents in the holding folder, repeat their location, and explain that only those files need to be moved into the project later |

Move files only into a destination the user stated, and never overwrite an existing file there without asking. If the destination has agent instructions, add the relevant handoff links and rules there instead of moving the draft `AGENTS.md` over them. If the destination is an existing project you cannot inspect, tell the user to reuse any instructions they already have and use the draft `AGENTS.md` only if they have none. After moving every document, remove the holding folder if it is empty. Report the final paths and what to paste or open first.

## Final handoff check

- The user knows where each document is and what to do next for the location they chose.
- Paths inside the documents and the prompt resolve once the documents sit at the top level of the project folder.
- The user has the three habits for after the first result, and the prompt carries the matching instructions.
- The user can identify what to paste into their coding tool and what the first result should look like.
- The project's `AGENTS.md` or equivalent tells the coding agent to read the plan and prompt before editing and links to the actual files.
- Any unresolved permission, external transfer, or release check is attached to the affected task.
- For any applicable sensitive step, the prompt tells a fresh agent what to warn the user about before the action, what safe option to give, and how to verify it without asking for sensitive values.
- The plan and prompt use the same language and agree on scope, choices, and verification status.
- The user has the full text of every document, as saved files or in the conversation.
- The plan fits the length for its size of work and opens with the summary for the user.
