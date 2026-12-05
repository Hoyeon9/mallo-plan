# Architecture and technology choices

Read this once the intended workflow and environment are understood. Use it to make implementation choices on the user's behalf. Tell users what those choices mean for setup, cost, data location, maintenance, or distribution. Keep pattern names and specialist reasoning in the technical reasoning by default.

## Choose a suitable engine and libraries

1. Check the project's maintained stack and likely tools already available on the target machine. Use existing manifests and read-only checks such as runtime versions and package metadata. Check packages in the runtime that will actually run the tool. Distinguish what's confirmed on the user's machine from what's available only in the agent's environment.
2. Prefer what is already usable when it meets the first workflow with reasonable implementation and maintenance effort. Choose an established, maintained alternative when it covers a missing capability or materially reduces custom code, repeated manual work, or the risk of wrong results. Weigh that benefit against setup, ongoing maintenance, and how users will run or receive the tool. Give one recommendation and explain the practical tradeoff.
3. Verify material setup assumptions in the official docs for the engine, framework, library, or host. Check maintenance, compatibility, installation burden, licensing where distribution requires it, and whether the defaults support [required security](security.md). For a new dependency, record why it is needed, where it must be installed, and one check that shows it does the job.
4. Identify required setup in the plan. During implementation, use the project's usual package manager or the tool's official distribution channel and keep the setup reproducible. Carry out routine setup when authorized and permitted. If the environment requires approval, request it for the specific install when needed, explain the benefit, and continue any independent work. Record commands as verified only after they run successfully.

| Situation | Starting point | Revisit when |
| --- | --- | --- |
| Personal file helper or calculation | A local script, simple local UI, or browser-only tool when file handling and privacy permit it | Desktop integration, very large files, shared data, or recurring execution is required |
| Small game or interactive media | A maintained engine or framework that fits the target device, interaction model, and distribution path | Export, accessibility, input support, or performance needs exceed the chosen option |
| Shared app with authentication and data | A single modular app with a supported identity service and database access enforced at a trusted boundary | Independent deployment, scaling, or failure isolation has a demonstrated operational benefit |
| Existing application | Current conventions and the smallest cohesive change within existing boundaries | An existing boundary cannot meet the requirement or protect data adequately |

## Make the choice concrete

- **Local file tool.** Decide how the user will select files and view results separately from where file processing runs. Choose the simplest setup that supports that workflow on the target machine and verify any setup the user will need.
- **Shared records.** Start with feature modules in one deployable app. Keep sign-in, record authorization, and persistence at trusted boundaries. An authenticated user only has access granted to their role and records. Split deployment boundaries when independent releases, scaling, or isolation are actual needs and the project can operate them. [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) · [Security](security.md)
- **Small game.** Prioritize the device, controls, and distribution route for the first playable version. Verify the available engine version, export target, and how the user will open the result in official docs. A useful early milestone is one controllable action with visible feedback on the target device. Add packages only for capabilities that milestone or a confirmed requirement needs.
- **Existing project.** Inspect the dependency manifest, the normal entry point, a nearby feature, and its checks. Reuse the matched conventions unless they cannot satisfy the stated requirement. Put any new dependency or changed boundary behind a concrete reason and verification case.

## Required design checks

- **Responsibilities and direction.** Identify the entry point, workflow, business rules, and I/O. Keep core decisions testable without a UI or production database. Connect platform-specific I/O and configuration at their boundary.
- **State and failure.** Make ownership of persistent and in-progress information clear. Define the expected result of a failed write, cancellation, repeat run, or external service failure where applicable.
- **One real flow.** Trace at least one representative path from input to output, including its boundary checks and how to recognize success.
- **Evidence and simplification.** Record the smallest structure that satisfies these checks. Consult [patterns](patterns.md) only for a concrete issue that needs a specific design. Keep the technical choices required to reproduce the project in its [handoff](handoff.md).
- **Where each part lives.** A boundary is only kept if the code has a place for it. See [project layout](#project-layout).

For a small CSV tool, a sufficient plan can say: the command or screen chooses the input and output. A parser validates the required columns. A separate rule selects matching rows. A writer preserves the original and writes a new file only after validation succeeds. Test the selection without file or UI dependencies, then run one real-format synthetic file through the normal entry point.

### Project layout

Turn the boundaries above, and any pattern chosen for them, into file and folder locations. The design decides what is kept apart. The layout keeps it apart in later sessions.

- **Existing project or framework.** Follow its layout and naming. Add new parts where nearby features of the same kind already live.
- **New project.** Write a short tree in the plan's environment and decisions section, about five to ten lines. Give each entry one line saying what it holds and what it must not depend on. Include where tests, synthetic samples, and any vendored library go, and keep the plan and `AGENTS.md` at the top level.
- **Size.** A one-file tool can stay one file with the rule in its own function. Split into files when a boundary needs its own tests or wraps an outside library or format. Do not add folders for parts that do not exist yet.
- **Rules for later sessions.** When breaking a boundary would go unnoticed, such as rules moving into the screen code, put it in `AGENTS.md` under the rules that must always hold, naming the location. Keep pattern names out of user-facing text. Name the folder or file instead.

### Shared state and retries

Give each persisted fact one authoritative owner. State who may change it, when the result becomes visible, and what a failure leaves behind. For writes that must succeed or fail as a group in one database, use the database's transaction mechanism. For operations that can be retried after an ambiguous failure, specify whether a repeat means the same request or a new action. Use a stable request identifier or another supported deduplication mechanism when a repeat could create a duplicate. Verify partial failure and repetition using test data. [AWS on safe retries](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
