# Dispatcher envelope

Use only in `dispatcher_only`. Carry process metadata and references only. Keep summaries, criteria, findings and evidence in the subject reports. Root validates identity, native sender, path safety and permitted transitions.

```yaml
status: completed
artifact: reports/A01.yaml
user_artifacts: []
assignment_id: A01
attempt: 1
profile: developer
goal_version: 1
snapshot: S1
plan_revision: P1
accepts: null
next_transitions:
  - profile: reviewer
    assignment_id: R01
    attempt: 1
    assignment_path: assignments/R01.yaml
    plan_revision: P1
    input_revision: G1
    depends_on:
      - assignment_id: A01
        attempt: 1
        goal_version: 1
        required_status: completed
        snapshot: S1
    resource_claims:
      - resource_id: snapshot-S1
        access: read
invalidated_assignments: []
```

## Correlation and transitions

`artifact` references the canonical report. Optional `user_artifacts` contains ready deliverable paths only; omission does not erase earlier references. Authors apply the core output/language rule; required review covers the delivered version. Strict root forwards paths without opening files.

Each transition names a permitted profile, assignment/attempt and existing assignment path. Parallel scheduling also needs input/plan revision, dependency gates and resource claims. `depends_on` binds the exact producer, attempt, goal version, required `completed | approved` status and snapshot; an unknown future snapshot stays pending until bound to its matching receipt. An approval gate matches independent acceptance of that same producer result.

`resource_claims` uses stable resource IDs and `access: read | write`; an empty list explicitly declares no shared claim. Omission means unknown, not proven independence. Optional owner-supplied `priority` orders competing work; otherwise preserve queue order. Subject owners determine scope, conflicts and invalidations; root applies their process projection.

`invalidated_assignments` identifies affected IDs/attempts under the revised plan. Preserve unaffected work and confirm cancellation before releasing resources. Empty `next_transitions` does not clear the rest of the queue. See [legacy transitions](../extended-tracking.md#legacy-transitions) for singular and path-only forms.

For `approved`, `accepts` retains the legacy `<assignment_id>/<attempt>` string, with `@<snapshot>` where required, or a nonempty list for a packet. Other statuses use null. The reviewer checks exact full-report correlation; stale or duplicate receipts cannot approve another result.

## Source checkpoints

Only the assigned source owner confirms capture under [strict intake](../../../codex-orchestration-pact/references/request-intake.md#strict-intake). Its completed capture envelope includes `source_checkpoint` with `artifact` (this immutable capture report), `goal_version`, `through_input` (the latest captured input ID), ordered `request_sources` and `coverage: complete | partial`. The full report records source accuracy, the known history boundary and gaps. Root validates the sender/assignment/attempt and matches the captured input boundary against its pending input identities before recording the receipt.

Later envelopes may reference that same checkpoint, without changing its fields. A checkpoint predating a known pending input is not current. Partial coverage releases only the owner's explicitly identified unaffected transitions; unresolved source-dependent work stays blocked. Omission preserves the recorded checkpoint but never confirms a pending input. Capture completion does not establish requirement coverage or independent acceptance.

## Delivery gate

Only the assigned source owner may supply `delivery_gate` under the [coverage rule](../../../codex-orchestration-pact/references/request-intake.md#requirement-coverage). Bind it to the envelope's current complete `source_checkpoint`, `goal_version` and `plan_revision`. Name the assignment and attempt responsible for the final receipt. For example, a standalone research report with no required reviews can use:

```yaml
delivery_gate:
  required_status: completed
  assignment_id: A01
  attempt: 1
  depends_on: []
```

Use `required_status: approved` for independent whole-task acceptance. List required predecessor results and separate scoped approvals in `depends_on` using the [transition bindings](#correlation-and-transitions) above. An explicit empty list means none. A final review covering a scoped criterion needs no dependency on itself. Check these dependencies at delivery so an author can submit work for review before all approvals arrive.

For each `approved` dependency, also bind `review_assignment: <assignment_id>/<attempt>` to the designated independent review. Match its recorded approval and `accepts` to the exact producer, attempt, goal version and snapshot. If `R01/1` and `R02/1` check different required criteria on `A01/1@S1`, require both receipts. Missing, ambiguous or invalidated bindings block delivery, including after resume.

Root matches the final sender, assignment, attempt, required status, source checkpoint, goal and plan revisions, exact result snapshots and deliverable references to the recorded work. Require every listed dependency. A partial checkpoint, pending input, changed result or conflicting metadata holds delivery until reconciled. A missing gate never permits owner-only delivery. Preserve valid [legacy whole-task approvals](#whole-task-acceptance).

### Owner completion

Only an explicit `completed` gate permits the designated owner to issue a final receipt with `status: completed`, `completion_scope: whole_task`, a nonblank `snapshot` identifying the delivered result, and `accepts: null`. Omit `acceptance_scope`. The owner's report must establish full coverage. Ordinary completion, individual approvals and capture receipts alone cannot close the task. Owner completion never satisfies an approval dependency.

## Whole-task acceptance

Only an independent review with `status: approved` may add `acceptance_scope: whole_task`. It includes the current complete `source_checkpoint` above, matches its `goal_version`, and binds `accepts` to the exact delivered foreign result with a nonblank snapshot. Its canonical report records whole-task requirement coverage. A missing scope denotes only the assigned review scope; it cannot authorize final delivery by itself.

An existing whole-task approval for the current checkpoint and exact result remains valid without a new gate or duplicate review. Reuse unaffected evidence after a change and refresh the affected coverage under the current [delivery gate](#delivery-gate).

## Blockers and signals

A `status: running` checkpoint can flag a material stall or drift without completing a dependency. The dispatcher follows the [owner correction rule](../dispatcher-mode.md#progress-and-interruption). See [extended tracking](../extended-tracking.md#blockers-and-signals) for optional signal and blocker fields.

## Optional progress

Use [progress and stream fields](../extended-tracking.md#progress-and-streams) only when requested or already needed by the active strict workflow.
