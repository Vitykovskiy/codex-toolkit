# Request intake

Use only when source requirements need reconciliation. A ready specification goes directly to its owner; a broad request does not activate strict mode or a planning chain. Apply the [core contract](core-contract.md) and reuse current requirements.

Resolve a specific source question by reading or a bounded scout/analyst assignment. Route a material technical decision to architect. Ask the user only for a decision that blocks the outcome; continue independent determinate work. Record supported requirements, source references, conflicts and missing decisions. An ordinary result may be inline, and the coordinator may inspect and synthesize it.

## Strict intake

An explicitly assigned strict intake may write only its named goal version, source metadata and report. Preserve original messages and ordered corrections. Root receives references and routing fields under the [strict contract](../../codex-long-orchestration/references/dispatcher-mode.md); it does not reconstruct the goal.

Retain existing source accuracy values:

- `verified_copy`: checked against an independently available original.
- `copied_from_visible_messages`: copied without claiming independent verification.
- `missing`: unavailable source or material portion, with its known boundary.

Retain `coverage: complete | partial`; identify missing material. A hash identifies available bytes, not their provenance or completeness. Preserve exact source wording and identifiers; new explanatory prose follows the core language rule.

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

This example is not a mandatory intake schema or role sequence for ordinary work. Route the actual unresolved responsibility; do not automatically add decomposer.

## Product intent

Keep purpose, affected people/systems, constraints and questions in existing authoritative sources by default. An optional `intent.md` is useful only when it adds missing intent across people or sessions. Give it an owner, a navigation reference and clear precedence. It adds no universal interview, file requirement or approval gate.

The spelling `intend.md` is not a toolkit convention. Anthropic's [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) describes `intent.md` as an attributed practice, not special Codex discovery. Adopting that content does not adopt the entire process. Original user sources and applicable project rules remain authoritative.
