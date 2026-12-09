# System analysis reference

Select the sections that address a material uncertainty; the tables are diagnostic aids, not mandatory artifacts.

- [Domain contract](#предметный-контракт)
- [Requirements](#требования-и-границы)
- [Scenarios and data](#сценарии-состояния-и-данные)
- [Interactions](#взаимодействия-и-эксплуатация)
- [Decisions and acceptance](#решения-и-приёмка)
- [Examples](#примеры-исправлений)
- [Sources](#источники)

<a id="предметный-контракт"></a>
## Domain contract

Trace need → rule → action → state and external effects → acceptance. Use the same concepts and identifiers across model, interface and storage. An observable result may be a response, event, saved state or artifact.

For a discrepancy, identify the conflicting rules or facts, conditions and consequence. Give a material unknown an owner or required source; use an explicit reversible assumption only where it allows independent progress.

<a id="требования-и-границы"></a>
## Requirements and boundaries

| Symptom | Required clarification |
|---|---|
| Invented roles, rules or features | Link the behavior to a confirmed need and actor; label proposals, assumptions and questions. |
| Current behavior presented as a target | Establish current behavior from implementation and the target from its authoritative requirement. State the actual change. |
| Adjectives such as fast or reliable | Define operation, conditions, observable measure and supported limit; expose an unresolved target and its dependent choice. |
| Unsupported precision | Distinguish a requirement, measurement and estimate; give an estimate its inputs, range and assumptions. |
| Conflicting requirements | Identify overlapping conditions and both rules; record the confirmed resolution or the necessary question. |
| Ambiguous vocabulary | Define identity, relationships and permissions consistently across scenarios, data and interfaces. |

<a id="сценарии-состояния-и-данные"></a>
## Scenarios, state and data

| Symptom | Required clarification |
|---|---|
| Screens without a scenario | Trace initial state, actor action, processing, saved state and final result. |
| Success path only | Define relevant failure, cancellation and interruption outcomes and available next actions. |
| Statuses without transitions | Specify source state, actor/event, guard, target state, effects and invalid-transition behavior. |
| Entities without invariants | State what each affected operation preserves, with a valid case and counterexample. |
| Undefined retries or concurrency | Specify retry semantics, conflict resolution, atomicity and partial-completion outcomes. |
| Incomplete data lifecycle | Identify the owner and authoritative source; cover relevant update, retention, deletion, synchronization, migration and copy conflicts. |

<a id="взаимодействия-и-эксплуатация"></a>
## Interactions and operations

| Symptom | Required clarification |
|---|---|
| API examples without semantics | Define preconditions, field meaning and absence, result, failures and effects against the current schema/version. |
| Diagram without responsibility | Name rule and state owners, boundary contracts and relevant trust boundaries. |
| Assumed integration capability | Verify the actual method, event, limitation and guarantee from the primary source; expose a decisive unknown. |
| Security vocabulary without access rules | Specify subject, action, resource and conditions; cover foreign users or tenants where isolation applies. |
| Failure or upgrade outside the model | Define the observable signal, acceptable effects and expected recovery for the material failure. |

<a id="решения-и-приёмка"></a>
## Decisions and acceptance

| Symptom | Required clarification |
|---|---|
| Mechanism presented as a requirement | Establish the need and mandatory constraints; leave technical choice with its owner. |
| Extra mechanism without a current consumer | State the condition requiring it and maintenance cost; compare the simplest sufficient option. |
| Comparison tailored to a chosen answer | Derive criteria from requirements before comparing viable alternatives and tradeoffs. |
| Acceptance repeats the requirement | State initial conditions, action and observable effects, plus a counterexample for a material rule. |
| Check and implementation share an unverified premise | Compare the expected result with the original need and domain examples. |
| Agent agreement treated as independent evidence | Trace the claims to primary evidence or an independent observation. |
| Missing traceability | Link requirement, source, scenario, affected contract and acceptance criterion. |
| Specification adjusted to hide a defect | Preserve the discrepancy; record a changed goal only as a supported accepted decision. |
| Competing versions of a rule | Identify its authoritative source, link dependents and label superseded decisions. |
| Filled templates hide uncertainty | Keep artifacts that support a decision, risk or check; name remaining gaps and required evidence. |

<a id="примеры-исправлений"></a>
## Examples

These illustrate contract form; the project defines actual permissions and retry guarantees.

- **Approval:** an authorized actor approves an open request. Its state and history change together. An unauthorized actor receives a refusal and neither record changes.
- **Lost response:** retrying an accepted request with the same identity and payload returns its existing identity, with one stored request and one creation event. Reusing the identity with different data produces the defined conflict.
- **Fast report:** specify report type, input volume, concurrent load, measurement boundaries and target. If the target is unresolved, identify the choice depending on it.

<a id="источники"></a>
## Sources

These sources support individual techniques; apply them within the task and project constraints.

- [Kiro: Analyze Requirements](https://kiro.dev/docs/specs/analyze-requirements/) — contradictions, ambiguity, assumptions and edge cases.
- [GitHub Spec Kit: Quickstart](https://github.github.com/spec-kit/quickstart) — behavioral specification, technical planning and consistency.
- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — explicit criteria and workspace outcomes; this reference does not authorize an evaluation project.
- [AWS: Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) — request identity and retry semantics.
- [OWASP: Broken Object Level Authorization](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/) — object-level access decisions.
