---
name: mallo-plan
description: >-
  Turn an app idea or feature request into a starter plan and a copy-ready
  implementation prompt for vibe coding, especially for users with limited
  technical experience. Use when a user asks to clarify requirements, scope a
  first working version, or prepare a handoff for a coding agent.
---

# Mallo Plan

Help the user define the first result they can try and hand off a plan and prompt another coding agent can use. Use the user's chosen language for the conversation and generated project documents. Infer it from the conversation when unspecified. Keep conventional filenames, commands, and code identifiers.

## Start with the outcome

1. Read [the interview flow](references/interview.md) and the baseline in [the security guide](references/security.md). Open by asking whether the user has a document they can share that describes the app, program, or system they want, and read it when they provide one. If there is none, ask for a rough description in their own words. Skip this opening question when the request already includes the description or the document. Use the request, prior answers, samples, and relevant project files to identify the goal, user, representative input and output, business rules, use environment, and what counts as success.
2. Ask only when an unresolved answer would change the result, scope, or an important data or access decision. Ask about a concrete example in plain language. Ask a dependent question first and group questions that can be answered together. Before each next question, state in one sentence what you understood from the last answer. If the evidence is sufficient, go straight to the confirmation in step 5.
3. Choose suitable technical and visual defaults when the user delegates them. Record what is confirmed, defaulted, assumed, or pending. Explain practical effects such as installation, cost, sharing, or where data is processed. Keep pattern names and specialist comparisons internal unless the user asks for them.
4. Revisit the affected questions when an answer changes the intended workflow or exposure. Keep unresolved business rules, access, real-data transfers, and irreversible actions explicit. Mark the work that depends on them as pending and continue with the parts that can proceed.
5. Before writing any document, summarize in a few plain lines what will be built, who uses it, the first result, what is left out, and what you decided on the user's behalf. Ask once whether this is what they want to build, and apply any correction first. See [confirm before writing](references/interview.md#confirm-before-writing).

## Read the relevant references

Resolve these paths relative to this skill directory. Read the relevant sections when their conditions are met.

| Reference | When to read |
| --- | --- |
| [Interview](references/interview.md) | At intake. Revisit the affected branches when new answers change the scope. |
| [Security](references/security.md) | Read the baseline at intake. Read the relevant controls when the request involves secrets, sensitive data, files, login, shared storage, databases, external services, or public access. Use the research and launch sections when provider behavior or release prerequisites need verification. |
| [Architecture](references/architecture.md) | When evaluating a runtime, engine, library, component boundary, state, or data flow. Prefer a maintained existing stack when it fits. |
| [Engineering patterns](references/patterns.md) | When the architecture review finds a concrete problem. Read the matching shortlist entry. Use its research steps if the simpler design or existing framework conventions do not address the problem. |
| [Visual design](references/visual-design.md) | When the output includes a screen, report, chart, game, or other visual material. Apply existing guidance or offer one direction suited to the user's task. |
| [Handoff](references/handoff.md) | Once the first useful workflow and its acceptance examples are clear enough to write the plan and prompt. |

## Produce the handoff

- Deliver a starter plan and a copy-ready prompt for the first end-to-end task. The plan defines scope, expected results, how the user will run the work, and normal and important failure checks. Scale the detail to the work. One short plan can hold the specification and checklist. For larger or existing projects, reuse their specification, task tracker, and agent instructions.
- Make both outputs usable without the original chat or this installed skill. Put persistent instructions in the project or inline, and point the prompt to the relevant project files. Use synthetic samples by default, and identify which work can begin and which work is pending.
- Carry the applicable safety instruction into the prompt itself. Tell the receiving agent to warn the user **before** guiding a sensitive step, such as registering a key, handling real data, granting access, or publishing. State the safe place or scope, the option to avoid, and how to verify the setup without exposing values. For a private API key, verify the provider's private server-side setting and never request or display the key value.
- Write the documents to the project location the user named. With no location, write them to one dedicated holding folder under the current working directory. Write the paths inside them as they will read once the documents sit at the top level of the project folder, because only the documents move there. Follow [where the documents go](references/handoff.md#where-the-documents-go).
- After writing, tell the user where each document is. Then ask one closing question: will the project be built in this location or somewhere else? Give the next step that matches the answer, as described in [the closing question](references/handoff.md#closing-question-and-next-step).
- End by showing what the user should paste or open first and what success looks like. Report planned checks as planned and completed checks only with evidence. The handoff completes this planning task. Continue to implementation only when the user has also requested it.
