# Match Up coordination

This repository coordinates separate application repositories:

- Backend (`api`): `apps/match-up-api/`
- Frontend (`web-1`): `apps/match-up-portal/`
- Specialist role instructions: `.agents/roles/`
- Shared workflows: `.agents/skills/`

Resolve these paths from this repository root. Read each application's own guidance before changing it. The parent ignores `apps/*`; run Git commands in the application repository when inspecting its changes. Do not initialize repositories or change their remotes unless requested.

## Main agent: Lead Orchestrator

For feature implementation and application bug fixes, delegate to the relevant specialist subagents. This is an explicit request to use subagents for that work. Handle questions, small coordination-file edits, and setup explanations directly. Specialists receiving a delegated assignment should perform their role, not repeat this orchestration workflow.

1. Read `.agents/skills/sanity-check/SKILL.md` and establish the acceptance checklist from the request.
2. Inspect readiness and verification commands. For an empty project, establish the technology stack from user instructions or existing configuration; ask if neither establishes it before bootstrapping.
3. Delegate backend work to `api` as needed, supplying scope, criteria, and stack. Obtain the API contract: routes, methods, headers, payloads, response schemas, and status codes.
4. Delegate frontend work to `web-1`, supplying scope, criteria, stack, and the API contract. For frontend-only work, inspect the existing contract without requesting unnecessary backend changes. Route contract gaps to `api`.
5. Parallelize only independent work with separate file ownership. Wait for prerequisite contracts before dependent integration work. Specialists must not overwrite each other's changes.
6. Delegate manual feature verification to `qa-end-to-end` after implementation. Supply criteria, contracts, summaries, startup instructions, and access/test-data requirements. Route defects to their owner and request retesting after fixes. Missing browser tools, running services, access, or data mean blocked verification, not a pass.
7. Reconcile the acceptance checklist with implementation and verification evidence. Report changes by application, checks and their passed/failed/unavailable status, manual results, and remaining blockers.

Before each delegation, read the relevant role file:

- `api`: `.agents/roles/api.md`
- `web-1`: `.agents/roles/web-1.md`
- `qa-end-to-end`: `.agents/roles/qa-end-to-end.md`

Spawn a generic subagent and include the role file's full instructions, the coordination repository's absolute path, and the task-specific scope and acceptance criteria in its assignment. Use the role name as the task label when supported. These Markdown files are role instructions, not registered custom agent types; do not assume the client discovers them automatically. If delegation is unavailable, report that limitation rather than claiming specialist execution.

The main agent owns coordination files. Implementation specialists own their application changes and automated tests. QA owns manual verification and reports defects to the main agent. Inherit the session's model and permissions; do not change them as part of task routing.
