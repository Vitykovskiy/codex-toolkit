# Parallel execution

Use when independent assignments can reduce waiting. Apply the [core contract](core-contract.md), preserve one owner per outcome and keep a flat coordinator-to-subject topology. Parallelism does not activate strict mode or expand task authority.

## Assignments and ownership

Reuse ready assignments. The ordinary coordinator may prepare them; an architect resolves material technical decisions and may also prepare assignments. Use decomposer only for a missing execution graph or write ownership. Keep connected steps together when splitting them would duplicate context or create conflicting changes.

Each assignment identifies its outcome, original sources, scope, permitted writes/checks, dependencies, required completion or approval and stopping condition. Name the developer responsible for integration. Identify shared resources as well as files: Git index/refs, generated outputs, build directories, ports and mutable external state can conflict. Different files alone do not establish independence.

Ordinary coordination keeps this information in existing context or task artifacts and may read results and evidence. Strict root receives only owner-prepared routing descriptors, dependency gates, snapshot references and resource identifiers; subject scope and evidence stay with owners.

## Ready work and capacity

Launch only when the assignment's own dependencies are satisfied, inputs are stable enough for its work, resources do not conflict and the client has capacity. A producer's `completed` result may feed its reviewer; a required approval gate needs independent acceptance of that same result. Do not wait for unrelated branches.

Use actual client capacity and explicit user limits. Add no fixed writer cap, user-budget questionnaire, reporting agent or polling loop. Reserve identity and shared resources before launch; attach the native handle when available. A failed or cancelled launch releases claims only after confirming that no worker remains able to write. Serialize conflicting work or use suitable isolated contexts.

Use native completion or blocking waits, correlate results with their assignment and input revision, and process terminal events once. Reuse a suitable owner for narrow follow-up; a different responsibility may need a new context. A capacity refusal leaves useful work queued until capacity changes.

## Integration and acceptance

The developer integrates implementation and resolves authorized conflicts. Reviewers inspect stable identified results without repairing the work they accept. Ordinary review identifies the revision/scope inline; formal or strict review uses the [report contract](templates/report.md). Add a separate integration assignment only when integration requires real work.

Use one sufficient independent review per reviewable outcome. A named shared integration or security criterion may need an integration reviewer; its coverage can replace ordinary review. Add another review only for a specific uncovered criterion. Approval of components does not automatically approve a changed integrated result.

## Revision and recovery

When sources, dependencies or scope change, identify affected assignments and evidence, stop conflicting/dependent work as needed and preserve unaffected results. A cancellation request is not confirmed termination. Stale results cannot unlock revised dependencies.

On resume reconcile existing native activity before launching replacements. Restore only the needed queue, accepted results and resource ownership; retain exact blockers for ambiguous activity. Ordinary continuity needs no strict schema. Explicit/resumed strict workflows use [envelope](../../codex-long-orchestration/references/templates/envelope.md) and [state](../../codex-long-orchestration/references/templates/state.md); strict root applies owner-supplied revisions without reading subject artifacts. No new scheduler or verification infrastructure is authorized.
