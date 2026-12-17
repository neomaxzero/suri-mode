# Proportional verification

Use the section that matches the change. For a consequential result that is hard to observe, use [Prove It Works](../skills/principle-prove-it-works/SKILL.md) to match the claim to direct evidence.

## Every change

- Inspect the final diff for unrelated changes and unnecessary code.

## Web features and UI

- Run relevant static checks and existing tests.
- If the user names a browser, use it. In Orca-managed sessions, otherwise use Orca's embedded browser and the `orca-cli` skill when available. In other sessions, use the repository's browser workflow or Playwright if it has none. If the required surface is unavailable, report the gap.
- Verify the changed journey as a user.
- Visually inspect every UI change, including small ones.
- Check browser console and relevant network errors.
- Capture visual evidence when it helps comparison or review.

## Visual fidelity

- For a migration without redesign, preserve appearance and behavior across the affected states and supported viewports. Capture the baseline before changing the implementation and compare under equivalent data, fonts, browser or native runtime, and viewport conditions.
- Reuse existing screenshot comparisons when available. Investigate differences; tolerate only justified rendering variation, not unexplained layout, content, or interaction changes. Do not alter baselines or weaken checks just to pass. An intended visual change requires agreement.
- When building from a design reference, prioritize perceptual fidelity, responsive behavior, and interaction. Pixel-perfect matching is required only when explicitly requested. Agree relevant comparison conditions and resolve rendering noise rather than running an unbounded zero-diff loop.
- Images verify appearance, not behavior. Exercise the changed interaction as well, and disclose any unsupported comparison surface.

## Native mobile features and UI

- Run relevant static checks and existing tests.
- Use the native target and runner specified for this project and machine. Let the runner handle its own build and installation. If no target is specified, use the project's Android emulator or iOS simulator workflow.
- Exercise the changed journey on the selected target. When the workflow uses a physical phone, run an emulator only if the task or project also requires it.
- If the required target is unavailable, continue independent checks and report the blocker. Report coverage from other devices separately. It cannot satisfy the missing check.
- Visually inspect every UI change and capture evidence on the tested target.
- Check native application logs for relevant runtime errors.
- Do not use a web fixture as final visual evidence for a native mobile surface. A web fixture may only support diagnosis and must be labeled as such.

## Bugs

- Reproduce before the fix when possible.
- For UI bugs reported with screenshots, identify and reproduce the exact visible surface before editing. Anchor distinctive content and values from the report to the responsible source code instead of inferring the component from the symptom alone.
- Keep the component, state, data, viewport, and shipping platform consistent between before and after evidence. A nearby surface that exercises similar logic does not verify the reported UI.
- Preserve evidence of the failure.
- Repeat the same reproduction after the fix.
- Check nearby regression paths.

## Refactors

- Establish behavior before and after.
- Run relevant existing tests.
- Compare the structural measure tied to the stated objective.
- Check for unintended visible behavior changes.

## Tests

Run relevant existing checks and verify the changed user flow. Once they pass, stop testing unless new changes, failures, or unresolved risks justify broader or repeated checks. Complete repository-required checks before declaring completion.

Create or extend tests only when the behavior is important enough to justify maintenance. Strong candidates include:

- a regression that already occurred;
- a core business or user journey;
- authentication, permissions, payments, security, or data loss;
- behavior that is difficult or unreliable to verify manually;
- logic with broad impact across users or paths.

Prefer integration tests and observable behavior. Do not add trivial tests or chase coverage percentages without user value.
