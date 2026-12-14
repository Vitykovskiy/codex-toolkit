# Dispatcher state

Only strict root atomically maintains one current `state.md` in the task root. Store process fields and original source references; subject assignments, reports and evidence remain at their referenced locations. This is current state, not a full event log.

```yaml
version: 1
mode: dispatcher_only
goal_path: goal.md
request_sources: [sources/U001.md]
plan_revision: null
active_assignments: []
next_transitions: []
completed_assignments: []
accepted_results: []
invalidated_assignments: []
resource_reservations: []
checkpoint: null
```

## Activity and acceptance

`next_transitions` holds ready/waiting routing descriptors from [envelopes](envelope.md). `active_assignments` retains ID/attempt, launch revision, input snapshots, native handle and status. `completed_assignments` records matching receipts and report paths; `accepted_results` records exact independent acceptance. File existence alone proves none of these.

Reserve assignment identity and shared resources before launch; bind the native handle afterward. Release reservations only after confirmed completion/termination. Reconcile recorded activity on resume before relaunching. Match receipts against each assignment's launch revision: a newer overall plan does not invalidate unrelated work. Apply owner-issued `invalidated_assignments` only to affected IDs/attempts. A stale or duplicate receipt cannot unlock a successor twice.

Continue each ready branch when its own dependencies and resources allow it. Missing required identity or ambiguous activity blocks only affected/conflicting work. Root uses process fields; subject owners verify source currency and evidence.

## Source and delivery gates

Keep pending user input identities and the latest confirmed [source checkpoint](envelope.md#source-checkpoints) with its owner receipt in the existing `checkpoint` metadata; retain unrelated checkpoint data. Update `request_sources` and the goal reference from the owner's projection, preserving source order. A known pending input or an unconfirmed history boundary holds affected transitions until reconciled. A legacy checkpoint without source confirmation remains unconfirmed; restore the needed source receipt through its owner rather than treating missing metadata as success.

Keep the source owner's [delivery gate](envelope.md#delivery-gate) and its source and plan bindings in `checkpoint` alongside the capture receipt. Retain whole-task completion in `completed_assignments` and only independent approvals in `accepted_results`. Preserve exact snapshots, deliverable references and each review assignment and attempt with its accepted results. Root checks the applicable receipt and dependencies without opening subject reports.

Preserve a current gate across unrelated updates. Invalidate stale bindings on a new input, affected revision or changed result. Recover any missing decision from the source owner before relying on owner completion. A still-valid legacy whole-task approval remains sufficient. A file, empty queue or progress percentage cannot authorize delivery.

## Optional progress and limits

A stage, material blocker and next transition suffice for routine updates. Use [extended tracking](../extended-tracking.md) for applicable progress, cost and existing blocker counters, including handling an explicit user limit.

## Compatibility and resume

Keep version 1 and the existing keys. Apply [legacy transition normalization](../extended-tracking.md#legacy-transitions) when needed. Missing fields remain unknown. Preserve active and accepted work and original request/correction order. Follow [continuity](../continuity.md) to restore the state needed for the next safe action.
