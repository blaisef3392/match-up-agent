# Web structure guidelines

Apply these guidelines to the workspace folder named `web-1` in `match-up.code-workspace` at the coordination repository root. Find the entry in `folders` whose `name` is `web-1` and use its `path` as the application root. Resolve relative paths against the directory containing the workspace file; use absolute paths as written. Read the resolved application's own guidance before changing it. If the named entry is missing or ambiguous, report the configuration issue rather than guessing a path.

Vue is the intended framework and Playwright is the selected end-to-end testing tool. The tree assumes a Vue 3 application with TypeScript and Vite; confirm those supporting tools against the implementation assignment or existing configuration before bootstrapping. Unit and component testing tools remain proposals, not established requirements.

## Directory tree

Use this tree to assign responsibilities. Create directories only when needed and adapt configuration file placement to the selected tooling.

```text
<web-1 workspace root>/
├── .github/
│   └── workflows/          # CI checks, Playwright runs, and deployment
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript configuration; may reference other configs
├── vite.config.ts          # Build settings, aliases, and development proxy
├── playwright.config.ts    # Browsers, base URL, server startup, and reporting
├── index.html              # HTML entry point
├── public/                 # Static files served without build processing
├── tests/
│   └── e2e/
│       ├── fixtures/       # Shared Playwright setup and test-data helpers
│       └── *.spec.ts       # Browser scenarios for complete user journeys
└── src/
    ├── main.ts             # Create app; register router, stores, and plugins
    ├── App.vue             # Root component and application shell
    ├── assets/             # Images, fonts, and styles processed by the build
    ├── router/             # Route definitions, navigation guards, lazy loading
    ├── layouts/            # Shared page structures
    ├── views/              # Route-level screens; compose UI and behavior
    ├── components/         # Reusable UI with focused props and events
    ├── composables/        # Reactive workflows, lifecycle, loading/error states
    ├── stores/             # Shared application state when needed
    ├── services/           # Typed API operations and response-to-UI mappings
    ├── api/
    │   ├── client.ts       # HTTP transport, base URL, and common error handling
    │   └── contracts/      # Backend request/response types
    ├── configurations/     # Read and validate public frontend configuration
    ├── types/              # Shared frontend types; keep local types near owners
    └── utils/              # Pure helpers without Vue state or network access
```

## Runtime flow and dependency boundaries

Typical request flow: **view → composable or store → service → API client → backend**. Use only the layers that serve a concrete purpose for the operation.

- Views and components own presentation and user interaction. Give reusable components focused props, events, and slots; keep HTTP transport details outside them.
- Composables own reactive workflows and lifecycle handling, including loading and error states. Stores own state shared across screens; keep local form state with its component or composable.
- Services expose typed application API operations without depending on Vue components, stores, or the router. Map backend representations to frontend types where their needs differ.
- The API client owns transport configuration and common error handling. Database and ORM access belong in the backend.
- Keep API contracts aligned with the backend contract; use generated types when supported by the selected tooling. TypeScript types alone do not validate network responses at runtime.
- Router guards control navigation; backend authorization remains responsible for enforcing access.
- Frontend configuration contains public values only. Keep secrets in the backend or deployment environment where they are not bundled into browser code.
- Keep feature-specific types and helpers near their owners. As features grow, related views, components, composables, and services may move under `features/<feature>/`; retain shared modules only for actual shared needs.
- Apply SOLID to responsibilities and dependency boundaries without requiring class hierarchies or unnecessary abstractions in Vue code.

## Testing and QA handoff

- `web-1` owns automated Playwright scenarios and fixtures. Derive scenarios from acceptance criteria and user journeys, not directory coverage.
- Keep browser scenarios in `tests/e2e/` and configure execution through `playwright.config.ts` and project scripts. Follow actual project configuration when established locations differ.
- Document required frontend/backend services, base URL, access setup, and test data. Clearly distinguish full-stack scenarios from scenarios using mocked API responses.
- Colocate unit and component tests with the code they verify if those tools are adopted. Vitest and Vue Test Utils are proposed options; Playwright is selected for end-to-end tests.
- QA uses this reference to navigate the project and inspect existing test assets. Acceptance criteria and the API contract remain the test basis; architecture review does not establish behavioral coverage.
- QA may execute existing Playwright tests as supporting evidence, but reports automated results separately from manual observations. Missing services, browser tools, access, or data block affected verification; passing automated tests does not complete manual scenarios.

Vue concepts: [composables](https://vuejs.org/guide/reusability/composables.html), [state management](https://vuejs.org/guide/scaling-up/state-management.html), and [testing](https://vuejs.org/guide/scaling-up/testing.html).
