# Reorganize an existing Figma file

Preserve user decisions within the authorized area. Verify before/after correspondence using existing project/tool facilities; a separate backup system or migration program is not required.

## Record relevant state

Retain affected pages/nodes and anchor IDs, main components and consumers, significant overrides, applied styles/variables/modes, screen geometry/clipping/scrolling, prototype starts/targets/overlays, and existing URL links. Scale inspection to impact: moving a section on a canvas and replacing a shared component have different dependencies.

A sample of instances does not establish absence of other consumers. Treat inaccessible published-library consumers as an explicit limitation. Map `source area → destination page/section → relationships to preserve`. Keep coherent scenarios and states together. Use existing history/branches when the operation warrants them; copying the whole file is not a compulsory cleanup step.

## Move existing nodes

Prefer relocation/reparenting over recreation and preserve anchor IDs. A visually identical copy has a new identity; a necessary replacement needs an explicit mapping and consumer/link migration.

Check the new parent context: layout, constraints, masks, clipping, stacking, and variable modes. `Auto` mode inherits through the hierarchy, so an unchanged binding can resolve differently after a move. Preserve intended modes consistently with the project's inheritance contract.

Before cross-page moves, check prototype dependencies. Keep a connected native prototype flow on its required common page or decompose it with sections. Distinguish native transitions from URL links and check affected links after the move.

First organize the selected area and navigation; consolidate components separately when authorized, so a regression can be isolated before dependent work.

## Consolidate without losing the contract

Establish equivalent responsibility, choose a canonical source, represent required states/properties, and migrate consumers in small complete groups.

Check text, nested instances, selected variants, and important overrides. Override preservation depends on layer names and structure; broad internal renaming changes that contract. Inspect normal, customized, and relevant boundary instances.

Preserve instance-source relationships. Detaching instances, flattening screens to images, or resetting overrides is not an organization method. Moving published main components between files is a separately authorized migration using the tool's documented procedure and available consumer checks.

## Complete and verify

| Area | Preservation criterion |
|---|---|
| Content | Original screens, states, and annotations remain in the target structure |
| Identity | Anchor IDs/links survive or have an explicit replacement mapping |
| Components | Instances point to the chosen source and retain significant overrides |
| Styling | Actual style/variable applications and resolved modes produce the intended result |
| Screen | Internal geometry, visibility, clipping, and scrolling preserve purpose |
| Prototype | Affected starts, transitions, overlays, and URL links work by available evidence |
| Navigation | Names/index links reach current areas and old pointers are updated |

Archive confirmed replacements with links to current work. Delete only with authorization and sufficient dependency evidence; no instances on the current page is insufficient. Otherwise retain a clear archive/candidate list.

Repair or revert unintended content/link loss before dependent moves. Follow [uncertain-write recovery](design-harness.md#recovery-after-error-or-interruption). Reuse completed structure while respecting newer manual edits; avoid duplicate pages/catalogs. Report separately what structural reads, images, prototype execution, and unavailable checks establish.
