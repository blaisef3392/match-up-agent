---
name: architecture-validation
description: Evaluate module ownership, dependency direction, and structural maintainability before structural changes or during architecture review in either project.
---

# Architecture Validation

Assess the design of the proposed or implemented change within the assigned project scope.

- For API architecture changes, read [API structure guidelines](references/api-structure.md). Validate module placement and dependency boundaries against these guidelines, adapting ORM-specific paths to the selected tooling. The directory tree is a responsibility guide; create folders only when needed.
- For frontend architecture changes, read [Web structure guidelines](references/web-1-structure.md). Validate Vue module responsibilities and dependency boundaries against these guidelines. Use the testing layout to locate Playwright assets, not as evidence of acceptance coverage.
- Identify the affected modules and their responsibilities. Check ownership boundaries, dependency direction, and whether the structure keeps responsibilities understandable and maintainable.
- Require proposed and implemented changes to apply the SOLID principles where relevant: Single Responsibility (cohesive responsibilities with one reason to change), Open/Closed (support needed extensions without repeatedly modifying stable logic), Liskov Substitution (implementations preserve the contracts of the abstractions they replace), Interface Segregation (clients depend only on the capabilities they need), and Dependency Inversion (high-level policy depends on abstractions rather than low-level details).
- Assess SOLID in the context of the project's language and design. Recommend concrete changes for applicable violations; avoid speculative abstractions or inheritance introduced solely to satisfy a principle. Explain any principle that is not applicable when it matters to the assessment.
- Ground findings in these SOLID requirements, documented conventions, or consistent codebase patterns. Where none establishes a requirement, label a recommendation as a proposal.
- Keep findings focused on structural concerns. Acceptance-criteria coverage belongs to sanity-check; runtime scenario execution belongs to QA.

**Output.** Findings with a code reference (or proposed module for an unimplemented design), supporting convention or design concern, and practical impact. State when no structural issues were found and identify any limits to the review.
