---
name: codex-debugging
description: "Diagnose a defect, failing test, exception, or regression; implement a fix when the request authorizes changes."
---

# Debugging

Apply the [core contract](../codex-orchestration-pact/references/core-contract.md). Diagnosis and explanation preserve source files; a requested fix permits changes within its scope.

<a id="когда-применять"></a>
<a id="входы"></a>
## Inputs

Establish expected and actual behavior, reproduction steps, logs or tests, revision and environment. Investigate available evidence before asking for information; name any limit that prevents a causal check.

<a id="действия"></a>
## Procedure

1. Reproduce within authorized data and operations, or record why reproduction is unavailable. Before retrying a side effect, establish whether the previous attempt took effect.
2. Trace the nearest causal chain and test the best-supported hypothesis. Separate observations from explanations; suppressing an error or adding retries does not establish a fix.
3. For an authorized correction, use the [development pact](../codex-development-pact/SKILL.md) at the responsible owner.
4. Repeat the original reproduction and relevant permitted checks. Retain uncertainty if the environment prevents confirmation.

## Conditional references

| Condition | Read |
|---|---|
| A code correction is authorized | [Development pact](../codex-development-pact/SKILL.md) |
| A technical choice materially changes boundaries | [Architecture pact](../codex-architecture-pact/SKILL.md) |
| Explicit `dispatcher_only` | [Long orchestration](../codex-long-orchestration/SKILL.md) |

<a id="результат"></a>
<a id="проверка"></a>
## Result and acceptance

Return the supported cause or testable hypothesis and evidence. For a fix, add the change and before/after results. Call the cause confirmed only when observations establish it; call the fix verified only for the observed scenario and checked regressions.
