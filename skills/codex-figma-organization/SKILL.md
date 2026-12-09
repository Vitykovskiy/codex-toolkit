---
name: "codex-figma-organization"
description: "Create, audit, extend, or reorganize editable Figma files: pages, sections, layout, components, styles, and variables, preserving document relationships."
---

# Figma organization

## Inputs and mode

Identify the file, pages/nodes, desired outcome, access, and applicable project conventions. Use the available Figma tool's mandatory API/session instructions. Apply the [core contract](../codex-orchestration-pact/references/core-contract.md), reusing it and project rules when already current.

| Requested action | Scope and reference |
|---|---|
| Create or extend | Use the existing system; read [creation](references/design-harness.md#creation-and-editing) and applicable [organization rules](references/organization.md) |
| Audit | Read structure and images without writing; use [document criteria](references/design-harness.md#result-criteria) and rules relevant to the reported problem |
| Split a large page or establish new boundaries | Read [decomposition](references/decomposition.md) |
| Move existing content or consolidate components | Read [reorganization](references/reorganization.md) before changing relationships |
| Retry an uncertain write or resume interrupted work | Read [recovery](references/design-harness.md#recovery-after-error-or-interruption) before dependent writes |
| Assess visual composition | Read the relevant [design criteria](../codex-design-pact/references/design-quality.md#result-criteria) |

## Inspect and execute

Read the page list and the selected area's top level, then relevant subtrees. A full-file audit covers every page; local work limits conclusions to inspected areas. Establish actual container types, visibility/clipping, component sources and instances, overrides, applied styles/variables/modes, and affected prototype links. Retain anchor IDs and properties needed to verify the change.

Reuse suitable conventions. A page represents a coherent function, a section groups related scenarios, and a frame contains a screen/block; scale this structure to real content. Add directories or common components only when needed by navigation or reuse. Layer counts and generic names alone do not establish a defect.

Preserve existing nodes, instance links, overrides, and intended appearance. Reparenting can change layout and inherited modes; cross-page moves can affect prototypes. Complete and inspect one affected area before propagating its changes. Library publication, cross-file migration, and deletion require authorization covering those actions; an organization request does not expand their scope.

## Result

Return inspected/changed scope, structural decisions, node links, evidence, and limitations. For each audit finding identify the node, consequence, criterion, and recommended action.

Use structural readback for IDs, node types, bindings, overrides, and modes; images for visibility and composition; prototype execution for affected behavior. An MCP success response alone does not establish the result. Re-read uncertain writes before retrying, accounting for partial success and newer manual edits. Repair or revert a confirmed regression before dependent work. Missing access leaves the dependent relationship unverified.

Stop after sufficient task coverage. Consult [sources](references/sources.md) only for attribution or capability questions; verify version-dependent Figma behavior against current primary documentation.
