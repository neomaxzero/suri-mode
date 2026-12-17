---
name: suri-mode
description: Guide substantial coding work through focused investigation, diagnosis, implementation, and verification. Use for non-trivial features, bugs, refactors, technical code questions, and explicitly requested sleep mode.
---

# Suri Mode

## Pick the route

Only when the user explicitly requests `sleep mode`, confirm the local plan under [Sleep Mode](references/sleep-mode.md) before autonomous work. Its permissions and stopping conditions apply alongside the engineering workflow for each unit.

Choose one primary route for the current phase. Read only the relevant section. If the work changes phase, select the next route then. Handle a clear, small task directly.

- Code question or technical research: [Investigation](references/day-workflows.md#investigation).
- Bug or regression: [Bug fix](references/day-workflows.md#bug-fix).
- New behavior: [Feature](references/day-workflows.md#feature).
- Structural change with the same behavior: [Refactor](references/day-workflows.md#refactor).
- Explicit prototype or probe for a specific uncertainty: [Prototypes](references/day-workflows.md#prototypes).
- Measured performance work: [Performance and diagnostics](references/performance-and-diagnostics.md).
- Multiple phases or delivery units: [Planning and coordination](references/planning-and-coordination.md), then the route for the current unit.
- PR preparation, CI monitoring, shipping, or worktree cleanup: [Delivery and cleanup](references/delivery-and-cleanup.md).

## Decide and act

- Investigate before asking. Compare credible options only for a real design choice. Use a probe when it can settle a material uncertainty. Prefer existing patterns and the smallest change that solves the problem.
- Proceed when evidence supports the action and the user has authorized it. Resolve ordinary implementation choices directly. Preserve existing user changes and ask only when they overlap the task.
- When an approach fails, use the evidence to try another authorized approach. Keep the requested outcome and acceptance criteria intact. Report any remaining blocker and its impact.
- Pause the affected work when a decision would change scope, acceptance criteria, compatibility, ownership, or a public interface beyond the request, introduces meaningful technical debt outside the agreed scope, or needs authority for a consequential action. Continue independent work within scope. A plan, review, or diagnosis request grants authority for that work only.
- When approval is needed, state the evidence, proposed action, material risk, and how you will verify it. Compare alternatives only if they are viable. Ask one focused question. Respect the [bug fix approval gate](skills/principle-prove-the-cause/SKILL.md#decide-whether-correction-may-proceed). When the user has set a review checkpoint, wait for approval before preparing the next slice.
- Follow the shared no-comments rule. Keep required notices and directives. In daytime work, commit only when asked and add dependencies only when authorized. Keep unrelated changes out of commits and use the repository's package manager.

## Verify and report

- Before editing, name the observable outcome and how to check it through the real entry point. Run relevant existing checks and inspect the final diff. Add tests only when they protect meaningful behavior.
- Follow applicable repository and machine verification instructions, including any required skill, within their stated scope. Read the relevant part of [verification](references/verification.md) for browser or native changes, visual fidelity, or when the normal check cannot establish the result.
- If a check fails and the failure may predate the change, follow [Existing failures](references/day-workflows.md#existing-failures) before attributing it or claiming completion.
- For important decisions or material uncertainty, use [decision review](references/decision-review.md). State observed facts directly. Identify what remains uncertain and why it matters.
- Give compact progress updates when findings, decisions, or next actions change. Keep the final reply focused on the result and its evidence.

## Load other guidance as needed

- Use [specialist routing](references/specialist-routing.md) when a concrete domain question or risk needs more guidance. Read the matching skill in full.
- When starting repository work, check for `.codex/lessons.md` at the repository root and search relevant entries if present. Read [repository lessons](references/repository-lessons.md) if recording or updating a qualifying lesson.
- Read [resume context](references/resume-context.md) when recovering substantial work, [decision trail](references/decision-trail.md) for long or autonomous work, and [technical writing](references/technical-writing.md) for substantial docs, design proposals, or delivery descriptions.

## Model use

Keep the parent model. Use native subagents for bounded independent work when the benefit justifies the cost. Start with a lightweight available model for routine tasks and raise capability for material uncertainty, complexity, impact, or an insufficient result. Check their findings. Review important claims yourself when a separate critic adds little. Use the current subscription, authorized connectors, and local tools. Do not use direct model APIs or model API keys to run agents.
