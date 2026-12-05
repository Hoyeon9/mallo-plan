# Security and privacy by default

Read the baseline at intake. Read the applicable sections after identifying the data flow, runtime, and intended exposure. Recheck affected sections if real data, a database, login, a new provider, or public access is added. Use these rules as planning requirements and verify them during development.

## 1. Baseline for every project

- **Map the data.** Record what is collected, what is sensitive, where it goes, who can access it, what is retained, and what is removed. Include relevant logs, backups, exports, and sample files. Treat data sent to an AI tool while building the project and data sent by the released product as separate flows. Use synthetic samples by default.
- **Minimize exposure.** Collect and retain the minimum data the workflow needs. Prefer private or local use where it satisfies the goal. Exclude private data and secret values from examples, prompts, repositories, diagnostics, and screenshots. Use redaction and restricted access for operational logs.
- **Protect inputs and originals.** Validate inputs at the boundary that processes them. Use safe framework output encoding and meaningful error responses. Preserve original files and use a separate result by default. For uploads, define permitted file types and size limits, access controls, and safe storage as applicable.
- **Record the limits.** Mark each affected control as planned, verified, failed, pending, or inapplicable. Evidence comes from actual review or execution. Keep missing permissions and failed or pending checks visible on the affected task.

Ask the user about policy in ordinary language. Examples include “Who should be able to open or download these files?” and “May the app send any of this information to an outside service?” Default to restricted access while policy is undecided. Continue with synthetic data or unaffected work while keeping real-data transfer, sharing, and irreversible actions behind their prerequisites.

### Before opening planning samples

Use the request, file description, and any already safe evidence to judge sensitivity before reading the file contents. A personnel list, customer export, credential/configuration file, or uncertain real-data sample may contain information the planner does not need. Sharing a file alone does not establish permission to inspect or transfer sensitive contents. Prefer material that shows the structure without real values: a blank form or template, a copy with real values removed or replaced with fictional ones, a list of column names, or a description of the format. Ask for a blank form or cleaned copy first when the user has one, because it shows the exact fields and any built-in rules. If those are enough, continue without opening the file. If real content is essential, confirm the allowed scope and that the current environment is appropriate, then read only the necessary portion. Keep actual personal values and secrets out of the handoff.

## 2. Controls to activate

| Trigger | Required planning and implementation checks | What to verify |
| --- | --- | --- |
| **Personal or confidential information** | Minimize collection and access. Define access, retention and deletion, backups and exports, and any transfer before real data is used. Use approved storage and encrypted transport where applicable. Mask or omit sensitive fields from logs. | Check the real processing boundary with synthetic values. Confirm representative users, logs, and exports expose only the information they need. |
| **API keys, passwords, or signing secrets** | Use a deployment secret store or a protected local configuration. Use least-privilege credentials and separate development from production. Keep privileged secrets server-side or in the trusted runtime. Verify which provider identifiers are intended to be public. If a secret is exposed, revoke or rotate it and check affected access. | Check source, examples, version history, client bundles, runtime outputs, and logs where relevant. Confirm a missing credential prevents the protected operation and credential values are never printed. |
| **Login, accounts, or shared access** | Use a maintained auth provider, library, or platform service. Define session expiration, revocation, logout, and recovery. For browser sessions, apply the framework's documented secure cookie settings and cross-site request protections where applicable. Deny access by default and enforce action- and record-level permissions in trusted code or database policy on every protected path. | Use synthetic accounts for allowed and denied cases. Check read, change, export, and account removal or revocation when applicable. Verify session behavior and separation across users or organizations using ordinary app roles. |
| **A database or remote data store** | Restrict network exposure and use the minimum privileges for the runtime account. Separate administrative and migration access from the app. Use parameterized queries or safe library APIs. Enforce tenant boundaries at a trusted layer and plan backups, restoration, and safe migrations for durable data. Review any managed policy using the role the app actually uses. | Check ordinary runtime access, tenant isolation, representative writes, and failure recovery. Verify backup restoration or migration rehearsal in a safe environment before depending on it in production. |
| **Public pages, APIs, webhooks, or uploads** | List exposed entry points, valuable data, trust boundaries, and likely abuse. Require HTTPS for network-facing production services, configure request and origin policies as appropriate, protect sensitive actions, and bound excessive requests, payload sizes, or costly operations. Use maintained packages and review security advisories for production dependencies. | Use staging or controlled test data to check normal and denied requests, reasonable limits, and useful error and audit signals. Establish monitoring and a recovery contact for material public exposure. |
| **External providers or runtime AI** | Verify allowed payloads, provider settings, retention, and destinations before transfer. Keep expensive or privileged actions behind explicit application policy. Treat external content as untrusted and plan failure, timeout, and retry behavior. | Verify the outgoing payload with synthetic data, failure behavior, and that unapproved data or actions remain restricted. |

Keep the implementation proportional to the actual exposure. A personal local tool with no network access still needs data and file protection. Public access, personal data, shared databases, and privileged automation warrant tighter controls and corresponding verification.

