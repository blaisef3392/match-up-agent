# Match Up coordination

This repository coordinates separate application repositories:

- Backend: workspace folder named `api`
- Frontend: workspace folder named `web-1`
- Specialist role instructions: `.agents/roles/`
- Lead and QA acceptance workflow: `.agents/skills/sanity-check/`
- Implementation acceptance workflow: each application's `.agents/skills/sanity-check/`
- Application implementation guidance: each application's `AGENTS.md` and `.agents/skills/`

Resolve application roots from the `folders` entries in `match-up.code-workspace`, matching the application names `api` (backend) and `web-1` (frontend) to each entry's `name` and using its `path`. The `qa-end-to-end` role works across both applications and has no separate workspace folder. Resolve relative paths against the workspace file's directory; use absolute paths as written. If a required entry is missing or ambiguous, report the configuration issue rather than guessing. Resolve coordination instruction paths from this repository root. Read each application's own `AGENTS.md` and relevant local skills before changing it. Application architecture guidance and CI/CD workflows belong to that application repository; the coordinator owns cross-application planning and acceptance reconciliation. The parent ignores `apps/*`; run Git commands in the application repository when inspecting its changes. Do not initialize repositories or change their remotes unless requested.

## Main agent: Lead Orchestrator

For feature implementation and application bug fixes, delegate to the relevant specialist subagents. This is an explicit request to use subagents for that work. Handle questions, small coordination-file edits, and setup explanations directly. Specialists receiving a delegated assignment should perform their role, not repeat this orchestration workflow.

1. Read `.agents/skills/sanity-check/SKILL.md` and establish the acceptance checklist from the request.
2. Inspect readiness and verification commands. For an empty project, establish the technology stack from user instructions or existing configuration; ask if neither establishes it before bootstrapping.
3. For stories with multiple behaviors that can be reviewed separately, substantial cross-application dependencies, migrations, or rollback risk, delegate planning to `task-manager`. Give it the story card (or the user's request), the acceptance checklist, constraints, and the resolved application roots. Review its proposed chunks for acceptance coverage, dependencies, compatibility, and verification before assigning them. Route straightforward work directly to the relevant specialist.
4. Delegate backend work to `api` as needed, supplying scope, criteria, and stack. Obtain the API contract: routes, methods, headers, payloads, response schemas, and status codes.
5. Delegate frontend work to `web-1`, supplying scope, criteria, stack, and the API contract. For frontend-only work, inspect the existing contract without requesting unnecessary backend changes. Route contract gaps to `api`.
6. Parallelize only independent work with separate file ownership. Wait for prerequisite contracts before dependent integration work. Specialists must not overwrite each other's changes.
7. Delegate manual feature verification to `qa-end-to-end` after implementation. Supply criteria, contracts, summaries, startup instructions, and access/test-data requirements. Route defects to their owner and request retesting after fixes. Missing browser tools, running services, access, or data mean blocked verification, not a pass.
8. Reconcile the acceptance checklist with implementation and verification evidence. Report changes by application, checks and their passed/failed/unavailable status, manual results, and remaining blockers.

For planned work, pass the story ID (when available), chunk ID, and acceptance criterion IDs through implementation and QA handoffs. Ask specialists to return these identifiers with verification evidence and any available PR or commit references. Carry the identifiers into PR descriptions when creating PRs and record merged commit SHAs when available. Route newly discovered scope or dependency changes through the lead before continuing affected chunks.

Before each delegation, read the relevant role file:

- `task-manager`: `.agents/roles/task-manager.md`
- `api`: `.agents/roles/api.md`
- `web-1`: `.agents/roles/web-1.md`
- `qa-end-to-end`: `.agents/roles/qa-end-to-end.md`

Spawn a generic subagent and include the role file's full instructions, the coordination repository's absolute path, the resolved application root(s), explicit instructions to read each application's `AGENTS.md` and relevant local skills, and the task-specific scope and acceptance criteria in its assignment. Use the role name as the task label when supported. These Markdown files are role instructions, not registered custom agent types; do not assume the client discovers them automatically. If delegation is unavailable, report that limitation rather than claiming specialist execution.

The main agent owns coordination files. Implementation specialists own their application changes and automated tests. QA owns manual verification and reports defects to the main agent. Inherit the session's model and permissions; do not change them as part of task routing.
