---
name: codex-long-orchestration
description: Run an explicitly requested strict dispatcher_only workflow or resume an active strict task with durable state, full requirement coverage and conditional whole-task review.
---

# Long orchestration

Use only for explicit strict dispatch or continuation of an active `dispatcher_only` task. Length, file count, parallel work and ordinary continuity do not activate this mode. Apply the [core contract](../codex-orchestration-pact/references/core-contract.md), reusing it while current.

## Strict workflow

1. Read the [dispatcher contract](references/dispatcher-mode.md). Apply [strict source capture and requirement coverage](../codex-orchestration-pact/references/request-intake.md#strict-intake) at start, on new inputs and whenever source currency is unconfirmed. Subject owners retain exact originals; root receives their checkpoint and routing metadata.
2. Reuse ready bounded assignments and current evidence. Select context under the dispatcher contract. Read [parallel execution](../codex-orchestration-pact/references/parallel-execution.md) only for dependency/resource scheduling; use the actual client capacity.
3. Subject roles write their assigned [canonical reports](../codex-orchestration-pact/references/templates/report.md#canonical-report) atomically and return compact [envelopes](references/templates/envelope.md). The developer integrates. Always verify full [requirement coverage](../codex-orchestration-pact/references/request-intake.md#requirement-coverage). Require independent whole-task acceptance only under that rule. Preserve required scoped reviews.
4. Root maintains one current [process state](references/templates/state.md), correlates native completion and releases dependency-ready work. Return defects to the owner and any required reviewer. Preserve unaffected evidence.
5. Use [continuity](references/continuity.md) when pausing or resuming. Reconcile active work before relaunching anything. An unavailable required capability is an exact blocker for affected work.

Prepare user deliverables under the core language/output rule. Once the [delivery gate](references/templates/envelope.md#delivery-gate) is satisfied, strict root forwards the matching `user_artifacts` references and actual status without opening their contents. Keep task progress factual. Read [extended tracking](references/extended-tracking.md) only for requested/needed progress detail, an explicit user limit, an existing blocker counter or legacy transitions. Compatible fields remain supported.
