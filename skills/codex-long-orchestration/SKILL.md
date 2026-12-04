---
name: codex-long-orchestration
description: Run explicit strict dispatcher workflows with durable state, role-owned reports, and independent acceptance.
---

# Long orchestration

Use `dispatcher_only` only for an explicit strict dispatcher or a resumed strict workflow. File count, a normal fix/review pair, ordinary stages and continuity do not activate it.

Prioritize depth, completeness and result quality over speed and token savings within the authorized scope and execution limits.

**Mandatory:** preserve the [dispatcher invariant](../codex-orchestration-pact/SKILL.md#dispatcher-invariant). A task retold by the dispatcher accumulates distortions at successive relays. At every stage root forwards only a role, basic instruction, original text verbatim or its exact reference, and task/assignment/dependency identifiers. Root reads no subject file, prepared assignment or agent report, including excerpts or summaries, and never formulates or changes the task. No fallback or recovery waives this boundary.

Root launches permitted ready roles under [Parallel execution](../codex-orchestration-pact/references/parallel-execution.md), waits for native completion, checks routing metadata and runtime sender, and records its own compact state. Subject owners independently find primary requirements and predecessor reports, formulate and record their own working tasks, decide subject scope, and prepare needed assignments or revisions. A ready specification goes directly to its executor; architect handles real technical decisions, and decomposer prepares missing execution dependencies and ownership only when useful. Reuse existing assignments and graphs.

Use [Project requirements](../codex-orchestration-pact/SKILL.md#project-requirements) in each subject role before dependent decisions. The scout collects unknown or scattered rules when needed; later roles find its result themselves. Root does not transfer selected rules. Honor the [verification-means rule](../codex-orchestration-pact/SKILL.md#general-rule-for-verification-means); excluded checks remain unrun and completion is not independent approval.

Subject owners apply the common [packet boundaries](../codex-orchestration-pact/SKILL.md#scope-and-profiles), [source/context recovery](../codex-orchestration-pact/SKILL.md#context) and [acceptance evidence](../codex-orchestration-pact/SKILL.md#execution-and-acceptance). Decompose work into packets small enough for thorough implementation and verification, keeping real dependencies and integration ownership explicit. Subject owners retain responsibility for their results through delegation. Root stays responsible for coordinating the workflow through independent acceptance and required delivery using process receipts.

Roles atomically write their own full reports and return only compact routing envelopes. Measure completion by confirmed acceptance criteria. The independent reviewer assesses the full scoped result, including relevant unchanged parts, against the original requirements and any ordered corrections, and checks source currency, dependencies, report correlation and foreign evidence before accepting a stable result.

Return defects to their subject owner and have the assigned independent reviewer recheck corrections and affected dependencies until all applicable criteria are confirmed or an exact blocker is recorded. If that reviewer is unavailable, use [continuity](references/continuity.md) to resume with a permitted independent replacement when a safe transition is available. Preserve each independent subtask's stream ID and current evidence through review, corrections and recovery. Record missing criteria and supporting observations in the existing reports.

Root checks the envelope without opening any referenced artifact. Routing metadata identifies queued roles, assignments, dependency gates and resource claims without requiring root to inspect a file; use the [dispatcher mode](references/dispatcher-mode.md) and [envelope](references/templates/envelope.md) contract. Completed dependencies unlock their own successors, including that stream's review, while unrelated streams continue.

Subject authors and required reviewers apply the [user-facing Markdown contract](../codex-communication-pact/SKILL.md#user-facing-markdown) before delivering any prepared question, update, report or final answer. Keep the canonical internal report separate from the readable user-facing explanation. Return ready file paths through the envelope's optional `user_artifacts`; root forwards those references without reading or editing the files.

Root keeps one current process state with pending transitions, active handles, resource reservations and dependency/acceptance receipts. On resume reconcile native activity, then continue permitted ready work without reissuing active or accepted assignments. Apply [Progress and efficiency](../codex-orchestration-pact/SKILL.md#progress-and-efficiency): report whole-task completion, active subtask streams and each stream's completion from owner-confirmed metadata; route stalls, repetition, excessive verification and plan/goal drift to the existing decision owner while work is active. Keep only current process fields and prepared transition references; recovery preserves the dispatcher invariant. A missing role, artifact access or safe transition is an exact checkpoint for affected work, not expanded authority. Keep generated process prose concise English and preserve exact source wording and machine values.
