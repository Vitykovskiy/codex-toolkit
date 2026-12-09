# Editable-design checks

Use the relevant sections for creation/editing; audits apply the same result criteria through read-only observation. An MCP success response is not evidence that the expected document change occurred.

## Scope and current state

Identify required screens, content, states, sizes, and interactions from the task. Preserve accepted decisions and the existing system for local work. Additional themes, sizes, or prototypes enter scope only when required.

Before a write, establish the current file/page, target IDs, relevant subtree, component sources, styles/variables, and actual bindings. Distinguish unavailable libraries and incomplete tool responses from confirmed absence of resources.

## Creation and editing

- Prefer suitable instances and properties. Preserve source links, nested components, and individual overrides; create a main component for demonstrated reuse or a distinct contract.
- Keep text, containers, and components editable. Use images for intended raster content, not as a substitute for an editable screen.
- Consult applicable [organization rules](organization.md) for layout/properties. Use text, visibility, and swap properties appropriately; reserve variants for meaningful states/configurations. Verify actual variable bindings.
- Before changing text, check/load fonts through the tool as its API requires. Preserve unchanged ranges' mixed formatting. Report unavailable fonts as a limitation.
- Edit existing nodes. For source-component, child-structure, or parent changes, check affected instances, overrides, and inherited modes; use [reorganization](reorganization.md) for moves.
- Inspect a completed changed block before propagating it. Reuse observations while their contents/dependencies remain current.

<a id="критерии-результата"></a>
## Result criteria

Use relevant [visual criteria](../../codex-design-pact/references/design-quality.md#result-criteria) when visual quality is in scope; reading them does not activate a full design workflow. These checks add Figma document invariants:

| Area | Required evidence |
|---|---|
| Completeness | Required screens, nested elements, and states exist and agree with source requirements |
| Layout | Wrapping, Hug/Fill/Fixed, constraints, clipping, and scrolling support the required content/sizes |
| Text | Required fonts/weights and mixed formatting survive in their intended ranges/modes |
| Relationships | Instances, styles, variables, significant overrides, and resolved/inherited modes retain their accepted roles |
| Editability | Meaningful elements remain editable, findable, and grouped; a flat image or disconnected copies do not replace the intended structure |
| Prototype | When required or affected, actions, starts, transition targets, and overlays serve the scenario; copied screens do not retain obsolete targets |

Evaluate fixed sizing, absolute positions, or an existing detached instance by the intended editing contract. Counts of layers/variants and formal Auto Layout presence do not establish quality. Organization work preserves existing appearance unless its alteration is authorized.

<a id="восстановление-после-ошибки-или-перерыва"></a>
## Recovery after error or interruption

1. Determine whether a failed/timed-out write may have partially succeeded. Follow an explicitly safe retry procedure supplied by the tool; otherwise read affected state before retrying.
2. Match existing nodes to the intended result by ID and structure. Complete missing work in place; recreate a whole block only after establishing its absence.
3. On resume, account for newer manual changes. After replacement/detachment obtain current IDs before dependent operations. Limit cleanup to identified authorized objects, not a shared generic name.
4. Repair or revert lost content/relationships before dependent work. A permission/tool/data error establishes a limitation, not proof that no write occurred.

## Verification and completion

Compare actual state with the task. Images establish visibility, geometry, and readability; structural readback establishes node types, bindings, properties, IDs, and modes. Use readable details where an overview is insufficient. Execute affected prototype paths when the contract requires behavior evidence.

Recheck changed results and dependencies after corrections. Report unavailable checks and unfinished parts explicitly. A finding records **node → observation → criterion/source → consequence → correction**. Author and reviewer use the same criteria; completion matches only the observed scope. No new test rig, mandatory journal, numerical score, or additional approval step is implied.

Attribution is preserved in [sources](sources.md#качество-макетов-и-операции-mcp).
