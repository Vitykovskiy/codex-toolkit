# Codex toolkit

Use the short [core contract](skills/codex-orchestration-pact/references/core-contract.md) for scope, original sources, verification and language. Reuse it when already read and current. User chat follows the user's language; newly authored artifacts and agent-to-agent messages use concise English, with original quotations and required product locales preserved.

## Work selection

Implement a ready instruction/profile specification as one connected task. Load only the skill and reference sections needed for the current action. The [route table](skills/codex-orchestration-pact/SKILL.md#portable-route-table) owns coordination; `agents/*.toml` own configured model and reasoning values.

Ordinary coordination may assign bounded work, read concise results and supporting evidence, and synthesize the outcome. Preserve the original request and ordered corrections as authoritative sources. Apply the reference-only dispatcher boundary only to an explicitly requested or resumed `dispatcher_only` workflow.

For authoring or assigned review of durable agent instructions, profiles, tool descriptions or routing, apply the [scoped instruction audit](skills/codex-documentation-pact/references/documentation-pact.md#аудит-агентских-инструкций) within the existing role, including read-only review. Preserve substantive requirements, role authority and acceptance criteria when simplifying their wording.

## Repository boundaries

`skills/` and `agents/` are canonical sources. Preserve public names, paths, unrelated edits, license/provenance records and `backup/**`. Keep the release number only in [CHANGELOG](CHANGELOG.md); follow [versioning](docs/versioning.md).

Use session authorization for installations, dependencies, hooks, services, consumer-repository changes, commits, pushes, PRs and releases. Editing an instruction alone does not authorize installing or exercising it. New auxiliary validation or measurement infrastructure requires a direct request for that deliverable; existing permitted checks and normal source inspection remain available.

## Completion

Check the changed instructions and applicable references for consistency. Distinguish implementation, independent acceptance and observed runtime behavior. Report omitted or unavailable checks accurately; source validation establishes no measured token saving or successful client loading.
