# Assignment report

## Compact receipts

Ordinary direct and delegated work returns concise inline results unless the task needs a file. Independent review alone does not require the canonical schema.

| Result | Include |
|---|---|
| Source lookup | Fact/rule, primary location, relevant scope/conditions and material gaps. |
| Implementation | Outcome, significant changes, actual verification and remaining risk. |
| Review | Reviewed revision/scope, verdict, evidence and actionable findings: location, violated criterion, consequence and correction. |
| Decision | Selected option, decisive evidence, relevant trade-off and reconsideration condition. |

Keep bulky material addressable instead of repeating it. A dependent owner checks the inputs needed for its decision. A reviewer independently checks original criteria and actual changes; an author's summary or passing lint is evidence only for what it establishes. Unverified required criteria prevent approval.

## User-facing files

Apply the [core language and output contract](../core-contract.md#output-and-language). Direct chat follows the user; authored files, documentation and inter-agent artifacts use concise English unless explicitly requested otherwise. Preserve original quotations and product locale. A file should explain its result, not dump an internal schema. Reuse suitable deliverables instead of duplicating reports.

Only strict root forwards prepared `user_artifacts` references without reading their contents. Ordinary coordination may synthesize the final answer from inspected results and evidence.

## Canonical report

Use this full schema for explicitly formal acceptance, a requested structured report or strict work. A file is required only when assigned or in strict mode; otherwise a requested formal report can be inline.

```yaml
status: completed
changed_files: []
checks: []
result:
  assignment:
    id: A01
    attempt: 1
    goal_version: 1
    snapshot: null
  accepts: null
  evidence: []
  findings: []
risks: []
next_action: null
```

Retain exactly these six top-level keys. Put source references, coverage and material scope decisions in existing `result` fields. `assignment` identifies this report. Its `snapshot` is required for import, cross-tree transfer, parallel writing, release, security, either strict whole-task delivery route or an assignment that requires it.

For strict work, apply [requirement coverage](../request-intake.md#requirement-coverage). Keep the source checkpoint and source-to-requirement-to-assignment-to-evidence mapping in `result`. Record the actual scope of bounded work. Both owner completion and independent whole-task acceptance record `result.coverage.scope: whole_task`, the current complete source checkpoint, exact deliverables and evidence for every required criterion, including relevant unchanged behavior, integration and required scoped approvals. Expose only the corresponding [delivery metadata](../../../codex-long-orchestration/references/templates/envelope.md#delivery-gate) in the envelope.

Only an independent reviewer or integration reviewer may return `approved`. `completed` records the owner's finished work without independent approval. Unverified required criteria prevent both a whole-task completion claim and approval. Report unresolved gaps with the actual status and next action.

`result.accepts` is null outside approval. Approval accepts either the existing single object with `assignment_id`, `attempt`, `goal_version` and `snapshot` when required, or a nonempty list of those objects. Every list item requires a nonblank `snapshot`. Each item identifies a distinct foreign result; none may accept the reviewer itself. Unchanged valid approval survives unrelated changes; corrections require checking the changed result and affected dependencies.

Each check records a nonblank command, `execution_status: checked | not_run | unable_to_verify`, and `result: passed | failed | null`. An unrun check has `result: null` and a nonblank reason. Preserve primary evidence and inspected scope under `result`; group homogeneous criteria only when coverage stays clear.

Strict owners write the report atomically at the assigned `artifact_path` and return only its [envelope](../../../codex-long-orchestration/references/templates/envelope.md). The reporting owner and any required reviewer check report/evidence correlation. Strict root validates routing metadata without opening this report. Do not emit a duplicate full copy.

Completed strict reports are immutable. Put corrections in a new identified attempt and artifact, refresh affected coverage and obtain any required approval. Preserve previously accepted evidence at its original path. Current process and campaign state remain mutable under their own ownership rules.
