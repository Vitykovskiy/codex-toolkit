# Model and reasoning selection

Use only when choosing or changing a configured profile. Preserve explicit user model, budget and execution restrictions and higher-priority live instructions. The existing TOMLs own exact model and reasoning values; this guide does not modify runtime configuration or establish account availability.

## Defaults and explicit Astra use

Apply the [model budget](core-contract.md#model-budget) before selecting a profile. Keep ready work with its current suitable owner. Use Sol 6.2 for ordinary implementation, analysis, decomposition and review. A factual gap needs evidence. For a reasoning gap, narrow the unresolved question and use the suitable Sol owner; complexity and unsuccessful attempts do not activate Astra.

The configured baseline is Sol/medium for analyst, architect, decomposer, developer and quality_owner; Sol/high for reviewer and integration_reviewer. Retained Astra profiles use high after explicit Astra selection; `_astra_max` variants use max only after explicit Astra Max selection. Their availability does not authorize their use. Luna and Terra settings remain unchanged. These are budget defaults, not measured optima.

Reasoning depth follows the assigned profile: medium for ordinary work and high for full independent review. Keep an explicitly authorized Astra assignment bounded by its question and stopping condition, then return ordinary implementation or review to the appropriate baseline owner. An Astra request does not imply Max. Subject profiles use the flat delegation topology; ultra is outside that topology.

Use Sol 6.2/medium for a new main session when configuration is in scope. The user's main-chat picker governs an existing session and does not authorize inherited Astra subagents. A stronger model does not alter strict dispatcher restrictions or expand campaign authority.

## Narrow variants

| Profile | Permitted scope |
|---|---|
| `developer_astra` | An explicitly user-assigned Astra implementation across interacting components; independent review remains separate. |
| `developer_terra` | A local fix with known behavior, dependencies and existing checks. Public API, data schema, access control and cross-module invariants return to developer on Sol. |
| `analyst_terra` | Screen analysis, comparison with explicit requirements and synthesis of supplied material. Conflicting requirements or deep research return to analyst on Sol. |
| `quality_owner_terra` | Observation and UI inventory in one authorized campaign phase. Campaign-wide priorities, complex diagnosis and next-batch selection return to quality_owner on Sol. |
| `reviewer_fast` | Provably literal changes preserving behavior, authority, security and contract meaning. |
| `integration_reviewer` | Named security, compatibility or cross-part criteria, replacing ordinary review only for the coverage it supplies. |

When a narrow variant reaches its boundary, return the material gap and a bounded handoff. Reuse a suitable owner for a small continuation. No mandatory scout/analyst/architect/decomposer ladder is introduced.

## Runtime limits

A spawn override does not defeat pinned custom-agent model or effort values. Select the baseline profile before spawning; setting Sol on an Astra-pinned profile does not change that profile. For generic subagents, set both model and effort explicitly or use verified effective `agents.default_subagent_model` and `agents.default_subagent_reasoning_effort` values that satisfy the assignment's budget, normally Sol/medium. Reuse current configuration evidence; a configured Astra override does not qualify for ordinary delegation. If the host cannot honor the choice, preserve the core budget boundary rather than silently inheriting Astra.

Never silently replace an explicitly requested unavailable model; report the exact limitation. Configured values, loaded profiles and observed behavior are distinct facts. Keep account-specific speed and context-window settings outside portable defaults. Ordinary coordination may select a profile directly; strict root follows the subject owner's routing descriptor subject to the same model budget. A stale descriptor does not authorize an Astra launch.

For a separately requested cost comparison, use [benchmark methodology](../../../docs/benchmark.md); selection does not launch an evaluation.
