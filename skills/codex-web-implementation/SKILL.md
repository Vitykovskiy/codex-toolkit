---
name: "codex-web-implementation"
description: "Implement or change a web user interaction using established component and API contracts, including relevant states and responsive behavior."
---

# Web implementation

## Inputs and work

Identify the requested scenario, existing screen/design, actual stack, component/API contracts, allowed changes, and acceptance criteria. In a campaign use the accepted batch. Apply the [core contract](../codex-orchestration-pact/references/core-contract.md) and compact [development contract](../codex-development-pact/SKILL.md) to authored code, including its applicable boundary checks; reuse both when already current.

1. Map the requirement to existing components, data, and consumers. Reuse the project's tokens, routing, localization, and request handling. Preserve public contracts unless their change is authorized.
2. Implement the complete requested interaction, including applicable loading, empty, error, retry, input, and submission states. Use sourced API/business rules. If a new project's stack, design, or backend contract is undecided, finish independent work and identify the missing decision.
3. Check the changed scenario's semantics, names/labels, focus, keyboard behavior, validation, content extremes, and target sizes as applicable. An explicitly requested mock confirms only that mode.
4. Use sufficient existing permitted checks. A build or source review does not establish runtime UI correctness or server integration. Report missing runtime evidence explicitly.

## Load when needed

| Condition | Reference or procedure |
|---|---|
| Form, state, accessibility, or layout details need coverage | [UI checklist](references/ui-checklist.md) |
| The change includes visual decisions | Applicable [design criteria](../codex-design-pact/references/design-quality.md); preserve accepted style and assets |
| The task requires browser evidence | [Web verification](../codex-web-verification/SKILL.md) |

## Result

Return the implemented scenario, changed files, contract sources, checks actually performed, and remaining gaps. Verify changed states and dependencies by risk. Behavior-changing implementation requires one independent review; self-checking and independent acceptance remain separate facts. A local change does not expand into a redesign or audit of unrelated screens.
