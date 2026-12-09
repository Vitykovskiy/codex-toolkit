# Architecture reference

Select the sections relevant to the decision.

- [Application](#применение)
- [Decision basis](#основания-решений)
- [Components and data](#компоненты-зависимости-и-данные)
- [Behavior and operations](#поведение-совместимость-и-эксплуатация)
- [Artifacts and verification](#артефакты-и-проверка)
- [Examples](#примеры)
- [Sources](#первичные-источники-и-пределы-применимости)

<a id="применение"></a>
## Application

For a new system, establish boundaries, external actors, data owners and critical scenarios. For an existing system, describe the change against current components, consumers, data and guarantees. Use a diagram or table when it makes a consequential relationship clear.

A finding identifies location, source constraint, violating scenario, consequence and sufficient correction. Confirm a reuse candidate's responsibility and contract before adopting it.

<a id="основания-решений"></a>
## Decision basis

| Risk | Check or decision |
|---|---|
| Architecture rests on assumed load or future needs | Identify and verify the decisive assumption or its reconsideration condition. |
| Material requirement has no structural support | Trace it to an owner, mechanism and acceptance evidence. |
| Quality attribute is only an adjective | Define its scenario, result, mechanism and cost; support any numeric target. |
| Generic rationale | Compare viable options against project constraints, decisive tradeoffs and reconsideration conditions. |
| Unnecessary layer, service or dependency | Establish its current need and compare the simplest sufficient option, including operations and maintenance. |
| Pattern name disagrees with structure | Check actual roles, dependency directions and required independence of changes. |

<a id="компоненты-зависимости-и-данные"></a>
## Components, dependencies and data

| Risk | Check or decision |
|---|---|
| Multiple owners of the same rule | Reuse, extend or replace its owner; justify separate implementations by distinct contracts. |
| Inconsistent mechanisms for equivalent cases | Use the established convention or identify a condition requiring the difference. |
| Component internals or required checks bypassed | Name the public contract and permitted dependency directions; inspect affected existing links as well as new ones. |
| Hidden dependency cycle | Trace both directions through the affected graph. Distinguish build dependencies from runtime interaction; remove or invert the violating edge. |
| False generalization | Combine responsibilities only when they share a contract and reason to change. |
| A consumer reconstructs another owner's fact | Define source ownership, writes and reads; give a copy its update, staleness and conflict policy. |
| Complexity accumulates in an overloaded owner | Justify placement and inspect the effect on dependencies and the next likely extension. |

<a id="поведение-совместимость-и-эксплуатация"></a>
## Behavior, compatibility and operations

| Risk | Check or decision |
|---|---|
| Producer changes a contract unilaterally | Identify known consumers, including external ones; check semantics, version compatibility and retirement order. |
| A retained scenario loses a guarantee | Compare relevant guarantees before and after; name the mechanism and preservation criterion. |
| Access model missing | Name subject, resource, action, trust boundary and authorization point for sensitive operations. |
| Execution model missing | Trace state transitions, synchronous/asynchronous segments, completion and applicable cancellation. |
| Cross-component atomicity assumed | Define transaction boundaries, concurrency, retries, event ordering, duplicates and partial completion. |
| Failure or overload unaddressed | Define permitted wait/load, observable failure, owner and recovery against the scenario guarantees. |
| Transition cannot be executed safely | Check intermediate states, mixed versions, migration order, cutover and recovery after interruption. |

<a id="артефакты-и-проверка"></a>
## Artifacts and verification

| Risk | Check or decision |
|---|---|
| Description diverges from the system | Compare the accepted rule, actual implementation and stated decision status; update affected descriptions. |
| Local simplification moves cost to consumers | Compare the whole affected scenario, including unchanged parts, against the original requirements. |
| Metric obscures its meaning | State method, scope, baseline, absolute values and denominator; interpret against the actual property. |
| Passing behavior hides a structural violation | Give each material structural constraint its own criterion and evidence. |
| Constraint exists only as prose | Use an available check or a concrete review criterion; expose tradeoffs and evidence needed for acceptance. |
| Review creates speculative complexity | Establish the finding's actual scenario, basis and consequence before adding a mechanism. |

<a id="примеры"></a>
## Examples

- **Booking:** one resource may have one booking per interval. If a single module satisfies current constraints, give it data ownership and enforce the invariant at the database write. Two competing requests produce one booking and the specified response to the other. Reconsider only for a confirmed deployment or scaling need.
- **Event change:** keep the calculation owner authoritative when a consumer needs a new amount representation. If existing consumers require the old field, define compatible coexistence, cutover and reading of stored events. Verify both consumers against actual schema and retention guarantees.

<a id="первичные-источники-и-пределы-применимости"></a>
## Sources and limits

These studies and engineering reports support individual mechanisms in their own environments; they do not establish results for this toolkit or mandate additional measurement work.

- [An Empirical Evaluation of Large Language Models Applying Software Architectural Patterns](https://www.mdpi.com/2673-2688/7/6/195) — requirements, unnecessary layers, patterns and reported metrics; limited experimental scope.
- [Using LLMs in Generating Design Rationale for Software Architecture Decisions, v3](https://arxiv.org/abs/2504.20781v3) — rationale and project context.
- [Do Coding Agents Reuse Existing Code or Reinvent the Wheel?, v1](https://arxiv.org/abs/2609.35357v1) and [RepoReuse snapshot](https://github.com/OpenDCAI/RepoReuse/blob/b71ff27794576f60c21b792f0ad6d96b212e7acf/README.md) — reuse across sequential Python tasks.
- [Agents Out of Bounds](https://aclanthology.org/2026.groundlm-1.76/) — architectural drift and detector-specific evaluation.
- [SlopCodeBench, v2](https://arxiv.org/abs/2603.24755v2) — concentration of complexity in sequential extensions.
- [Thoughtworks: Engineering the harness](https://www.thoughtworks.com/en-us/insights/blog/architecture/engineering-the-harness-a-practical-pattern-for-reliable-coding-agents) — dependent-service contract changes.
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) — architectural invariants and repository knowledge.
- [Anthropic: Redesigning source control](https://www.anthropic.com/research/redesigning-source-control) — fact ownership and unnecessary defensive complexity.
- [Mining Architectural Quality Under Agentic AI Adoption](https://arxiv.org/abs/2606.13298) — interpreting defect counts and density in an observational study.
