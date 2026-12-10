# Assignment and dispatch

Use when the bounds of a delegated result need clarification. A ready assignment is reused; writing another task file is not a stage.

## Ordinary coordination

The coordinator may prepare a bounded assignment and read its result. Include:

- Outcome and authorized scope, including write ownership when relevant.
- Exact original request/correction references and necessary source/dependency locations.
- Applicable constraints, acceptance criteria, permitted checks and stopping condition.
- Expected return: concise conclusion, addressable evidence, actual check status and gaps.

Explain why a separate context is useful only when unclear. Keep the original source distinct from the assignment; a summary does not replace it. The recipient verifies the primary material needed for its decisions and records only additional decisions or gaps, without obligatorily rewriting a sufficient task.

For parallel work, apply [resource ownership and dependency gates](../parallel-execution.md). Implementation integration belongs to developer; independent acceptance belongs to a different reviewer.

## Strict dispatch

Only `dispatcher_only` uses a reference-only launch:

```text
Role: reviewer. Perform the independent review assigned to this role.
Original request: sources/U001.md
Task root: <task_root>
Assignment: R01, attempt 1; assignments/R01.yaml
Dependencies: A01, reports/A01.yaml
```

A subject owner prepares assignment content, goal version, required snapshot, write-set, artifact path and permitted transitions. Root forwards references and routing metadata without opening the assignment. The recipient locates the original sources and needed predecessor artifacts, checks identity/currency and performs its bounded responsibility. Missing required access blocks only dependent work.

Identify the requirement IDs covered by the strict assignment and its current source checkpoint under [strict intake](../request-intake.md#strict-intake). The source capture/reconciliation assignment uses pending input IDs until it establishes that checkpoint. Reuse the existing mapping; a bounded assignment does not silently discard requirements outside its scope. Apply the strict dispatcher's [context selection](../../../codex-long-orchestration/references/dispatcher-mode.md#context-selection) rather than inheriting the whole conversation by default.

Ordinary results are inline unless a file is assigned or useful for continuity. Strict owners atomically write the [canonical report](report.md#canonical-report) and return only its [envelope](../../../codex-long-orchestration/references/templates/envelope.md). An author never independently approves its own result.
