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
completion: null
streams: {}
process_signal: null
cost:
  authority: not_set
  limit: not_set
  cumulative:
    tokens_spent: unknown
    subject_assignments: 0
    continuations: 0
  increments: []
  launch_set:
    id: null
    known_remaining: unknown
    reservations: []
blockers:
  - finding_id: F01
    criterion: A09
    progress: none
    consecutive_without_confirmed_progress: 1
    no_progress:
      missing_input: "Required verification result"
      next_check: "R01"
```

## Activity and acceptance

`next_transitions` holds ready/waiting routing descriptors from [envelopes](envelope.md). `active_assignments` retains ID/attempt, launch revision, input snapshots, native handle and status. `completed_assignments` records matching receipts and report paths; `accepted_results` records exact independent acceptance. File existence alone proves none of these.

Reserve assignment identity and shared resources before launch; bind the native handle afterward. Release reservations only after confirmed completion/termination. Reconcile recorded activity on resume before relaunching. Match receipts against each assignment's launch revision: a newer overall plan does not invalidate unrelated work. Apply owner-issued `invalidated_assignments` only to affected IDs/attempts. A stale or duplicate receipt cannot unlock a successor twice.

Continue each ready branch when its own dependencies and resources allow it. Missing required identity or ambiguous activity blocks only affected/conflicting work. Root uses process fields; subject owners verify source currency and evidence.

## Optional progress and limits

`completion`, `streams` and `process_signal` preserve the optional fields in the [envelope](envelope.md#optional-progress). Keep the latest valid owner-confirmed estimates across handoffs; null means unavailable. Do not create a new plan or repeat work merely to populate legacy missing fields. A stage/blocker/next-transition update is sufficient when detailed tracking is unnecessary.

`cost` preserves only known usage and an explicit user limit. With no limit, keep `limit: not_set` without asking for a budget. Unknown usage or reserves are `unknown`, not zero; missing optional telemetry does not block permitted work. If a limit exists, use the common known remainder and active reservations rather than giving every branch the full remainder. Apply each identified `increments` entry to `cumulative` once; a new `launch_set` does not erase active reservations. No collector or meter is introduced.

When an existing blocker counter is used, retain stable `finding_id`, last `progress` and `no_progress` fields. `none`/`unknown` increments `consecutive_without_confirmed_progress`; `confirmed` resets it; duplicate receipts do neither. Two consecutive unconfirmed attempts trigger a bounded correction by the current decision owner. A material stall or drift signal can trigger that correction earlier. Root records the prepared transition without interpreting subject diagnosis.

## Compatibility and resume

Keep version 1 and the existing keys. Normalize legacy `next_transition` to a zero/one-item queue. Missing fields remain unknown; restore only what the next safe action needs. Preserve active and accepted work, original request/correction order and optional existing progress/cost state. Strict root reads its state, not subject handoffs or reports. Use [continuity](../continuity.md) for the resume decision.
