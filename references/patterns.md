# Engineering patterns

Use this guide when [architecture](architecture.md) identifies a concrete problem. Prefer the framework's existing conventions and the smallest design that makes the behavior clear and testable. Read only the relevant entry. Pattern names belong in technical decisions. Describe the practical effect to the user if it affects how they work.

## Default shortlist

### Model–View–Controller (MVC)

- **Use when:** The project already follows MVC, or request handling, presentation, and business rules are starting to change independently in an interactive application.
- **Smallest useful form:** The request handler delegates the work, the application rules compute the result, and the view displays it. Match the framework's terminology and file layout.
- **Example:** The training report screen sends a selected file to the import handler. The handler delegates parsing and evaluation. The view renders the report and errors from the result it receives.
- **Keep it simple when:** A CLI or small one-screen tool can separate the rule into a function and keep one basic entry point. Check that the rule can be tested without the web or UI runtime. [Microsoft's MVC overview](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview)

### Strategy

- **Use when:** The same workflow selects between two or more real business policies or algorithms that change independently.
- **Smallest useful form:** Start with named functions or a lookup keyed by the selected policy. Give them compatible inputs and outputs so the calling workflow stays the same.
- **Example:** Two departments use different approved completion rules. Each rule evaluates the same training record format, and the report workflow selects the department's rule.
- **Keep it simple when:** There is one policy or the differences are just input values. Check both policy selections with the same sample and define how unsupported policies are handled. [Gamma et al., Design Patterns](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)

### Adapter

- **Use when:** A provider, storage library, or file format exposes a shape that should stay outside the business rules.
- **Smallest useful form:** Use one conversion function or boundary module to turn provider-specific data and errors into the application's own records and error categories.
- **Example:** Where both CSV and spreadsheets are required, each parser returns the same validated training records. Missing columns and unsupported files produce defined failures before the report rules run.
- **Keep it simple when:** One well-contained call already provides the needed contract. Check equivalent inputs through each supported adapter and a representative failure at the boundary. [Gamma et al., Design Patterns](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)

### Observer

- **Use when:** Several independent parts of the application react to changes from one owner, such as an import job notifying a progress display and status panel.
- **Smallest useful form:** Use the framework's existing state subscription or event mechanism. Keep the job state authoritative in one place and remove any subscriptions that outlive their consumers.
- **Example:** An import job publishes a status change. The progress display and results panel update from the job state. The job itself owns completion and failure.
- **Keep it simple when:** One screen can read the current job state directly. Check that success and failure reach the right consumers and that reopening a view does not duplicate updates. [Microsoft's Observer guide](https://learn.microsoft.com/en-us/dotnet/standard/events/observer-design-pattern)

## Research beyond this shortlist

1. State the unresolved problem with one concrete example and explain where the simpler design fails. Check the repository for an existing solution and the exact framework's official guidance before searching more broadly.
2. Research only the mechanism that might solve the problem. Prefer authoritative framework docs, a maintainer's design notes, or the original pattern literature. Compare the simplest working option with a named pattern only when the difference affects complexity, correctness, or future changes already in scope.
3. Record the selected behavior, boundary, where it lives in the [project layout](architecture.md#project-layout), reason, a verification case, and the source for any stack-specific choice. Confirm critical assumptions in a small example when feasible. Put repeatable conventions in the project rules and carry the decision into the [handoff](handoff.md).

For workflow states, start with explicit allowed transitions. For partial writes and repeated requests, use the [failure and retry checks](architecture.md#shared-state-and-retries) before adding a broader pattern.
