---
name: architecture-validation
description: Evaluate module ownership, dependency direction, and structural maintainability before structural changes or during architecture review in either project.
---

# Architecture Validation

Assess the design of the proposed or implemented change within the assigned project scope.

- Identify the affected modules and their responsibilities. Check ownership boundaries, dependency direction, and whether the structure keeps responsibilities understandable and maintainable.
- Ground findings in documented conventions or consistent codebase patterns. Where no convention exists, label a recommendation as a proposal.
- Keep findings focused on structural concerns. Acceptance-criteria coverage belongs to sanity-check; runtime scenario execution belongs to QA.

**Output.** Findings with a code reference (or proposed module for an unimplemented design), supporting convention or design concern, and practical impact. State when no structural issues were found and identify any limits to the review.
