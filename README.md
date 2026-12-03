# Match Up Agent

Coordination workspace for building **Match Up**, an application for organizing games with customizable rules and a manageable user interface.

This repository holds the Markdown instructions that guide coding assistants through backend implementation, frontend integration, and manual verification. Application source code belongs to separate repositories located through the named folders in `match-up.code-workspace`.

## Repository layout

```text
match-up-agent/
├── AGENTS.md                         # Lead coordination and delegation instructions
├── .agents/
│   ├── roles/
│   │   ├── task-manager.md           # Story decomposition and delivery planning
│   │   ├── api.md                    # Backend implementation
│   │   ├── web-1.md                  # Frontend implementation
│   │   └── qa-end-to-end.md          # Manual feature verification
│   └── skills/
│       └── sanity-check/SKILL.md
├── apps/                             # Default location for Git-ignored application repositories
└── match-up.code-workspace            # Named application paths; also opens folders in VS Code
```

## Getting started

1. Clone this repository and open its root for cross-application coordination. Open each application repository in its own VS Code window for direct implementation work.
2. Set the `path` for the folders named `api` (backend) and `web-1` (frontend) in `match-up.code-workspace` to the respective application repositories. Relative paths are resolved from the workspace file's directory; absolute paths are used as written. These applications are not included when cloning this coordination repository. The supplied configuration places them under the Git-ignored `apps/` directory; if you place them elsewhere inside this repository, add corresponding ignore entries.
3. Use a coding assistant with subagent support, shell access, and permission to work in both application directories. Ensure it loads `AGENTS.md`, or explicitly ask it to read that file before starting.
4. Start a new conversation and describe the task, expected behavior, and any constraints.

If an application is empty, specify its technology stack when requesting implementation. Otherwise, the lead uses existing project configuration or asks for the missing stack decision before bootstrapping.

For separate application windows, run these commands with the paths resolved from the workspace entries:

```bash
code --new-window "<resolved api path>"
code --new-window "<resolved web-1 path>"
```

The workspace file is the source of application path mappings; opening it in VS Code is optional. Keep folder names `api` and `web-1` unique and stable so role instructions resolve the correct repositories. Start coordination sessions in this repository and direct implementation sessions in the relevant application root. Each application uses its own `AGENTS.md` and `.agents/skills/` without depending on the parent workspace file. Separate windows do not provide an automatic agent handoff; coordinated assignments must explicitly supply the scope, contract, and relevant guidance.

## How task delegation works

The main conversation acts as the **Lead Orchestrator**, following [AGENTS.md](AGENTS.md). For application features and bug fixes, it reads the appropriate Markdown role and passes its instructions to a generic subagent.

| Role | Responsibility | Instructions |
| --- | --- | --- |
| Lead Orchestrator | Define acceptance criteria, assign work, coordinate handoffs, and summarize evidence | [AGENTS.md](AGENTS.md) |
| `task-manager` | Break large or risky stories into reviewable chunks and propose delivery order and verification | [Task Manager role](.agents/roles/task-manager.md) |
| `api` | Implement backend behavior and automated checks; provide the API contract | [API role](.agents/roles/api.md) |
| `web-1` | Implement the frontend against the API contract and run frontend checks | [Frontend role](.agents/roles/web-1.md) |
| `qa-end-to-end` | Exercise the running feature and report observed results and reproducible defects | [QA role](.agents/roles/qa-end-to-end.md) |

A typical feature follows this sequence:

1. The lead establishes acceptance criteria and checks project readiness. For large or risky stories, the Task Manager proposes reviewable chunks before the lead assigns implementation. The plan links each chunk to acceptance criteria, owners, dependencies, and verification. Use those identifiers in implementation and QA handoffs and in PR descriptions where applicable.
2. The API subagent implements required backend changes and returns routes, payloads, responses, and status codes.
3. The frontend subagent integrates the interface using that contract.
4. QA verifies the running feature. The lead routes defects to the responsible specialist and requests retesting after fixes.
5. The lead reports changes by application, acceptance coverage, verification results, and remaining blockers.

Only relevant specialists are used. Independent work may run in parallel; integration work waits for its prerequisites. Questions and small coordination-file edits stay with the main agent.

The role files are ordinary Markdown instructions that the lead reads explicitly before delegation. If subagent tools are unavailable, the lead reports that limitation.

## Example task

Submit a request like this to your coding assistant:

