---
name: "codex-web-verification"
description: "Check a running web scenario in a browser and report observed behavior, visual evidence, and gaps against sourced expectations."
---

# Browser verification

## Inputs and tool

Identify the scenario, current `expected` source, application environment, allowed data, and required states/sizes. Apply the [core contract](../codex-orchestration-pact/references/core-contract.md), reusing it when already current. This procedure observes the product; fixes require an authorized implementation task.

Use global `playwright-cli` with headless Chrome and a temporary profile by default. An explicit user/project browser, tool, or profile requirement takes precedence. Follow that choice throughout the check. Manual CLI interaction needs no new test/spec, configuration, or project automation. Installations and new checking tools require authorization for those actions.

Establish application, browser/CLI, authentication, backend, and data availability. If a required prerequisite is unavailable, identify it and preserve `unable_to_verify`; another tool requires explicit user/project direction. Source analysis does not replace browser observation.

## Work and references

Read the [browser checklist](references/browser-checklist.md) when starting the scenario or collecting/comparing evidence. Start the app by its project instructions, use current snapshots for element references, and refresh them after navigation/state changes. Compare `expected` with `observed` at meaningful steps; include applicable success/error paths and target sizes.

Inspect relevant console/network events, distinguish causally related failures from unrelated noise, retain evidence actually produced, and close the session. API mocks establish only their controlled scenario.

| Additional condition | Read or apply |
|---|---|
| Visual-quality judgment is requested | Applicable [design criteria](../codex-design-pact/references/design-quality.md#result-criteria) |
| Accessibility is explicitly in scope and permitted by project rules | Keyboard, focus, roles, and accessible-name checks in the browser checklist |
| Independent acceptance is required | Reviewer obtains their own current observation against the same criteria |

## Result

Return `passed`, `failed`, or `unable_to_verify` per scenario with conditions, expected/source, observed, and actual evidence. Compare images only under comparable browser, viewport, and data conditions. Report performance numbers only after measurement with method and units; detector output covers only its own criterion.
