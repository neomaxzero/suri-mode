# Specialist routing

Use a specialist only when it addresses a concrete question or risk in the current task. Read its full `SKILL.md` before applying it.

- Creating or changing a skill. Use `skill-creator`; adapt its validation to the change. For an explicitly requested behavioral comparison, use a realistic isolated task with the expected answer withheld, compare observable artifacts under equivalent conditions, and avoid mandatory multi-model tournaments. Do not auto-promote a variant or modify skills from an evaluation result.

- Only for an explicitly requested retrospective or invocation, read [reflect](../skills/reflect/SKILL.md) to propose evidence-backed workflow improvements. Do not activate it automatically after corrections or completion, and do not apply proposals or file tickets without authorization.
- Explicit comment cleanup or preservation of rationale when removing an existing comment. Read [no-comments](../skills/no-comments/SKILL.md).
- Existing repository verification guidance affected by concrete changes or an explicit maintenance request. Read [maintain-verification-skill](../skills/maintain-verification-skill/SKILL.md) to update and exercise the relevant flows without a default full audit.
- Requested repository-specific verification guidance or a concrete recurring verification need. Read [create-verification-skill](../skills/create-verification-skill/SKILL.md) to capture one important flow using existing tooling, without mapping the whole application.
- Targeted impact reviews or changes to shared components, contracts, or behavior with concrete downstream effects. Read [blast-radius](../skills/blast-radius/SKILL.md) to check safety assumptions beyond the diff without a repository-wide audit.
- Repetitive edits, migrations, or checks where tooling may reduce errors or verification effort. Read [principle-build-the-lever](../skills/principle-build-the-lever/SKILL.md) to compare existing tools, narrow automation, and direct execution.
- Concurrent writers affecting the same mutable state. Read [principle-separate-before-serializing-shared-state](../skills/principle-separate-before-serializing-shared-state/SKILL.md) to distinguish independent ownership from shared invariants and prevent lost updates.
- Commands or processing flows with concrete retry, duplicate-delivery, concurrency, or partial-execution risks. Read [principle-make-operations-idempotent](../skills/principle-make-operations-idempotent/SKILL.md) to prevent duplicate effects and reconcile uncertain outcomes without broad hardening.
- Evidence suggests recurring errors or an important preventable failure. Read [principle-encode-lessons-in-structure](../skills/principle-encode-lessons-in-structure/SKILL.md) before proposing a durable control; recording an observation does not itself require this skill.
- Sequencing multi-step code changes or sizing commits and PRs for review. Read [principle-sequence-verifiable-units](../skills/principle-sequence-verifiable-units/SKILL.md) for coherent verification boundaries and mode-dependent review-size limits.
- Planned rewrites or migrations with identified consumers and explicit verification boundaries. Read [principle-outcome-oriented-execution](../skills/principle-outcome-oriented-execution/SKILL.md) to complete the replacement and require concrete reasons for backward compatibility.
- Changing types, function signatures, or variants. Read [principle-type-system-discipline](../skills/principle-type-system-discipline/SKILL.md) to prevent concrete mistakes without project-wide type hardening.
- Changing validation, error handling, or data conversion across trust boundaries. Read [principle-boundary-discipline](../skills/principle-boundary-discipline/SKILL.md) to locate guarantees and preserve necessary business and runtime checks.
- Only when the user explicitly requests a redesign or explicitly invokes it for design review, read [principle-redesign-from-first-principles](../skills/principle-redesign-from-first-principles/SKILL.md). Do not activate it for bugs, small features, or local refactors; propose any structural scope expansion separately and wait for approval.
- Stateful logic, repeated shape assumptions, or domain rules scattered across conditionals. Read [principle-model-the-domain](../skills/principle-model-the-domain/SKILL.md) to choose a fitting representation without forcing an abstraction.
- Foundational data shapes, shared-state ownership, or prerequisite sequencing that could become costly to revise. Read [principle-preserve-options](../skills/principle-preserve-options/SKILL.md) before building dependent logic.
- Refactoring, sizing a diff, adding an abstraction, or threading a decision through several layers. Use `principle-maintainer-effort` to reduce the future maintenance burden without weakening correctness or legitimate boundaries.
- Architecture choices or reviews that cross layers, change ownership or shared contracts, introduce shared abstractions, or affect stable execution boundaries such as persistence, synchronization, or offline behavior. Use `architecture-fit` before implementation.
- New visually significant interface. Use `frontend-skill`.
- Explicit UI, UX, or accessibility review. Use `web-design-guidelines`.
- Large React or Next.js feature review. Use `react-diff-review-agents`. Large means three or more product areas, several layers, a new data model, several phases or commits, or roughly 500 expected changed lines.

Do not automatically route to `karpathy-guidelines`, `human-gated-implementation`, `image-to-code`, or `install-anti-slop`. Follow explicit user requests for these skills. Use `human-gated-implementation` when the user explicitly requests approval checkpoints between slices.
