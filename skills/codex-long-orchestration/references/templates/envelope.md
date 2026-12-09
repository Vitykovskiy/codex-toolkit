# Dispatcher envelope

Use only in `dispatcher_only`. Carry process metadata and references, not task summaries, criteria, findings or report excerpts. Root validates identity, native sender, path safety and permitted transitions; the independent reviewer checks the full report and supporting evidence.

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
stream_id: null
stream_owner: null
stream_status: null
accepts: null
finding_id: null
progress: null
no_progress: null
completion: null
stream_completion: null
process_signal: null
next_transitions:
  - profile: reviewer
    assignment_id: R01
    attempt: 1
    assignment_path: assignments/R01.yaml
    plan_revision: P1
    stream_id: null
    stream_owner: null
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

`invalidated_assignments` identifies affected IDs/attempts under the revised plan. Preserve unaffected work and confirm cancellation before releasing resources. Empty `next_transitions` does not clear the rest of the queue. Legacy `next_transition` remains readable as zero/one transition; if both forms appear they must agree. A path-only transition is usable only with matching known routing fields, otherwise request those fields from its owner.

For `approved`, `accepts` retains the legacy `<assignment_id>/<attempt>` string, with `@<snapshot>` where required, or a nonempty list for a packet. Other statuses use null. The reviewer checks exact full-report correlation; stale or duplicate receipts cannot approve another result.

## Blockers and signals

A blocker may use its existing stable `finding_id` and `progress: confirmed | none | unknown`. For `none` or `unknown`, provide nonblank `no_progress.missing_input` and `no_progress.next_check` as process identifiers/actions; subject diagnosis remains in the report. Non-blockers use null blocker fields. Preserve an existing blocker ID across retries rather than hiding stalled work under a new name.

`process_signal` accepts `on_track`, `stalled`, `repeated_action`, `excessive_verification`, `plan_drift`, `goal_drift`, `unknown` or null. A meaningful `status: running` checkpoint may signal a problem but does not complete a dependency. No polling loop or duplicate report is required.

## Optional progress

Use detailed progress only when requested or already needed by the active strict workflow. Omitted fields remain unknown; do not require them to start ordinary or otherwise ready work.

`completion` is the current plan owner's task aggregate: `plan_revision`, nonnegative `confirmed_weight` and positive `total_weight`, with confirmed weight no greater than total. Replace the aggregate rather than adding receipts. A changed denominator requires a new revision. Required review and delivery count as complete only when confirmed. Missing data is null, never invented zero.

When stream tracking is used, `stream_id` identifies one executable subtask across role handoffs and `stream_owner` names its progress owner as `<assignment_id>/<attempt>`. `stream_completion` uses the same aggregate fields for that subtask. Root accepts updates only from the designated owner and preserves the latest valid estimate when a supporting role returns null.

`stream_status` is `pending`, `running`, `waiting`, `paused`, `blocked` or `completed`. A launched unfinished stream remains active through handoff, review and correction; assignment completion alone does not complete it. Aggregation assignments may use null stream fields. The owner confirms stream completion against its required outcome, review and delivery. Missing legacy mapping remains unknown until it matters; do not rerun accepted work to populate it.
