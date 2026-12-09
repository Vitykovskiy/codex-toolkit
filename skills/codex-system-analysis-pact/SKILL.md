---
name: codex-system-analysis-pact
description: "Resolve or review requirements that affect domain behavior, scenarios, data, permissions, external contracts, or acceptance criteria."
---

# System analysis pact

Apply the [core contract](../codex-orchestration-pact/references/core-contract.md). Use current requirements and primary evidence; distinguish observed behavior, required behavior, proposals and unknowns.

<a id="входы"></a>
## Inputs

Identify the outcome, affected system boundary, actors and available specifications, decisions, code, schemas and external contracts. Reuse sufficient requirements.

<a id="процедура"></a>
## Procedure

1. Trace the material scenario from trigger and permission through state changes and external effects to an observable result.
2. Resolve relevant terms, ownership, invariants and transitions. Include failure, cancellation, retries, concurrency or partial completion where they can change the outcome.
3. Connect each material rule to its source, initial conditions, action and acceptance evidence. Use a counterexample to check that the criterion detects a real violation.
4. Record only unresolved questions that affect implementation or acceptance, with the dependent decision and needed evidence.

## Conditional references

| Condition | Read |
|---|---|
| Conflicting, vague or unsupported requirements | [Requirements and boundaries](references/system-analysis-pact.md#требования-и-границы) |
| State, lifecycle, retry or concurrency semantics | [Scenarios and data](references/system-analysis-pact.md#сценарии-состояния-и-данные) |
| External integration, permissions or operational guarantees | [Interactions](references/system-analysis-pact.md#взаимодействия-и-эксплуатация) |
| Weak acceptance criteria or competing rule sources | [Decisions and acceptance](references/system-analysis-pact.md#решения-и-приёмка) |
| Detailed UI behavior is the requested output | [UI analysis](../codex-ui-analysis-pact/SKILL.md) |
| Writing or restructuring a durable specification | [Documentation pact](../codex-documentation-pact/SKILL.md) |

<a id="границы-и-результат"></a>
## Result and acceptance

Return the scoped contract in the requested format, with sources, discrepancies and unresolved decisions. It is sufficient when an implementer and reviewer can determine the required behavior and its limits. Technical choices belong to the assigned technical owner; analysis alone does not authorize implementation.
