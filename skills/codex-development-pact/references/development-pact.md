# Development reference

Use the sections selected by the [entrypoint](../SKILL.md). Reuse the [core contract](../../codex-orchestration-pact/references/core-contract.md) and current project evidence.

<a id="основание-решения"></a>
## Decision basis

Read the relevant user requirement and project rule before dependent implementation. Establish actual behavior from code, contracts, tests and configuration; infer commands and versions from project manifests and documented workflows. Resolve conflicting rules by priority and scope, and expose a material unresolved contract.

<a id="изменение"></a>
## Changes

Place logic at its responsible owner and make data ownership and dependency direction explicit. Implement an authorized contract change with affected consumers. Retain old paths, formats or fallbacks only for a confirmed compatibility requirement and known consumers. Check external consumers and stored data before removing a replaced path.

<a id="человекочитаемый-код"></a>
## Readable code

Use these details for a concrete readability issue or an explicit readability review. The compact criteria in SKILL.md govern routine changes.

<a id="простота-и-единообразие"></a>
### Simplicity and consistency

Apply the [compact criteria](../SKILL.md#code-criteria) to technical design as well as implementation and review, within the assigned scope.

Choose the simplest implementation that meets the current contract. Reuse a suitable project mechanism; justify additional state, handlers, abstractions or dependencies by a concrete need. Give one owner to one changing domain rule. Combine similar code only when its meaning and reason to change are shared. Evaluate understanding and maintenance cost while preserving correctness and required safety.

<a id="c1-предметные-имена"></a>
### C1. Domain names

Name values by role and functions by action or condition. Expose meaningful effects, units and source/destination roles. Preserve required external API names and language conventions.

<a id="c2-связные-функции"></a>
### C2. Cohesive functions

Keep a function at one coherent level of responsibility. Extract a helper for an independent domain step or repeated rule when it improves comprehension. Keep an obvious local action direct. Clarify ambiguous arguments at the call site; argument count alone does not require an object or hidden state.

<a id="c3-последовательность-решения"></a>
### C3. Decision flow

Make independent rejection reasons and the main decision readable from top to bottom. Use domain names for opaque intermediate values and explicit alternatives where they clarify the rule. Preserve evaluation order, short-circuiting, calls and effects during restructuring. Keep a simple expression when its meaning is already clear; use the [examples](readability-examples.md) for a disputed case.

<a id="c4-явные-эффекты"></a>
### C4. Explicit effects

Assign mutable state to an owner and derive values from their source unless separate storage serves a required function. Express requests, notifications, navigation and resource effects in commands and contracts. Keep preparation, completion, atomicity, cancellation, retries and freshness requirements visible.

<a id="c5-понятные-контракты"></a>
### C5. Clear contracts

Express meaningful inputs, results, absence, errors, units and modes through types and domain names. Validate external data at the responsible boundary. Add a type or check for a real ambiguity or trust boundary; give fallbacks an established meaning.

<a id="c6-содержательные-пояснения"></a>
### C6. Useful explanations

First clarify names and structure. Explain non-obvious contracts, effects and domain reasons in the project's comment format. Keep comments current and describe the operating condition rather than the history of an edit. Obvious signatures need no paraphrase. Preserve legal notices and required tool syntax. New comments follow the core language policy.

<a id="приёмка-читаемости"></a>
### Readability acceptance

Inspect affected functions and calls for concrete comprehension or maintenance obstacles. A finding names the file/symbol, criterion, obstacle or unnecessary mechanism, consequence and sufficient correction. A taste preference or missing extra measurement alone does not establish a defect.

The author and required reviewer use the same criteria. A violated or unchecked required criterion blocks approval under the core contract. Formatting, lint or a claim to have read rules does not prove readability. Use the existing review and evidence; this standard adds no score, role or report.

<a id="условные-границы"></a>
## Conditional boundaries

- **Public API or external input:** check source, allowed values, server authorization/validation where applicable, request/response compatibility, boundary conversion and consumers. Reject invalid data with a meaningful contract error. A fallback needs a confirmed scenario.
- **Persistent state:** check schema migration, deployment compatibility and recovery of stored data.
- **Trust boundary:** assess relevant permissions, secrets, outbound URLs, files or tenant isolation with the assigned security owner or [security review](../../codex-security-review/SKILL.md).

Apply these only when the changed path reaches that boundary; avoid redundant validation at every internal conversion.

<a id="проверка"></a>
## Verification

Use permitted existing project checks that cover the changed behavior. Check the actual diff against primary requirements, relevant path rules and affected documentation; remove temporary debugging behavior within scope. Separate implementation, executed checks and independent acceptance. New tests or verification automation require the authorization defined by the core contract.

<a id="содержательность-тестов"></a>
### Behavioral test criteria

Test the result visible at the contract boundary: returned value, saved state, event, API response or UI behavior. Mocks may isolate dependencies; call assertions are meaningful when the call itself is the contract.

Identify the required behavior and ask whether its absence, an empty result or a skipped effect would still pass the test. A copied implementation or assertions only about configured mocks do not establish system behavior. Check this relationship by reading; execute mutations only in an authorized mode. Coverage alone does not prove a meaningful test.

<a id="режим-и-разрешения"></a>
## Mode and permissions

Review and verification preserve source files unless correction is authorized. An independent reviewer does not edit the implementation being accepted. Only explicit `dispatcher_only` adds the [long-orchestration](../../codex-long-orchestration/SKILL.md) separation of root and subject work.
