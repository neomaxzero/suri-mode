# Performance and diagnostics

Distinguish a diagnosis, a requested performance fix, and sustained optimization. Use [Prove the Cause](../skills/principle-prove-the-cause/SKILL.md) for causal claims and its approval gate when uncertainty is material or impact is high.

## Diagnose the actual workload

- Identify the affected user journey, workload, runtime, and relevant source version. For supplied profiles or traces, inspect the artifact first; capture again only if a material gap requires it.
- Use the signal that can answer the question: CPU samples, allocation or retention evidence, network timing, or a focused trace. Parse large artifacts selectively with existing tools; neither a database conversion nor a subagent is mandatory.
- Map the expensive path or retained object to source when possible. Distinguish a hot frame, a plausible mechanism, and a demonstrated cause. Missing symbols or an unrepresentative capture limit the conclusion; a before/after difference alone does not prove causation.
- Prefer non-mutating observation. Temporary instrumentation must stay within authorized scope and its overhead must be considered. A diagnosis request does not authorize hot-patching a live service, changing production data, or implementing a fix.
- Explain unfamiliar backend or infrastructure guarantees with the concrete failure mode and tradeoff. Return the finding, supporting artifact, uncertainty, and next useful check rather than a speculative redesign.

## Fix or optimize with measurements

- Establish a representative baseline and a repeatable measurement before a performance claim. Use enough samples to distinguish the effect from noise. Keep workload and conditions comparable; changed measurement methods require a new comparable baseline.
- Choose a hypothesis from observed cost, not a generic optimization checklist. Consider removing unnecessary work, reducing input, batching, caching, or scheduling only where the evidence fits. Caching needs an invalidation rule; extra concurrency or duplicate requests need justified resource and correctness costs.
- Apply one meaningful experiment at a time and verify required behavior. Keep a gain only when it exceeds relevant noise without breaking correctness or adding unjustified complexity. Discard only the experiment's changes, preserving unrelated user work.
- For sustained optimization, agree the target and stopping limits, and keep a concise attempt record in the existing [decision trail](decision-trail.md). Reuse failed-attempt evidence instead of cycling through the same ideas. Do not require a minimum number of attempts after success.
- Stop at the agreed target or limit, or report when remaining ideas do not justify their cost. Never lower the target to claim success. An unchanged performance result may support a separately authorized simplification, but is not a performance win.
- Report baseline, final measurement, relevant conditions, behavior checks, and remaining uncertainty. Follow normal commit permissions; an accepted experiment does not automatically authorize a commit or PR.
