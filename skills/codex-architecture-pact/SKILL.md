---
name: codex-architecture-pact
description: "Design or review a consequential change to component boundaries, dependencies, data ownership, contracts, or operational guarantees."
---

# Architecture pact

Apply the [core contract](../codex-orchestration-pact/references/core-contract.md); reuse current decisions and project evidence.

<a id="входы"></a>
## Inputs

Identify the required outcome, constraints, affected quality attributes and existing owners, contracts and consumers. Separate current structure, target decisions and assumptions.

<a id="процедура"></a>
## Procedure

1. State the decision and the requirements that determine it. Resolve a fact that could change the choice or expose the dependent assumption.
2. Compare viable options, including reuse of the current mechanism, against those requirements and maintenance cost. Apply the shared [solution-sufficiency criteria](../codex-development-pact/SKILL.md#code-criteria) within design scope. Record the decisive tradeoff and reconsideration condition.
3. Trace critical scenarios across affected owners, data and dependency directions. Check retained guarantees, permissions, consistency and recovery where relevant.
4. For a risky transition, describe intermediate states, consumers, migration order and recovery. Connect each material constraint to a decision and available acceptance evidence.

## Conditional references

| Condition | Read |
|---|---|
| Weak rationale, unnecessary layers or pattern mismatch | [Decision basis](references/architecture-pact.md#основания-решений) |
| Ownership, reuse, cycles or boundary violations | [Components and data](references/architecture-pact.md#компоненты-зависимости-и-данные) |
| Compatibility, migration, failure or execution semantics | [Behavior and operations](references/architecture-pact.md#поведение-совместимость-и-эксплуатация) |
| Structural acceptance or misleading metrics | [Artifacts and verification](references/architecture-pact.md#артефакты-и-проверка) |
| Domain behavior remains materially uncertain | [System analysis](../codex-system-analysis-pact/SKILL.md) |
| Creating or revising a durable decision document | [Documentation pact](../codex-documentation-pact/SKILL.md) |

<a id="границы-и-результат"></a>
## Result and acceptance

Return the decision or scoped findings, affected boundaries, rationale, preserved guarantees and open risks. A finding names the violated constraint, scenario, consequence and sufficient correction. The result must support implementation and required independent review; choosing an architecture does not itself authorize execution.
