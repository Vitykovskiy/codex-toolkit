# Documentation reference

Use the relevant section for the current authoring or review task. Scope, source requirements, permissions and language follow the [core contract](../../codex-orchestration-pact/references/core-contract.md).

<a id="что-фиксирует-текст"></a>
## Current text

Describe the current purpose, contract and necessary reasons in present tense. Put change history in its assigned changelog, commit or report. Preserve history when migration or historical documentation needs it.

Separate implemented facts, target requirements and accepted decisions. Verify an implementation claim against its primary source. If code violates the required contract, document the discrepancy and its basis; changing the description does not resolve the defect. Retain material uncertainty about system behavior.

<a id="description-и-назначение"></a>
## Descriptions

State the document's purpose and scope concisely. A skill description also names its activation condition. Preserve a correct description while purpose, scope and trigger remain unchanged; internal edits alone do not require a rewrite. Correct a misleading description when discovered.

<a id="локальное-изменение"></a>
## Local edits

Change the fragment needed for the request. Verify changed facts and affected names, paths, commands, contracts and links. Keep each detailed rule at one authoritative source; use navigation elsewhere. Creating a document does not authorize enforcement or evaluation infrastructure.

<a id="рефакторинг-существующей-документации"></a>
## Refactoring a document set

1. Establish the requested set and explicit exclusions; distinguish current, normative and historical material.
2. Read the documents in that set, including retained text. Check purpose, sources and consistency; label unavailable evidence.
3. Remove obsolete claims and duplication, retaining contracts, reasons and material limits.
4. Check affected incoming and outgoing links and anchors. Preserve public paths unless their change is authorized. Report concrete exclusions before claiming complete coverage.

<a id="источники-и-границы-знания"></a>
## Sources and uncertainty

Support material implementation, compatibility, external interface and research claims with accessible primary evidence. An unavailable source remains a verification gap. Keep product rules distinct from iteration findings and observations.

<a id="проверка"></a>
## Acceptance

Check the actual text and diff: purpose matches content; facts have sources; required conditions and uncertainty survive; links resolve; coverage matches the request. Use the same criteria for author and already-required reviewer. Semantic inspection does not establish runtime enforcement.

<a id="долговременные-правила-и-итерации"></a>
## Durable rules and iterations

Keep accepted product criteria and preferences separate from reports and observations. Keep AGENTS concise, with invariants and navigation. Only explicit `dispatcher_only` adds the [strict handoff contract](../../codex-long-orchestration/SKILL.md).

<a id="аудит-агентских-инструкций"></a>
## Scoped instruction audit

Apply this during authoring or assigned review of agent instructions, profiles, tool descriptions or routing, including read-only review of existing artifacts. Activate when these artifacts themselves are the subject of the work; limit the audit to that scope and its relevant dependencies. Use the existing author or reviewer and preserve the assigned write permissions.

1. Identify the rule owner, observable trigger, actor, action, result and stopping condition.
2. Check the instruction or change against user intent, instruction priority, permissions, available tools and affected dependencies.
3. Resolve relevant duplication or contradictions at the authoritative owner. Keep exceptions that change behavior.
4. For each trigger or boundary in scope, inspect one applicable case and one nearby case that should not activate it. Record a material result in the existing review; add no separate role or journal.
5. Separate textual consistency, client discovery and observed execution. Execute a real task only when authorized and necessary; otherwise state the remaining gap. New checks or infrastructure follow the core contract.
