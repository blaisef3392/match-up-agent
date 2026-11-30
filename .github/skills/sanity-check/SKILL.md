---
name: sanity-check
description: Establish a feature's acceptance checklist before implementation and assess its coverage against implementation and verification evidence during final review.
---

# Sanity Check

Maintain traceability between the requested behavior and the evidence that it has been delivered across the affected projects.

- Before implementation, read the work item and relevant decisions. Extract testable acceptance criteria, scope boundaries, existing behavior to preserve, and unresolved questions that could materially change behavior. Seek clarification for those decisions.
- During final review, map each criterion to implementation references and supplied automated or manual verification evidence. Identify missing behavior, scope creep, and relevant side effects in shared callers or adjacent workflows.
- Assess the available evidence without substituting inference for observed results. Leave test execution to the implementation and QA agents and structural design assessment to architecture-validation.

**Output.** An acceptance checklist before implementation; at final review, an outcome and supporting evidence for each criterion. Distinguish confirmed defects, plausible regressions, and verification gaps, and identify what evidence is still needed.
