# Existing design tools

Choose an available tool only for a specific unresolved criterion. [Sources](sources.md) records attribution and the versions used for adaptation; verify command syntax against the installed version before execution.

## Availability and permission

Establish the tool's availability, version, target, and side effects. A launcher that downloads binaries is not a prepared environment. Installation, updates, downloads, hooks, CI, or remote services require applicable authorization; use the [common verification rule](../../codex-orchestration-pact/references/core-contract.md) when its boundary is unresolved.

If a tool is missing, continue independent visual review. Keep its uncovered criterion explicit, using `unable_to_verify` when required. The toolkit instructions install nothing.

## Adapters

| Existing tool | Use | Evidence boundary |
|---|---|---|
| Impeccable | Its purpose modes and visual/detector separation are already adapted in [criteria](design-quality.md). In a prepared environment, `impeccable detect --json <target>` can supply source-level signals; confirm local target support. | Inspect individual rules/locations. Full upstream `critique` adds its own orchestration and is not required here. Detection does not establish rendered appearance or behavior. |
| slop-detect | Local `slop-detect <url>` can inspect the target page. Use `--design-md <path>` only if supported locally and an accepted design document exists. Record definition version and mode. | DOM heuristics apply to that page/state/size. Scores are not acceptance. Remote operation requires authorized data transfer. |
| Design Slop Cop | Use a project-adopted scanner according to its documentation for a specific uncertainty. | False positives need interpretation. A second scanner is useful only for an unresolved criterion; scripts/rules are not copied into this toolkit. |
| DESIGN.md | Read an existing document for accepted roles, tokens, and rationale; check currency and authority. | Presence does not prove compliance; absence does not authorize redesign or require a new file. The referenced upstream format is alpha. |

## Interpret evidence

Inspect the result against [visual criteria](design-quality.md#visual-review) first. For a material signal retain rule, location, observation, context, and disposition: defect, justified decision, or insufficient evidence. Compare numerical results only with matching versions, settings, states, and sizes.

Use [web verification](../../codex-web-verification/SKILL.md) only when runtime browser evidence is required; a detector's browser does not replace its authorized tool or an independent reviewer's observation. Native/Figma targets need suitable visual and structural evidence, not a DOM scanner. Expand checking only to resolve a remaining risk or required criterion.
