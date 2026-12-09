---
name: codex-long-orchestration
description: Run an explicitly requested strict dispatcher_only workflow or resume an active strict task with durable state and independent acceptance.
---

# Long orchestration

Use only for explicit strict dispatch or continuation of an active `dispatcher_only` task. Length, file count, parallel work and ordinary continuity do not activate this mode. Apply the [core contract](../codex-orchestration-pact/references/core-contract.md), reusing it while current.

## Strict workflow

1. Read the [dispatcher contract](references/dispatcher-mode.md). Root forwards original sources and routing metadata; subject owners prepare and execute bounded assignments. Root does not read or summarize subject files/results.
2. Reuse ready assignments. Read [parallel execution](../codex-orchestration-pact/references/parallel-execution.md) only for dependency/resource scheduling; use the actual client capacity.
3. Subject roles write their assigned [canonical reports](../codex-orchestration-pact/references/templates/report.md#canonical-report) atomically and return compact [envelopes](references/templates/envelope.md). The developer integrates; a separate reviewer accepts stable results against original criteria and permitted evidence.
4. Root maintains one current [process state](references/templates/state.md), correlates native completion and releases dependency-ready work. Return defects to the existing owner and reviewer; preserve unaffected accepted evidence.
5. Use [continuity](references/continuity.md) when pausing or resuming. Reconcile active work before relaunching anything. An unavailable required capability is an exact blocker for affected work.

Prepare user deliverables under the core language/output rule. Strict root forwards ready references through `user_artifacts` without opening their contents. Keep task progress factual; detailed percentages and stream aggregates are optional. Existing schema fields remain supported without creating new mandatory bookkeeping.
