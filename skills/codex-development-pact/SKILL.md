---
name: codex-development-pact
description: "Implement, review, or verify changes to code, tests, or technical configuration within an agreed scope."
---

# Development pact

Apply the [core contract](../codex-orchestration-pact/references/core-contract.md); reuse current requirements and evidence. Establish implementation, diagnosis or read-only review mode before changing files.

<a id="обязательный-стандарт-кода"></a>
## Code criteria

For authored or changed code and its review, require clear domain names, cohesive operations, visible decision order and effects, explicit contracts, and useful explanations of non-obvious reasons. Reuse a suitable project mechanism; add an abstraction or fallback only for a confirmed need. Preserve evaluation order and behavior during structural cleanup. Judge comprehension and maintenance cost, not line count.

Choose the simplest mechanism that satisfies the current task and contracts; assess it as a whole, including the states and handlers it introduces. Keep one owner for each changing domain rule. Derive values from source data; separate storage, effects or synchronization must serve a necessary function of the current scenario.

<a id="процедура"></a>
## Procedure

1. Read the relevant requirement, implementation, consumers and project rules. Resolve a material contract gap before dependent implementation; label any remaining assumption.
2. Make the smallest coherent change at its responsible owner. Preserve unrelated work and required compatibility; update affected consumers and documentation when their contract changes.
3. Inspect the diff and run the permitted existing checks that cover the changed behavior. Resolve concrete defects within scope and report unchecked criteria.
4. Obtain independent acceptance for behavior-changing implementation and other criteria required by the task or core contract. A reviewer inspects source evidence and the actual diff without editing the result being accepted.

## Conditional references

| Condition | Read |
|---|---|
| A concrete readability issue or an explicit readability review | [C1–C6 and acceptance](references/development-pact.md#человекочитаемый-код) |
| Several independent decision reasons or a disputed explanatory comment | [Examples](references/readability-examples.md) |
| API, external input, persistent data or trust boundary changes | [Boundary checks](references/development-pact.md#условные-границы) |
| Creating or reviewing tests within authorized scope | [Behavioral test criteria](references/development-pact.md#содержательность-тестов) |
| Creating, updating or reviewing documentation or durable agent instructions | [Documentation pact](../codex-documentation-pact/SKILL.md) |
| Explicit Crapper, Dryer or Mutator experiment | [Experimental tools](references/experimental-quality-tools.md) |
| Explicit `dispatcher_only` | [Long orchestration](../codex-long-orchestration/SKILL.md) |

## Result

Return the change or review findings, decisive evidence, performed checks and material gaps. A finding identifies the location, violated contract or comprehension obstacle, consequence and sufficient correction.
