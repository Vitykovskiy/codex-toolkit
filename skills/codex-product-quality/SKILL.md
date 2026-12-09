---
name: "codex-product-quality"
description: "Run an explicitly requested product-quality campaign or authorized selection of subsequent improvement batches. Generic optimization and a known local fix use their task-specific workflow."
---

# Product-quality campaign

## Entry and inputs

Activate for an explicit campaign request or permission to select subsequent batches, including ordinary natural-language requests. Establish the original goal, scope, `observe_only` or `improve`, sourced acceptance criteria, available product/design evidence, existing state, and any explicit limits. Apply the [core contract](../codex-orchestration-pact/references/core-contract.md); reuse it and requirements when already current.

An open campaign defaults to **one bounded batch and a checkpoint**. Continue multiple batches when already authorized. A ready specification, file count, or the word "improve" does not require a campaign or strict dispatch.

## Ordinary flow

1. Observe enough of the authorized surface to identify consequential gaps. Keep `expected` and its current source separate from `observed` and evidence. A stale design is not authority to remove a confirmed feature; unknown preferences remain proposals.
2. Select one coherent batch with scope, criteria, affected states/sizes, and verification evidence. Preserve related blockers. `observe_only` produces analysis; `improve` permits changes within the granted scope.
3. Execute directly or delegate only useful independent work under the [ordinary route](../codex-orchestration-pact/SKILL.md#portable-route-table). Root may read subject files and results. One designated state owner writes the existing compact campaign document; no separate quality-owner agent or registry set is required for a small campaign.
4. Verify applicable criteria. Every completed improvement batch needs one independent acceptance; for observation-only work follow the task/project acceptance criteria. The author/state owner cannot independently approve their own work. One sufficient acceptance covers its criteria. Recheck only results affected by new inputs or corrections.
5. Update that document with goal, permission, batch, findings/decisions, evidence, done/remaining work, limitations, and next step. Distinguish accepted batch, completed implementation, and unfinished campaign.

## Load when needed

| Condition | Reference or procedure |
|---|---|
| Selecting a batch, resolving evidence, or resuming state | [Quality loop](references/quality-loop.md), relevant section |
| Recording findings | [Finding schema](references/finding-schema.md); use the existing record |
| Describing behavior / editing web behavior / browser acceptance | [UI analysis](../codex-ui-analysis-pact/SKILL.md) / [Web implementation](../codex-web-implementation/SKILL.md) / [Web verification](../codex-web-verification/SKILL.md), respectively |
| Assessing visual quality | Applicable [design criteria](../codex-design-pact/references/design-quality.md#result-criteria) |
| Sustained or multi-owner campaign needs separate records | [Expanded state](references/quality-loop.md#expanded-state) and its templates |
| Explicit strict request or resumed `dispatcher_only` campaign | [Strict mode](references/quality-loop.md#strict-mode); only this route loads long orchestration |

## Completion or blockage

Return the batch outcome, evidence, remaining criteria, and next step. Name the exact missing source, tool, data, or permission. Unavailable browser evidence stays `unable_to_verify` with `result: null`; source review or mocks do not establish runtime/server integration. Continue independent authorized work and preserve state when a limit, decision, or blocker stops the dependent part.