## 3. When to investigate further

Research a concrete unresolved decision when it affects protection, compatibility, or readiness. Look for the official documentation for the actual framework, hosting plan, provider, database, and version. Use OWASP for control objectives and test criteria, and the vendor's security advisories or security notes for release-specific guidance. Favor current primary sources.

| Trigger | Question to resolve first | Where to look |
| --- | --- | --- |
| Managed login, cookies, browser exposure, or an unfamiliar framework | Where do session and authorization checks run, and what reaches the browser? How are sessions revoked? | The exact framework and auth-provider security docs, plus OWASP Authorization and Session Management |
| Hosted database, public client access, or several organizations | Which runtime roles make each call? Where is policy enforced? How do backups and recovery work for this service plan? | The actual database and provider docs on grants, networking, policy enforcement, backups, and restore |
| Real personal data goes to an external platform | What fields may leave, who receives them, and which retention, location, or access settings actually apply? | Provider data-handling documentation and the owner's applicable rules. Record unresolved permission or compliance questions for the responsible person |
| Public service, uploads, privileged automation, or costly operations | What is exposed, what could be misused, where are limits enforced, and what is observable? | Framework and host security guidance, OWASP ASVS or Threat Modeling, and official dependency advisories |
| Suspected secret exposure, unauthorized access, or failed recovery | What must be restricted, revoked, preserved for review, or restored? | Provider incident and rotation guidance and the project's response procedure. Keep investigation within systems the user is authorized to manage |

Record the question, relevant version or service plan, source and date, resulting decision, implementation location, and evidence required. If information is inaccessible or contradictory, mark it pending and keep the affected exposure disabled or private until verified. Continue independent work. Verify factual setup requirements before giving a beginner commands to follow.

## 4. Safety guidance when the user takes action

Carry applicable instructions into the [project instructions](handoff.md#safety-instructions-carried-by-the-project-instructions). Warn the user in ordinary language immediately before a sensitive step. Name the actual decision, where to do it safely, and one check that confirms the intended outcome. Keep the reminder tied to the action.

| User action | What the next agent should say and check |
| --- | --- |
| **Register an API key or secret** | Identify the variable name and the provider's verified private setting for the correct deployment environment. Explain that public or browser-exposed settings can disclose secrets. Ask the user to enter the value there directly and keep it out of chat, screenshots, source files, and the repository. Confirm the setting or run a minimal server-side check without displaying the value. If the provider, setting, or client exposure is unclear, verify the official docs first. |
| **Upload, import, or share real files** | Explain what leaves the device, where it goes, and who can access it. Use synthetic or appropriately de-identified data for testing. Check authorization before giving steps that transfer or share the real files. |
| **Change database access or publish an app** | Identify the target environment and who will gain access. Prefer the narrowest access that meets the goal and confirm the intended exposure. Check with an ordinary account that expected access works and unintended access is denied. |

An environment variable can be private or public depending on the platform and build. Verify the scope of the setting and how the code consumes it, even if a dashboard masks the value. For example, Next.js variables with the `NEXT_PUBLIC_` prefix can be included in client bundles. If a private key may already have been exposed, treat it as compromised. Guide the user to revoke or rotate it through the provider, remove the public configuration, and verify the replacement through the private path. Use the provider's documented procedure and keep the value out of messages and evidence. [Next.js browser environment variables](https://nextjs.org/docs/app/guides/environment-variables#bundling-environment-variables-for-the-browser) · [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

### Worked example: local report becomes a shared app

A local report can start with fictional records, a separate output file, and no upload. If a user adds shared storage and login, ask who can view, change, or download each team's data. Record that as an access decision and put enforcement at the server or supported data policy boundary. Make one synthetic member of Team A and one of Team B. Check that each can open and export their own records, and that cross-team access is denied through the normal app and export paths. Keep shared access pending if the audience is undecided.

If an external processing provider is added, first record the fields allowed to leave the app and what the service retains. Inspect the outgoing payload with synthetic data. In the handoff, place the credential warning immediately before the first setup action. Have the user enter the value in the verified private setting, then verify functionality using a small approved test with status-only output. Record the check and its outcome without copying the key or real records into the plan.

## 5. Planning and launch evidence

Use a compact record for each material control:

```text
Control | Asset or boundary | Implementation location | Verification
Expected result | Actual evidence | Status | Pending decision or owner
```

For a prototype, verify using synthetic data and the permitted environment. Before using real data or exposing a public system, check that the required access, secret storage, production settings, applicable dependency checks, and data-handling conditions have supporting evidence. Include recovery rehearsal where losing the data would affect users. If an automated check or staging environment is unavailable, capture the missing evidence and keep the affected release step pending.

[OWASP ASVS](https://asvs.owasp.org/) · [Threat Modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) · [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · [Database Security](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html) · [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) · [CISA Secure by Design Pledge](https://www.cisa.gov/sites/default/files/2024-05/CISA%20Secure%20by%20Design%20Pledge_508c.pdf)
