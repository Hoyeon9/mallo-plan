# Architecture and technology choices

Read this once the intended workflow and environment are understood. Use it to make implementation choices on the user's behalf. Tell users what those choices mean for setup, cost, data location, maintenance, or distribution. Keep pattern names and specialist reasoning in the technical reasoning by default.

## Choose a suitable engine and libraries

1. Prefer the project's existing maintained stack when it can safely support the change. Check the available environment, current project conventions, and version constraints.
2. For a new project, use the smallest setup that meets the actual platform, data, interaction, and distribution needs. Compare options internally where the choice is consequential. Give the user one recommendation with its practical effect.
3. Verify material setup assumptions in the official docs for the engine, framework, library, or host. Check maintenance, compatibility, installation burden, licensing where distribution requires it, and whether the defaults support [required security](security.md).
4. Adopt a dependency to solve an identified need. Use its supported APIs and retain the package manager's reproducible setup. Record commands as verified only after they run successfully.

| Situation | Starting point | Revisit when |
| --- | --- | --- |
| Personal file helper or calculation | A local script, simple local UI, or browser-only tool when file handling and privacy permit it | Desktop integration, very large files, shared data, or recurring execution is required |
| Small game or interactive media | A maintained engine or framework that fits the target device, interaction model, and distribution path | Export, accessibility, input support, or performance needs exceed the chosen option |
| Shared app with authentication and data | A single modular app with a supported identity service and database access enforced at a trusted boundary | Independent deployment, scaling, or failure isolation has a demonstrated operational benefit |
| Existing application | Current conventions and the smallest cohesive change within existing boundaries | An existing boundary cannot meet the requirement or protect data adequately |

## Make the choice concrete

- **Local file tool.** Start with the runtime the user can already run, provided it can read the format and preserve privacy. Use a script or simple local interface for select, preview, and save. Introduce a browser or desktop runtime when the target distribution or file access requires it. Verify which install, browser, or runtime is actually needed before promising a zero-install flow.
- **Shared records.** Start with feature modules in one deployable app. Keep sign-in, record authorization, and persistence at trusted boundaries. An authenticated user only has access granted to their role and records. Split deployment boundaries when independent releases, scaling, or isolation are actual needs and the project can operate them. [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) · [Security](security.md)
- **Small game.** Prioritize the device, controls, and distribution route for the first playable version. Verify the available engine version, export target, and how the user will open the result in official docs. A useful early milestone is one controllable action with visible feedback on the target device. Add packages only for capabilities that milestone or a confirmed requirement needs.
- **Existing project.** Inspect the dependency manifest, the normal entry point, a nearby feature, and its checks. Reuse the matched conventions unless they cannot satisfy the stated requirement. Put any new dependency or changed boundary behind a concrete reason and verification case.

## Required design checks

- **Responsibilities and direction.** Identify the entry point, workflow, business rules, and I/O. Keep core decisions testable without a UI or production database. Connect platform-specific I/O and configuration at their boundary.
- **State and failure.** Make ownership of persistent and in-progress information clear. Define the expected result of a failed write, cancellation, repeat run, or external service failure where applicable.
- **One real flow.** Trace at least one representative path from input to output, including its boundary checks and how to recognize success.
- **Evidence and simplification.** Record the smallest structure that satisfies these checks. Consult [patterns](patterns.md) only for a concrete issue that needs a specific design. Keep the technical choices required to reproduce the project in its [handoff](handoff.md).

For a small CSV tool, a sufficient plan can say: the command or screen chooses the input and output. A parser validates the required columns. A separate rule selects matching rows. A writer preserves the original and writes a new file only after validation succeeds. Test the selection without file or UI dependencies, then run one real-format synthetic file through the normal entry point.

### Shared state and retries

Give each persisted fact one authoritative owner. State who may change it, when the result becomes visible, and what a failure leaves behind. For writes that must succeed or fail as a group in one database, use the database's transaction mechanism. For operations that can be retried after an ambiguous failure, specify whether a repeat means the same request or a new action. Use a stable request identifier or another supported deduplication mechanism when a repeat could create a duplicate. Verify partial failure and repetition using test data. [AWS on safe retries](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
