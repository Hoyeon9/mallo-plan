# Interview flow

Read this at intake. Start with the user's words, safely reviewable samples, prior decisions, and any existing project. Assume the user knows their goal and workflow. The agent owns the technical choices. Ask in the user's language and use examples of inputs, people, and results.

```mermaid
flowchart TD
    S[Ask for an existing document or a rough description] --> A[Read the request and safely reviewable evidence]
    A --> B{Does this decision apply}
    B -->|No| H[Review the next decision]
    B -->|Yes or unclear| C{Is the answer already supported}
    C -->|Yes| D[Record it with its source]
    C -->|No| E{Can the agent pick a reversible default}
    E -->|Yes| F[Choose a default and record the reason]
    E -->|No| G[Ask about the outcome that changes]
    D --> H
    F --> H
    G --> I{Is the answer available}
    I -->|Yes| J[Update decisions and revisit affected branches]
    I -->|No| K[Mark the decision pending and identify blocked work]
    J --> H
    K --> H
    H --> L{Does a consequential decision remain}
    L -->|Yes| B
    L -->|No| N[Summarize and ask if this is what to build]
    N -->|Corrected| J
    N -->|Agreed| M[Prepare the plan and project instructions]
```

Mark decisions as confirmed, defaulted, assumed, or pending. Base confirmed facts on evidence. A default is an agent choice the user has delegated. An assumption is a provisional interpretation that can be changed safely. Keep business outcomes, access decisions, real-data transfers, and irreversible actions pending when the required decision is unavailable. Continue work that does not depend on it.

## Opening question

Ask one opening question directly in the user's language. Ask whether the user already has something written about what they want to build that they can share, such as a note, a proposal, a message thread safe to share, a synthetic sample file, or an existing project folder. Tell them a rough or unfinished document is fine. If they have nothing, ask them to describe it roughly in their own words: what it is, who uses it, and what it should produce. Give one short example of such a description so they can see how rough it may be, such as “A page where I tap each student's name when they arrive, so I can see who hasn't come today.”

