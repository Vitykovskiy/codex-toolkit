# Request intake

Use when source requirements need reconciliation, or for the strict source and coverage gates below. A ready specification goes directly to its owner; a broad request does not activate strict mode or a planning chain. Apply the [core contract](core-contract.md) and reuse current requirements.

Resolve a specific source question by reading or a bounded scout/analyst assignment. Route a material technical decision to architect. Ask the user only for a decision that blocks the outcome; continue independent determinate work. Record supported requirements, source references, conflicts and missing decisions. An ordinary result may be inline, and the coordinator may inspect and synthesize it.

## Strict intake

Apply at strict task start, on new user input or changed source material, and on resume when source currency is unconfirmed. Name one current subject owner authorized to maintain the goal and source records; reuse a suitable owner without adding an intake role or planning relay. An explicitly assigned analytical intake retains its named goal-version, source-metadata and report write scope; store copies within authorized artifacts or use an already authorized writer. Root forwards unchanged inputs and receives process metadata under the [strict contract](../../codex-long-orchestration/references/dispatcher-mode.md).

### Capture and version

Before dependent work, the source owner registers each new user message in order with a stable input ID and an exact durable reference. Reuse an accessible authoritative event log or supplied immutable original; otherwise save a verbatim copy while the message is available. Preserve original language and identifiers. Keep earlier records unchanged; an edit or correction gets a new record linked to the affected source. A hash identifies bytes, not provenance or completeness.

Bind each goal version to its ordered source records. The owner distinguishes a task change from a clarification with no changed requirement. A changed source binding or requirement creates a new goal version while preserving the earlier version; only current navigation pointers remain mutable. Source changes identify affected assignments and evidence; reuse unrelated accepted work. An agent's revised plan cannot silently redefine a user requirement.

Retain existing source accuracy values:

- `verified_copy`: checked against an independently available original.
- `copied_from_visible_messages`: copied without claiming independent verification.
- `missing`: unavailable source or material portion, with its known boundary.

Retain `coverage: complete | partial`, the known history boundary and any gaps. On resume compare the saved boundary with available original messages or native events before trusting it. Claim completeness only for the identified source set; visible copies are not independently verified originals. If inaccessible history leaves a material requirement unresolved, block the affected decision and request only the missing original or decision. Recording this gap does not authorize reconstruction from a summary.

Return the [source checkpoint](../../codex-long-orchestration/references/templates/envelope.md#source-checkpoints) for the inputs actually captured. Pending capture or reconciliation holds dependent launches, acceptance and delivery for that task; unrelated work may continue. A user's stop, cancellation or reduced authorization takes effect immediately. Native automatic capture is usable only when the host exposes it; these instructions do not install an event collector or guarantee access to omitted history.

The source capture/reconciliation assignment itself may run to establish this checkpoint. It receives unchanged original inputs and pending input IDs; an existing requirement map or confirmed checkpoint is not its prerequisite. This exception permits source recovery, not dependent implementation or final approval.

### Requirement coverage

At initial decomposition and after source or scope changes, the responsible subject owner maps every current requirement to its original source, acceptance criterion and assigned or explicitly pending work. Keep this mapping in the existing goal/plan and report `result` fields. A ready specification can supply it directly. A deferred or removed requirement needs an authorizing source; unresolved required work stays visible.

The independent reviewer checks source-to-result coverage within the assigned scope. Before whole-task approval or delivery, that review must cover every current requirement, exact accepted results and evidence, relevant unchanged behavior and cross-part criteria. Completed assignments alone do not establish completeness. Missing, unassigned or unsupported required criteria prevent final approval. Reuse an existing review when it covers the current whole result; otherwise extend the existing reviewer's scope without creating a separate audit role or registry.

The source/goal example below is illustrative; requirement-to-assignment and accepted-evidence references belong in the existing plan and review report rather than mutable copies of earlier goal versions.

```yaml
goal_version: 1
sources:
  - id: U001
    path: sources/U001.md
    availability: available
    accuracy: copied_from_visible_messages
    coverage: complete
requirements:
  - id: R01
    sources: [U001]
    criteria: ["The acceptance condition supported by the source."]
    fixed_requirement: "The exact source requirement, in its original language."
contradictions: []
prohibitions: []
unknowns: []
next_subject_owner: developer
```

This example is not a mandatory intake schema or role sequence for ordinary work. Route the actual unresolved responsibility; use a decomposer only for missing execution structure.

## Product intent

Keep purpose, affected people/systems, constraints and questions in existing authoritative sources by default. An optional `intent.md` is useful only when it adds missing intent across people or sessions. Give it an owner, a navigation reference and clear precedence. It adds no universal interview, file requirement or approval gate.

The spelling `intend.md` is not a toolkit convention. Anthropic's [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) describes `intent.md` as an attributed practice, not special Codex discovery. Adopting that content does not adopt the entire process. Original user sources and applicable project rules remain authoritative.
