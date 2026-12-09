---
name: "codex-design-pact"
description: "Design, review, or refine an interface's visual composition, typography, imagery, and hierarchy; includes explicit requests to remove generic AI styling."
---

# Visual design

## Inputs and scope

Identify the target surface, product purpose, primary action, accepted references, states/sizes, and requested mode: **design**, **review**, or **improve**. Review returns findings; improvement changes only the authorized area. Apply the [core contract](../codex-orchestration-pact/references/core-contract.md); reuse it and project evidence when already current.

## Work

1. Establish the surface's purpose and preserve accepted identity for local changes. Use an existing design description; a new `DESIGN.md` is optional.
2. Judge the visible result against applicable criteria before interpreting detector output. Tie each issue to an observed consequence and a sourced requirement; label unsupported preferences as proposals.
3. Make authorized corrections and check the changed surface and affected dependencies. Stop when the task's applicable criteria are covered; retain unavailable checks explicitly.

## Load when needed

| Condition | Read or use |
|---|---|
| Choosing a visual direction or assessing quality | [Design criteria](references/design-quality.md), relevant sections |
| Explicit anti-slop request or unexplained repetition | [Contextual signals](references/anti-slop.md) |
| An existing detector can resolve a specific uncertainty | [Tooling](references/tooling.md) |
| Editing web behavior / editable Figma structure / other code | [Web implementation](../codex-web-implementation/SKILL.md) / [Figma organization](../codex-figma-organization/SKILL.md) / [Development](../codex-development-pact/SKILL.md), respectively |
| Runtime browser evidence is required | [Web verification](../codex-web-verification/SKILL.md) |
| Source attribution is needed | [Sources](references/sources.md) |

<a id="результат-и-приёмка"></a>
## Result and acceptance

Return scope, changes or findings, evidence, and unverified criteria. Use **surface → observation → criterion/source → consequence → correction** for a substantial finding. A current image supports visual judgment; source analysis and detector scores support only their own evidence class. Mark unavailable visual evidence `unable_to_verify`.

Use an existing campaign record when applicable; a local review needs no new registry or separate designer role. When independent acceptance is required, the reviewer checks the result independently against the same criteria.
