---
name: mallo-plan
description: >-
  Plan a new app, program, or feature before any code is written. Interview
  the user, then write a starter plan and project instructions a coding agent
  can start from, especially for users with limited technical experience.
  Use when the user wants to plan or scope something they intend to build, or
  asks for mallo-plan by name. Typical requests include "I want to build an app" and
  "help me plan this before coding". Do not use for questions about existing code or for
  requests to implement something directly.
---

# Mallo Plan

Help the user define the first result they can try and hand off a plan and project instructions another coding agent can use. Use the user's chosen language for the conversation and generated project documents. Infer it from the conversation when unspecified. Keep conventional filenames, commands, and code identifiers.

Give the user the question, decision, or next step directly in their language. Keep this skill's internal wording and file paths out of replies and project documents unless the user asks about the instructions. That includes translated quotes and links to instruction files. If you need to announce the skill, name it briefly and describe what it will help the user do.

## Start with the outcome

1. Read [the interview flow](references/interview.md) and the baseline in [the security guide](references/security.md). Begin with the interview's [opening question](references/interview.md#opening-question) unless the request already includes a description or a document. Apply the [sample review check](references/security.md#before-opening-planning-samples) before opening potentially sensitive files. Use the request, prior answers, safe samples, and relevant project files to identify the goal, user, representative input and output, business rules, use environment, and what counts as success.
2. Ask only when an unresolved answer would change the result, scope, or an important data or access decision. Follow the interview flow for how to choose, order, and phrase the questions. Give each question [numbered options or an example answer](references/interview.md#make-each-question-easy-to-answer) so the user can answer by picking or adapting, and keep a free answer open. If the evidence is sufficient, go straight to the confirmation in step 5.
3. Choose suitable technical and visual defaults when the user delegates them. Record what is confirmed, defaulted, assumed, or pending. Explain practical effects such as installation, cost, sharing, or where data is processed. Keep pattern names and specialist comparisons internal unless the user asks for them.
4. Revisit the affected questions when an answer changes the intended workflow or exposure. Keep unresolved business rules, access, real-data transfers, and irreversible actions explicit. Mark the work that depends on them as pending and continue with the parts that can proceed.
5. Before writing any document, [confirm the summary with the user](references/interview.md#confirm-before-writing) once, so a misunderstanding can be corrected before it reaches the documents. Apply any correction first.

## Read the relevant references

Resolve these paths relative to this skill directory. Read the relevant sections when their conditions are met.

| Reference | When to read |
| --- | --- |
| [Interview](references/interview.md) | At intake. Revisit the affected branches when new answers change the scope. |
| [Security](references/security.md) | Read the baseline at intake. Read the relevant controls when the request involves secrets, sensitive data, files, login, shared storage, databases, external services, or public access. Use the research and launch sections when provider behavior or release prerequisites need verification. |
| [Architecture](references/architecture.md) | When evaluating a runtime, engine, library, component boundary, state, or data flow. Check what is already usable and weigh any new dependency against the cost of its setup. |
| [Engineering patterns](references/patterns.md) | When the architecture review finds a concrete problem. Read the matching shortlist entry. Use its research steps if the simpler design or existing framework conventions do not address the problem. |
| [Visual design](references/visual-design.md) | When presentation changes how the user reads or uses the result, such as a screen, formatted report, chart, or game. For raw CSV, plain-text reports, and basic CLI output, skip this reference unless the user asks for specific visual formatting. |
| [Handoff](references/handoff.md) | Once the first useful workflow and its acceptance examples are clear enough to write the plan and project instructions. |
| [Screen example](references/examples.md) | When the request has visual output and you want to see the confirmation summary, plan tokens, `AGENTS.md`, start message, and closing guidance together. |

## Produce the handoff

- Deliver a starter plan and a short `AGENTS.md` by default, with a two-or-three-line start message the user pastes to begin. The plan defines scope, expected results, how the user will run the work, and normal and important failure checks. Keep it within the [length for its size of work](references/handoff.md#size-the-plan). `AGENTS.md` tells the coding agent to read the plan before editing and lists [the rules that must always hold](references/handoff.md#project-instructions-in-agentsmd), the warnings for sensitive steps, and the working habits. When the project already has agent instructions, reuse them and add the pointer and rules without replacing what is there. Write each fact in one document and link to it from the others.
- Add a `TODO.md` only when the work has [more than one milestone or a pending decision that blocks part of it](references/handoff.md#task-list-in-todomd). One short plan can hold the specification and checklist. For larger or existing projects, reuse their specification and task tracker.
- Make the handoff usable without the original chat or this installed skill. Put persistent instructions in the project, and have the start message name the files to read. Use synthetic samples by default, and identify which work can begin and which work is pending. When the user's coding tool has no project files, give [one self-contained prompt](references/handoff.md#when-the-coding-tool-has-no-project-files) instead.
- Carry the applicable safety instruction into `AGENTS.md`, where the agent reads it in every session. Tell the receiving agent to warn the user **before** guiding a sensitive step, such as registering a key, handling real data, granting access, or publishing. State the safe place or scope, the option to avoid, and how to verify the setup without exposing values. For a private API key, verify the provider's private server-side setting and never request or display the key value.
- Write the documents to the project location the user named. With no location, write them to one dedicated holding folder under the current working directory. Write the paths inside them as they will read once the documents sit at the top level of the project folder, because only the documents move there. If a write is refused or fails, give the full text of each document in the conversation in the same reply and continue. Follow [where the documents go](references/handoff.md#where-the-documents-go).
- After writing, tell the user where each document is. If they already gave the project location, give the matching next step. Otherwise ask whether they will build in this location or elsewhere, then respond as described in [the closing question](references/handoff.md#closing-question-and-next-step).
- End by giving the start message again and saying what success looks like. Add the three habits for [after the first result](references/handoff.md#after-the-first-result). Report planned checks as planned and completed checks only with evidence. The handoff completes this planning task. Continue to implementation only when the user has also requested it.