```text
Implement game creation.

Acceptance criteria:
- A user can enter a game name, maximum player count, and configurable rules.
- Invalid input displays a useful validation message.
- A successfully created game appears in the game list.

Use the existing application stacks. If either project has no established
stack, ask me before bootstrapping it.

Delegate implementation and verification using the API, frontend, and QA
Markdown roles. Report the changes, checks performed, and any blockers.
```

Include relevant constraints such as existing behavior to preserve, design requirements, and API compatibility. For a bug, provide reproduction steps and expected versus actual behavior.

Submitting a task starts the workflow in that conversation. Creating a GitHub issue or editing a task file does not automatically start agents.

## Shared workflows

- [Sanity check](.agents/skills/sanity-check/SKILL.md) provides role-aware acceptance tracking for the lead and QA. Each application carries a self-contained copy at `.agents/skills/sanity-check/SKILL.md` for implementation and direct work. Delegated agents preserve the lead's criteria; direct application sessions establish their own checklist from the request. Keep the common workflow consistent when updating these copies.
- Each application owns `.agents/skills/architecture-validation/SKILL.md` and `references/structure.md` beneath that skill. Resolve the application through the workspace mapping for delegated work; direct application sessions use their own repository root.
- Application `AGENTS.md` files define local implementation, acceptance, verification, and delivery expectations. The lead explicitly directs specialists to read them and their local skills.
- Keep architecture guidelines authoritative in the owning application. Common SOLID criteria are intentionally included in each local skill so both repositories remain self-contained.

Update coordinator roles in `.agents/roles/`, cross-application workflows in `.agents/skills/`, and routing rules in `AGENTS.md`. Update application-specific skills and instructions in their owning repositories. Start a new conversation after changing project instructions.

## Verification

Implementation agents run the application's configured checks, such as type checking, linting, and automated tests. Missing commands are reported as unavailable.

Manual QA requires running applications, browser tools, and any necessary access or test data. Missing prerequisites are reported as blocked. Code inspection and automated checks do not count as completed manual scenarios.

Each application owns its `.github/workflows/` CI/CD implementation and verification scripts. The coordinator pipeline checks only coordination-repository changes. Skills guide agents; CI enforcement comes from executable checks.

Startup and test commands belong in each application's documentation; this coordination repository does not define a shared application runtime or test command.

## Working with Git

### Commit message checks

This repository uses [commitlint](https://commitlint.js.org/) with the Conventional Commits preset. Install Node.js 22.12 or later and npm, then run from the repository root:

```bash
npm ci
```

Installation enables the Husky `commit-msg` hook. Each local commit message is checked before Git creates the commit. Use this format:

```text
type(optional-scope): short description
```

Examples:

```text
feat(agents): add a documentation role
fix(qa): clarify blocked verification reporting
docs: explain task delegation
chore: configure commitlint
```

Common types include `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`, `build`, `perf`, `style`, and `revert`. To check a message manually:

```bash
printf '%s\n' 'docs: explain task delegation' | npm run commitlint
```

The **Commit messages** GitHub Actions workflow checks commits introduced by each pull request. To enforce it before merging, make the `commitlint` check required in the repository's branch protection or ruleset settings.

These checks apply to this coordination repository. The separate application repositories need their own commit-message tooling.

### Separate application repositories

The parent `.gitignore` excludes `apps/*`. Commit coordination instructions in this repository and application changes in their own repositories.

Inspect changes separately, substituting the resolved paths from the workspace entries:

```bash
git status
git -C "<resolved api path>" status
git -C "<resolved web-1 path>" status
```

Each application needs its own Git repository and remote. The VS Code workspace does not combine their Git histories, and a commit or push from this repository does not include their source code.

## Formats and tool compatibility

- [AGENTS.md](https://agents.md/) is an open format for project instructions. Automatic loading depends on the assistant.
- Skills follow the [Agent Skills specification](https://agentskills.io/specification). The coordinator and application repositories store their respective skills in `.agents/skills/`; discovery locations vary by tool, so the instructions also reference their paths explicitly.
- `.agents/roles/` is a repository convention for specialist instructions, not a standard agent registration directory.

The Markdown content can be reused across compatible assistants. Running the full workflow additionally requires subagent delegation, filesystem and shell tools, and browser tools for manual UI verification. An open instruction format does not guarantee that every assistant provides those capabilities.
