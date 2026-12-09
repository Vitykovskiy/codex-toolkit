# Campaign findings

For an ordinary campaign, use equivalent compact fields in its existing state document. Use the expanded YAML record when a structured shared registry is needed. Both formats require an observation, traceable evidence, separate expected/source, and honest uncertainty.

This is an unfilled example, not a product observation:

```yaml
id: F001
surface: example-surface
scenario: example-scenario
state: error
viewport: null
expected: null
expected_source: null
observed: "Fill from a verified observation."
evidence: []
classification: unknown
severity: null
confidence: low
decision_required: true
recommended_next_role: analyst
```

## Fields and classification

In a YAML record, `id`, `surface`, `scenario`, `state`, and `observed` are nonempty strings; IDs are unique. `evidence` must link a real observation/source. Empty example fields do not establish a finding.

- `classification`: `defect | stale_design | missing_decision | unknown`.
- `severity`: `blocker | major | minor | null`; `confidence`: `high | medium | low`. Severity and confidence answer different questions.
- `expected` and `expected_source`: nonempty strings or `null` without sufficient authority. Identify the requirement and applicable scope/revision.
- `viewport`: `null` or observed `width`, `height` in CSS pixels and `dpr` (`null` when unknown). Do not infer it from a PNG.
- `decision_required`: boolean. When recommending a role, `recommended_next_role` names an available role in the applicable route; it does not itself create an assignment or grant permission.

Use `defect` only with non-null expected/source and evidence of deviation from the current criterion. Unknown preferences remain undecided; stale designs do not authorize reverting a confirmed feature.

## Provenance and ownership

Evidence identifies its observation/artifact, scenario/data, evidence class, revision/time, and relevant code/test where available. Preserve unknown values and their consequence. Code or a CSS hypothesis alone is not browser observation or causal proof. An independent reviewer obtains their own current evidence when required.

One designated owner writes the campaign's record. Preserve linked blockers and evidence across batch/owner changes. Durable criteria/preferences may remain in the same compact document; use [charter](templates/charter.md) and [preferences](templates/preferences.md) only when separate records are useful.
