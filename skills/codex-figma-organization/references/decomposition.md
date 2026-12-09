# Page decomposition

Split by an independent function or coherent area of work. An entity name or application menu item does not require every related function to occupy one page.

## Choose the boundary

| Level | Responsibility |
|---|---|
| Area overview | Function map, statuses, and links when several function pages exist |
| Function page | A task or coherent area that can be understood, changed, and accepted independently |
| Scenario section | Entry, steps, conditions, and outcomes of one user task |
| Screen/state | A scenario state at a required display size |
| Block/component | Internal screen structure or a reusable entity |

Use only useful levels. A small project can keep related tasks on one readable page. Keep a connected native prototype on its required common page and use sections for logical boundaries.

## Identify independent functions

Read content, not just group names. Establish actions, inputs, outcomes, states, rules, and dependencies. Consider another page when an area has independent entry points, multiple scenarios, its own rules, or a separate change lifecycle.

Justify splitting through a consequence: hidden function, unrelated scenarios obstructing review, detached annotations, or changes lost among other functions. Canvas size, node count, and nesting only identify candidates. Distinguish hidden/archived nodes, nested instances, and repeated viewport variants.

Keep normal/error/loading/empty states, permission variants, intermediate steps, and sizes of one scenario together. Their count is not a count of independent functions.

## Map the split

1. Reuse existing destination pages and shared-resource catalogs.
2. Give each function one canonical location; link to it from other areas rather than creating competing copies.
3. Map source groups to destination pages/sections, preserving each scenario's steps and outcomes.
4. Check incoming/outgoing links, prototype starts/transitions/overlays, shared components, and inherited modes. Perform moves using [reorganization](reorganization.md).
5. Update navigation, names, and ordering. Keep related regions compact and inspect isolated visible blocks.

Distinguish component definitions, usage examples, and complete screens by actual node type and dependencies. Keep contextual examples with their function. Preserve layout wrappers that own layout, clipping, reuse, or meaning; nesting alone is not a defect.

## Example and completion

A catalog page containing search, item editing, bulk import, and approval may benefit from `Catalog · Records`, `Catalog · Import`, and `Catalog · Approval` if those are independent tasks. Keep each task's errors and sizes together and reuse shared components.

One short record-creation flow with two sizes and an error can remain on one page. Stop when navigation exposes each function and its states/dependencies without breaking prototypes or duplicating canonical solutions. This procedure imposes no universal maximum page, node, or pixel count.
