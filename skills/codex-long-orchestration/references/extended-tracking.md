# Extended dispatcher tracking

Use the applicable section when detailed tracking is requested or needed in strict work, an explicit user limit applies, or a legacy transition appears. The [state](templates/state.md) and [envelope](templates/envelope.md) retain these fields even when their examples omit them. Missing optional telemetry remains unknown and does not block ready work. Keep applicable values across handoffs without repeating work to populate missing data.

## Progress and streams

`completion` is the current plan owner's task aggregate with `plan_revision`, nonnegative `confirmed_weight` and positive `total_weight`. Confirmed weight cannot exceed total weight. Replace the aggregate on update. A changed denominator requires a new revision. Count required review and delivery only when confirmed. An unavailable estimate may be omitted or represented by null.

`stream_id` identifies one executable subtask across handoffs. `stream_owner` names the progress owner as `<assignment_id>/<attempt>`. Both fields may also appear in transition descriptors. `stream_completion` uses the same aggregate fields as `completion`. Root accepts updates only from the designated owner and retains the latest valid estimate when a supporting role returns null. State keeps the latest valid task aggregate in `completion`, stream data in `streams` and the current signal in `process_signal`.

`stream_status` is `pending`, `running`, `waiting`, `paused`, `blocked` or `completed`. A launched unfinished stream stays active through handoff, review and correction. The owner marks it complete after confirming the required outcome, review and delivery. Aggregation assignments may use null stream fields. A missing legacy mapping remains unknown until needed.

## Cost and explicit limits

State `cost` records known usage and any explicit user limit. Existing fields include `authority`, `limit`, `cumulative` (`tokens_spent`, `subject_assignments`, `continuations`), `increments`, and `launch_set` (`id`, `known_remaining`, `reservations`). When `cost` is present without a user limit, use `limit: not_set` without asking for a budget. Represent unknown usage or reserves as `unknown`. Keep `authority: not_set` when no authority is set.

Apply each identified `increments` entry to `cumulative` once. Under an explicit user limit, schedule with the common known remainder and active reservations across branches. Carry active reservations into a new `launch_set`. Use available usage data without adding a collector or meter.

## Blockers and signals

When using envelope blocker fields, preserve the existing `finding_id` across retries. Set `progress` to `confirmed`, `none` or `unknown`. For `none` or `unknown`, provide nonblank `no_progress.missing_input` and `no_progress.next_check` using process identifiers or actions. Subject diagnosis stays in the report. For a non-blocker, any emitted blocker fields are null.

`process_signal` accepts `on_track`, `stalled`, `repeated_action`, `excessive_verification`, `plan_drift`, `goal_drift`, `unknown` or null. A checkpoint suffices for a material signal.

If state already tracks a blocker counter, retain the `blockers` entry with stable `finding_id`, the existing `criterion`, last `progress` and `no_progress`. `none` or `unknown` increments `consecutive_without_confirmed_progress`. `confirmed` resets it. Duplicate receipts leave it unchanged. Two consecutive unconfirmed attempts trigger a bounded correction by the current decision owner. A material stall or drift can trigger correction earlier under the [dispatcher contract](dispatcher-mode.md#progress-and-interruption). Root records the owner-prepared transition.

## Legacy transitions

In state or an envelope, normalize singular `next_transition` to a zero- or one-item `next_transitions` queue. If both forms appear, require agreement. Use a path-only descriptor only when it matches known routing fields. Otherwise request the missing fields from its owner before treating the transition as ready.
