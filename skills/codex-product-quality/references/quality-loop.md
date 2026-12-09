# Product-quality loop

Read the section needed for the current decision. Ordinary campaigns use one existing compact state document; sustained or multi-owner work may use [expanded state](#expanded-state). Only explicitly requested or resumed `dispatcher_only` work uses [strict mode](#strict-mode).

## Sources and observation

Use current requirements, API/domain contracts, and accepted scenarios for intended behavior. Check a design's revision/date, scope, and currency. A stale design cannot justify removing a confirmed feature: use `stale_design`; an undecided target remains `missing_decision` or `unknown`. Reuse applicable requirements and accepted preferences while current.

Select an available permitted observation that can establish the criterion. Record scenario, data, revision/time, and conditions where available. Separate browser observation, code evidence, requirements, and unknowns. A mock establishes only its controlled scenario, not backend integration; a browser failure does not turn source review into visual acceptance.

For geometric comparisons, use observed CSS viewport, DPR, scenario, and data; a PNG's dimensions/name does not establish viewport. Unknown parameters remain `null`; avoid exact comparisons under unestablished conditions. Follow the [web verification tool choice](../../codex-web-verification/SKILL.md) when browser evidence is needed. Existing fixtures/screenshots are useful only for the criteria they establish.

## Select a batch

Turn a user's observation into a checkable hypothesis. Inspect related surfaces only as needed to establish the issue's scope; observation does not authorize product-wide changes. Establish a claimed cause with sufficient discriminating evidence; otherwise retain the hypothesis and route needed diagnosis.

Select one coherent user flow or related defect class. In existing state record finding IDs, expected/source, states/sizes, allowed changes, verification evidence, and related blockers. Retain a blocker when narrowing a batch. A necessary scope adjustment must fit existing authorization; independent ideas remain candidates.

Make reversible local decisions from accepted criteria and evidence. Keep new aesthetic preferences as proposals. Ask only for missing decisions that affect the outcome, after completing independent authorized work. In ordinary mode root can inspect evidence and ask a concise question directly. Preserve the user's answer as a new source with its original wording.

## Execution and acceptance

`observe_only` permits observation and assigned analysis artifacts; `improve` permits the selected implementation within scope. Use direct execution or useful bounded delegation under [ordinary routing](../../codex-orchestration-pact/SKILL.md#portable-route-table). Architecture or decomposition is needed only for an unresolved technical decision or independent-work/write-ownership graph. Reuse an existing valid plan.

Use one writer for campaign state. If a separate `quality_owner` role is assigned, it owns subject state and batch definition within its assignment, while assigned implementers edit the product; it does not approve its own work or spawn workers. That role is optional for a small ordinary campaign.

Every completed improvement batch receives one independent acceptance. For observation-only work, follow the task/project acceptance criteria. The independent reviewer gathers current evidence against the same criteria. Required browser behavior uses [web verification](../../codex-web-verification/SKILL.md) independently. A qualified integration reviewer can cover a named cross-part/security criterion instead of a duplicate ordinary review; add another review only for an uncovered criterion. Author completion, observation, and independent approval remain distinct facts.

Changed material inputs invalidate only dependent conclusions. Reuse sufficient current evidence for unaffected criteria, retaining its source/revision. Existing permitted checks are subject to the [core verification rules](../../codex-orchestration-pact/references/core-contract.md); a campaign is not permission to build process infrastructure.

## State and stopping

Keep one existing document with original goal/reference, permission/scope, current batch, compact findings/decisions, evidence links, done/remaining work, constraints, and next step. Record confirmed preferences and criteria there unless their volume or lifetime warrants separate documents. One designated writer updates it; handoffs transfer ownership without concurrent writes.

After acceptance, update the observed result and remaining uncertainties. One accepted batch and checkpoint is the default for open-ended work, not a cap on necessary corrections. Continue further batches when authorized. Do not require a budget when none was set; preserve explicit limits and leave unobservable values unknown.

Stop the dependent part at an explicit limit, required decision, demonstrated blocker, or handoff. Save current state and continue independent authorized work. Accepted batch is not completed campaign; insufficient observation is not evidence of no defects. Unverified work never receives `approved`.

## Expanded state

Use separate records only when sustained work, multiple owners, or evidence volume makes the compact document insufficient. Reuse existing locations; the following are optional compatible paths under `task_root`:

- `quality/state.yaml` from [quality-state](templates/quality-state.yaml): subject state and references.
- `quality/inventory.yaml`, `quality/findings.yaml`, `quality/current-batch.md`, `quality/decisions.md`, and `quality/evidence/`: separate only the records the campaign needs.
- [Charter](templates/charter.md) and [preferences](templates/preferences.md): durable accepted criteria/preferences when they need separate lifetimes.

A designated `quality_owner` writes shared current records; other agents return evidence to that owner. Preserve earlier evidence/iterations by link. When replacing state files, use a same-directory temporary file and atomic replacement. Expanded records do not activate strict dispatch.

## Strict mode

Enter only for an explicit strict request or a checkpoint showing active `dispatcher_only`. Read [long orchestration](../../codex-long-orchestration/SKILL.md) and its applicable [dispatcher contract](../../codex-long-orchestration/references/dispatcher-mode.md). Their process-only routing, subject-artifact read restrictions, role report/envelope contracts, and resource/queue rules apply only here.

Subject owners formulate their tasks and batches from original source text/references and dependency artifacts. One designated owner writes quality records; root alone writes process state. Do not duplicate subject content into process state. Preserve established explicit limits and active reservations without treating one shared remainder as each branch's budget.

On interruption or handoff use [continuity](../../codex-long-orchestration/references/continuity.md), retaining queue, active handles, reservations, evidence references, and next subject step. Resume from actual state; no new permission is required for already authorized batches.
