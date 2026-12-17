# Sleep Mode

Sleep Mode is an explicitly requested local autonomous run. The exact trigger is `sleep mode`. Do not infer it from ordinary requests for persistence.

## Mandatory interview

Ask as many focused questions as needed before changing code. Close every material ambiguity about:

- the primary objective;
- the measurable success condition;
- current baseline and target;
- scope and exclusions;
- core user or business outcome;
- important design preferences;
- allowed local actions, including whether to exclude local commits;
- dependency policy for this run;
- verification surface;
- acceptable technical debt;
- related work allowed after the primary objective;
- stopping conditions and known environmental limits;
- any requested time or usage budget, how it can actually be measured, and when to abandon a line of investigation;
- whether to stop after the primary objective or continue with specific, already-authorized follow-up work.

Summarize the plan, state whether it allows local commits, and obtain explicit confirmation. Do not begin the autonomous phase before confirmation.

## Local-only boundary

Sleep Mode may:

- inspect and modify local files;
- create or extend high-value tests;
- create local branches;
- create up to one local commit per verified unit under the confirmed plan, unless it excludes commits;
- run local checks and applications;
- use native Codex subagents;
- perform related work within the confirmed scope when it has a measurable positive technical or commercial impact.

Sleep Mode may not:

- open or modify pull requests;
- respond to pull request comments;
- send external messages;
- publish, deploy, or merge;
- change production or remote data;
- delete material data;
- purchase or subscribe to services;
- alter secrets;
- use an OpenAI API key or any separately billed model API.

## Execution loop

Maintain a concise [decision trail](decision-trail.md) in the existing task record for important decisions, pivots, blockers, and verification results. Keep it local unless sharing is explicitly authorized; no separate model review is required just for the trail.

Read [Sequence Verifiable Units](../skills/principle-sequence-verifiable-units/SKILL.md) before planning units. Enforce its autonomous size limits on local commits and planned delivery groups; this does not authorize opening PRs.

1. Record the baseline and success predicate.
2. Work in small, independently verifiable units.
3. Verify each unit before continuing.
4. If a local commit helps preserve a verified unit and the confirmed plan allows it, create one local commit for that unit. Leave unrelated user changes out. If the plan excludes commits, leave the work uncommitted.
5. Measure the result against the baseline.
6. Revert an experiment that does not improve its agreed measure and is not required for the primary objective.
7. After the primary objective, seek related work only inside the agreed scope and only when it has a predeclared or defensible measurable outcome.
8. Stop when no useful measurable work remains, even if eight hours have not elapsed.

### Persistence within the agreed limits

- Keep the agreed success condition intact. Do not weaken it to turn an unsuccessful or inconclusive attempt into a pass.
- After a failed attempt, use the evidence to choose a meaningfully different hypothesis or check. Do not repeat the same attempt without a changed condition or reason to expect new information.
- Respect the stopping conditions agreed during the interview. When a line stops producing useful evidence, record what was tried and move to independent authorized work if any remains. Otherwise leave a recoverable state and report the blocker.
- Track elapsed time or usage only through available measurements. If a requested token or cost budget cannot be measured reliably, disclose that before the run and agree on an observable alternative; do not claim precise budget enforcement from estimates.
- When waiting for an external event is within scope, use the product's supported wait or monitoring mechanism. Avoid frequent unchanged polling. Scheduling future execution requires the appropriate mechanism and authorization; instructions in this file do not create a wake-up or expand remote-write permissions.
- On reaching the primary objective, follow the agreed completion policy. Stop unless follow-up work was explicitly authorized, and keep any continuation inside its scope and remaining budget. Do not search for extra work just to fill the night.

Good additional-work priorities are root-cause corrections, less code or branching, fewer dependencies, faster execution, fewer errors, fewer user steps, stronger core-journey reliability, or a business metric already available in the local evidence.

Do not claim that cleanliness or architecture improved without a measure. Useful measures may include lines or branches removed, duplicated paths removed, public surface reduced, execution time, error count, user steps, critical scenarios covered, or an agreed product metric.

## Dependencies

Follow the interview's explicit dependency policy. When the interview did not authorize new dependencies, add none. Never install globally. Use the existing package manager and lockfile. Do not use packages requiring accounts, secrets, API keys, or paid services unless the user authorized that exact dependency before execution.

## Blocked work

- Leave the repository valid and recoverable.
- Record the blocker and evidence.
- Continue with independent measurable work inside scope.
- Stop early when no useful unblocked work remains.

## Final report

Keep it concise:

- Result reached.
- Metrics before and after.
- Local commits created.
- Attempts discarded or reverted.
- Risks and remaining work.
- Steps for the user to verify.
- Actual elapsed work and any interruption or environment limit. Never imply eight hours elapsed when they did not.
