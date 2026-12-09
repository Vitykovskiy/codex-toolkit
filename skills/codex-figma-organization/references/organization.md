# Figma organization rules

Apply relevant rules within the chosen scope. Preserve suitable project conventions. The structures below are conventions; capability sources are in [sources](sources.md).

## Pages and navigation

Distinguish current work, experiments, shared resources, and archives using pages or labeled sections according to scale. Organized content is not automatically approved or ready for development.

For a larger file, an overview can link to function pages, components/foundations, active alternatives, and replaced work. Add only areas with real content. Pages form a flat list; useful prefixes and overview links can express hierarchy. Update navigation when adding/moving a page and retain a link from replaced work to its current version.

## Sections and frames

Use `Section` for named groups of scenarios/screens/resources and `Frame` for screen bounds, layout, or independent blocks. Sections can contain sections but cannot be children of frames/groups; respect actual node types during moves.

Existing frame-based organization is acceptable when clear. Add sections where they improve navigation and grouping; one wrapper around an overloaded canvas does not decompose it. Order starts, steps, and outcomes coherently. Align comparable sizes and keep annotations with their semantic group.

## Backgrounds and visibility

Distinguish canvas, presentation background, and UI surface. Show light/transparent content on a background where it remains legible. Put catalog-only backgrounds outside component instances to preserve their visual contract.

Inspect stacking, inherited visibility, opacity, masks, and `Clip content`; lock helper backgrounds if useful. A background rectangle alone does not establish semantic membership. Large coordinates or whitespace invite navigation review but do not establish a defect.

## Layers and layout

Name meaningful screens, interactive elements, containers, and entry points using the project's vocabulary and product locale. Decorative-vector naming matters only when it affects finding/editing content.

Each container should own layout, clipping, reuse, or a semantic group. Use Auto Layout and suitable Hug/Fill/Fixed sizing for structurally related new content; absolute positions remain appropriate for justified overlays/free composition. Changing existing layout is a behavior change: check affected sizes, content, and states.

## Components and properties

Find suitable local/connected resources before creating a canonical component. Reuse by responsibility and change contract, not visual similarity alone.

| Difference | Representation |
|---|---|
| Label, amount, description | Text property or permitted instance override |
| Optional content | Boolean property when supported by structure |
| Icon or nested block | Instance-swap property |
| State, semantic size, layout configuration | Variants of one family |
| Available width only | Sizing and constraints when structure remains the same |

Use semantic family/property names and consistent internal layer names across variants. Each variant has a unique required property combination. Different icons can be separate components; sizes of one icon may be variants. A `Component Set` groups variants but does not create shared-geometry inheritance; use nested components for shared structure when needed.

Separate main definitions from usage examples and show relevant states. Mark experimental families. A separate library file is useful for cross-file reuse and independent maintenance; publishing follows the authorized scope. Example data alone does not justify another main component.

## Styles and variables

Reuse the accepted typography/token system. Text styles and individual variable values have different roles; missing color styles are not a defect when colors consistently use variables.

Verify actual style references, value bindings, aliases, and resolved modes. Equal manual values are not a shared binding. Preserve collections, semantic names, and intended inheritance. Token-system changes require a task covering that change; isolate experiments from accepted definitions.
