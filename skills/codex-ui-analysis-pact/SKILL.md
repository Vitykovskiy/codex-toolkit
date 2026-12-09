---
name: "codex-ui-analysis-pact"
description: "Describe an interface's states and transitions or identify a sourced behavior gap. Use for analysis and documentation, not implementation or standalone browser acceptance."
---

# UI behavior analysis

## Inputs and work

Identify the screen/component, analysis boundary, applicable requirements, available implementation, and observations. Apply the [core contract](../codex-orchestration-pact/references/core-contract.md); reuse it and evidence when already current.

Describe relevant responsibility, data, user actions, states, transitions, visible results, and error/empty paths. Mark each substantive statement as **observed in browser**, **supported by code**, **required**, or **missing/unverified**, with its source. Current code, tests, and images do not establish intended behavior by themselves. Record absent focus/accessibility behavior as a gap when it is in scope.

Analysis returns findings and does not authorize implementation changes.

## Load when needed

| Condition | Reference |
|---|---|
| Complex screen, form, responsive behavior, or a shared record format | [Analysis checklist](references/ui-analysis-pact.md) |
| Requested visual-quality assessment | Relevant [design criteria](../codex-design-pact/references/design-quality.md#result-criteria) |
| Existing campaign needs a finding record | [Finding schema](../codex-product-quality/references/finding-schema.md); keep its designated state writer |
| Writing durable project documentation | [Documentation pact](../codex-documentation-pact/SKILL.md) |
| A separate browser acceptance is requested | [Web verification](../codex-web-verification/SKILL.md) |

## Result

Return a sourced behavior description, discrepancies, and unknowns. Make the states and boundaries needed to change the element understandable. Name any missing source/tool and the exact claim it prevents confirming. A local analysis needs no campaign, new registry, or full design workflow.