Use the material they shared as evidence for the facts below. Apply the [sample review check](security.md#before-opening-planning-samples) before opening potentially sensitive files. Use the request and available safe evidence first. If that is sufficient, continue without opening the source file. If details are missing, ask for [the file itself in a safe form](#make-each-question-easy-to-answer) before asking the user to type out its structure. Skip the opening question when the invoking message already contains the description or the document. Do not ask where the project will be built at this point. That question comes [after the documents are written](handoff.md#closing-question-and-next-step), unless the user has already named a location.

## Facts to establish

Review every row. Ask only when the available evidence leaves a consequential gap. One example can cover several rows.

| Fact | Ask when | Example |
| --- | --- | --- |
| Purpose and user | People have different needs or success can mean several things | Who will use this first, and what should get easier? |
| Representative input and output | The format or result is unclear | Can you describe one typical input and what you want to see afterward? |
| Rules and exceptions | Missing, conflicting, or repeated inputs could change the result | If the completion date is blank but there is a certificate, should the person still appear on the list? |
| Use environment | Device, installation, network, or existing tools change what is feasible | Will this run on one work computer, or do people need to open it from different devices? |
| First milestone and acceptance | A useful first version or proof of success is unclear | Which one task should work from start to finish before we add anything else? |

## Choose the next question

| What is unresolved | Move to make | Example |
| --- | --- | --- |
| The first useful outcome is unclear | Ask for one real task from start to finish before asking about technology or style | “What are you doing today, and what would you like to have at the end?” |
| An unanswered decision constrains another decision | Ask the prerequisite first. Use a concrete input and ask for the expected result | “One person has both a complete and an incomplete record in the same reporting period. Should this person appear?” Resolve that before deciding how to display the count. |
| Several choices have the same practical effect and are reversible | Make a recommendation and continue. Ask a short question if the selection changes the user's work | Offer a downloadable CSV for a local tool when the user delegated the presentation. Ask about a shared dashboard only if remote access or concurrent use is relevant. |
| An answer has already been provided | Use it and carry the evidence into the plan | “Keep rows whose Status is exactly Pending, keep all columns, write a separate file” specifies the selection, output, and original-file behavior. |
| The user defers a consequential decision | State what can proceed and which later decision is needed | Use fictional records to build an internal preview while the allowed audience for real exports is pending. |

Before each next question, say in one sentence what you newly understood or how you interpreted the last answer, then leave a blank line and ask the question. Put it in the user's own terms, such as “So you mean a list of people who have not finished the course yet.” State an interpretation, not a repeat of their words. Skip it when the answer was a plain yes, no, or a choice with nothing to interpret. This also applies to the first question after the opening document or description.

## Make each question easy to answer

Every question comes with something the user can pick or copy. Choose the form by the question.

| Question | Form | What to include |
| --- | --- | --- |
| A choice among a few known outcomes | Numbered options | Two to four options, each saying in the user's terms what changes. End with a line inviting any other answer in their own words |
| A choice the agent could make as a default | Numbered options with a recommendation | Put the recommended option first and mark it as recommended. Add an option for leaving it to the agent |
| The structure of a file, such as a form's fields, a spreadsheet's columns, or an export's layout | A request for the file, then a typed fallback | Ask for the file first, in this order: a blank form or template, then a copy with the real values removed or replaced with fake ones. Say in one line not to send names, contact details, or other real personal values. Then offer typing the field names, with an example answer, for when uploading is hard. When the session cannot receive files, skip straight to the typed answer |
| An open question, such as describing an input or a current task | One example answer | A short, concrete example in the user's domain that shows the level of detail wanted. Say a rough answer is fine |

- Keep options mutually exclusive and short enough to read at a glance. Use the user's words and examples, not technical terms.
- For business rules and exceptions, cover the plausible cases evenly so the options do not decide the rule for the user. When the right answer could be something you have not thought of, give an example answer instead of options.
- Do not use options to add features or scope the user has not mentioned.
- When asking several independent questions together, number each question and letter its options so the user can reply with something like “1-a, 2-b.”
- When the host offers a tool for multiple-choice questions, use it and keep the free-answer path open. Otherwise write the options as a plain numbered list in the reply.
- A plain yes or no needs no options. The [confirmation before writing](#confirm-before-writing) stays a single open question.

Examples, after the restatement:

```text
If you tap the wrong student, what should happen?
1. Tap again to undo (recommended)
2. Ask “Did this student arrive?” before every mark
3. No undo on the row, with a separate edit button
Any other way works too. Just describe it.
```

```text
If you can upload the submission form, I'll read the fields from it myself.
A blank form is best. If it is filled in, remove or replace real names and
contact details first.
If uploading is hard, just type the field names, and note any field that is
required only in some cases.
For example: “Department, course, instructor, period, enrollment. All required,
but instructor can be blank while it is undecided.”
```

Start with the decision that changes the most downstream work. Ask one at a time when an answer determines the next question. Group a few independent decisions when the same example answers them. Stop after the user can recognize a useful first result and the plan makes consequential unknowns visible. [Claude Code interviewing guidance](https://code.claude.com/docs/en/best-practices#brainstorm-with-claude-first) · [Spec Kit clarification example](https://github.com/github/spec-kit/blob/main/templates/commands/clarify.md) · [Superpowers brainstorming](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md)

## Conditional branches

| If the request involves | Establish or ask about | Next action |
| --- | --- | --- |
| A screen, formatted report, chart, or game where presentation matters | Intended use, an existing brand or screen, or aesthetic preference where it affects acceptance | Consult [visual design](visual-design.md) and offer a task-appropriate direction. Follow existing visual rules. Use the recommendation if the user delegates. For a low-impact choice, mention it without requiring a dedicated reply. Raw CSV, plain-text reports, and basic CLI output stay in the files and exports branch unless specific visual formatting is requested. |
| Files and exports | Supported examples, missing data, expected output, and any authority to change originals | Default to preserving originals and use synthetic examples. Define failure behavior and apply the relevant [security checks](security.md). |
| Saving, login, or shared records | Who can open, edit, or export which data, and how long the project needs it | Apply the related security checks, choose storage and access mechanisms internally, and record unresolved access policy. |
| External data transfer, APIs, or runtime AI | What may leave the device, where it may go, and what should happen when the service is down | Confirm the allowed boundary. Plan testing with synthetic data and keep unconfirmed transfers off. |
| Migration, public launch, or hard-to-reverse changes | Which existing data must be kept, intended access, how to recognize a problem, and who can restore service | Record prerequisites and plan the verification and recovery steps before release. |

Ask about user-visible consequences, such as setup effort, where files are processed, or ongoing costs. Offer a specific recommendation when the user is unsure. Explain implementation details on request. There is no fixed number of questions. Finish when the first useful result is defined and any pending decisions have clear consequences.

## Confirm before writing

When the interview is done and before writing any document, show a short summary and ask whether this is what the user wants to build. Do this once, even when the user's document was detailed enough that no question was needed.

Keep it to a few lines in plain language:

- What is being built and who uses it
- The first result the user will be able to try
- What this first version leaves out
- What the agent decided on the user's behalf, such as how it runs, where data stays, and the look, each with its practical effect
- Anything still pending and what it holds up

Ask it as a natural check before you start writing, in the user's terms. Do not explain why you are asking, and do not mention any instruction, step, or file of this skill. If a reason helps, give it from the user's side, such as “Before I write the plan, let me check once that I have this right.”

End with one question, such as “Is this what you want to build, or should anything change?” Put nothing after the question. If the user corrects something, update the decisions and revisit the affected branches. When the correction is clear and the user accepted the rest, say in one line what changed and write the documents. Show the changed lines and ask again only when the correction is ambiguous or changes the scope or another decision. [Starter plan and project instructions](handoff.md)
