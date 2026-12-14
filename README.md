# Codex toolkit

Reusable instructions for coding agents: 15 skills and 22 configured role profiles. Keep one installation and use ordinary task requests or the existing `$codex-*` names. A skill loads the procedure needed for the current action; installing the toolkit does not require reading every skill or starting every role.

## Install

Import a pinned snapshot with [project-local setup](docs/project-local.md), then adapt the compact [AGENTS fragment](skills/codex-orchestration-pact/references/templates/AGENTS.fragment.md) to the consumer project. Source files alone do not register skills, load profiles or change existing installations. The release number and unreleased changes are in [CHANGELOG](CHANGELOG.md).

## Working contract

The short [core contract](skills/codex-orchestration-pact/references/core-contract.md) owns common scope, source, verification and language rules. Read it once when needed and reuse current context. Direct replies, questions and progress messages follow the user's language. Newly authored files, documentation, comments and agent-to-agent messages use concise English unless the user specifies another language. Preserve original requirements, quotations, identifiers and required product-localization text.

A ready local task has one owner. Coordinate independent work only when it helps the requested outcome. An ordinary coordinator can read concise results, inspect material evidence and synthesize the answer. Keep the original request accessible throughout. Behavior-changing implementations retain independent acceptance; small text or mechanical work receives additional review only when its contract or semantic risk requires it.

Strict `dispatcher_only` is an explicit or resumed workflow. Its reference-only root, canonical reports, durable envelopes and recovery protocol live in [long orchestration](skills/codex-long-orchestration/SKILL.md). Every delivery requires [full requirement coverage](skills/codex-orchestration-pact/references/request-intake.md#requirement-coverage). Independent whole-task acceptance is conditional. File count, the words "optimize" or "iterate", and an ordinary developer/reviewer pair do not activate strict dispatch.

Report completed outcomes, a meaningful next step and material blockers. Percentages, weighted progress and per-stream accounting are optional and belong to a requested tracking contract. Ordinary results can remain inline; create files when the task or continuity needs them.

<a id="состав"></a>

## Skills

| Skill | Task |
|---|---|
| [codex-communication-pact](skills/codex-communication-pact/SKILL.md) | Prepare clear messages and requested user-facing documents |
| [codex-development-pact](skills/codex-development-pact/SKILL.md) | Implement, review or verify a technical change |
| [codex-documentation-pact](skills/codex-documentation-pact/SKILL.md) | Write or update documentation and durable instructions |
| [codex-system-analysis-pact](skills/codex-system-analysis-pact/SKILL.md) | Resolve requirements, scenarios, data and acceptance criteria |
| [codex-architecture-pact](skills/codex-architecture-pact/SKILL.md) | Decide or review component boundaries and technical contracts |
| [codex-ui-analysis-pact](skills/codex-ui-analysis-pact/SKILL.md) | Describe observed UI states, transitions and requirement gaps |
| [codex-design-pact](skills/codex-design-pact/SKILL.md) | Create or review visual design against product purpose |
| [codex-figma-organization](skills/codex-figma-organization/SKILL.md) | Organize, audit or restructure editable Figma files |
| [codex-orchestration-pact](skills/codex-orchestration-pact/SKILL.md) | Select and coordinate the smallest sufficient execution route |
| [codex-web-implementation](skills/codex-web-implementation/SKILL.md) | Implement a web interaction using existing contracts |
| [codex-debugging](skills/codex-debugging/SKILL.md) | Diagnose a defect or apply an authorized fix |
| [codex-web-verification](skills/codex-web-verification/SKILL.md) | Observe a working web scenario and capture evidence |
| [codex-security-review](skills/codex-security-review/SKILL.md) | Review a defined security boundary with reachable evidence |
| [codex-long-orchestration](skills/codex-long-orchestration/SKILL.md) | Run or resume an explicit strict dispatcher workflow |
| [codex-product-quality](skills/codex-product-quality/SKILL.md) | Observe a requested quality campaign or select its next bounded batch |

Each `SKILL.md` identifies its result and the conditions for reading `references/`. A reference to criteria does not start a second workflow. Reuse already-read current rules; expand only for a new action, uncertainty or changed source. User/project requirements remain authoritative.

## Roles

| Responsibility | Base profile | Additional profiles |
|---|---|---|
| Source discovery | [scout](agents/scout.toml) | — |
| Focused analysis | [analyst](agents/analyst.toml) | [Astra](agents/analyst-astra.toml), [Astra max](agents/analyst-astra-max.toml), [Terra](agents/analyst-terra.toml) |
| Technical decisions | [architect](agents/architect.toml) | [Astra](agents/architect-astra.toml), [Astra max](agents/architect-astra-max.toml) |
| Missing execution graph | [decomposer](agents/decomposer.toml) | — |
| Literal mechanical edits | [mechanical](agents/mechanical.toml) | — |
| Connected implementation | [developer](agents/developer.toml) | [Astra](agents/developer-astra.toml), [Terra](agents/developer-terra.toml) |
| Independent acceptance | [reviewer](agents/reviewer.toml) | [Astra](agents/reviewer-astra.toml), [Astra max](agents/reviewer-astra-max.toml) |
| Literal-only acceptance | [reviewer_fast](agents/reviewer-fast.toml) | — |
| Cross-part acceptance | [integration_reviewer](agents/integration-reviewer.toml) | — |
| A quality-campaign phase | [quality_owner](agents/quality-owner.toml) | [Astra](agents/quality-owner-astra.toml), [Astra max](agents/quality-owner-astra-max.toml), [Terra](agents/quality-owner-terra.toml) |

Role names preserve their authority regardless of model. Ordinary work uses Sol or its bounded Luna/Terra profile. Astra variants are retained for explicit user selection; Astra Max requires an explicit Max request for that work. An Astra main chat does not authorize Astra subagents. The [model budget](skills/codex-orchestration-pact/references/core-contract.md#model-budget) owns this boundary; TOMLs own exact model and effort values. See [consumer defaults](docs/project-local.md#subagent-model-defaults) and [compatibility](docs/compatibility.md) for actual configuration and loading.

The shared contract's [Astra 6.3 behavior](skills/codex-orchestration-pact/references/core-contract.md#astra-63-behavior) applies only to that active model, including Max. It supports independent judgment and authorized task completion without changing the role or model-selection boundaries.

## Design and Figma

Visual criteria cover composition, typography, color, content and relevant states. An audit returns evidence and sufficient corrections within its authorized scope. Figma adds editable structure, component/instance relationships, stable references and recovery after uncertain writes. Read the corresponding procedure only for the action being performed.

Adapted Impeccable and Anti AI Slop methods retain exact revisions and licenses in [design provenance](skills/codex-design-pact/references/sources.md). External detectors remain optional existing tools; using a skill does not install packages or hooks.

## Further documentation

- [Project-local setup](docs/project-local.md): complete import, conditional dependencies and local adaptations.
- [Compatibility](docs/compatibility.md): documented discovery, configuration and evidence limits.
- [Sources](docs/sources.md): primary references and historical provenance.
- [Versioning](docs/versioning.md): one version for the compatible toolkit bundle.
- [Optional evaluation](docs/benchmark.md): a separate user-requested activity; no automatic benchmark or claimed saving.
