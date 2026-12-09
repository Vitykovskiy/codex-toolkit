---
name: codex-documentation-pact
description: "Create, update, review, or restructure documentation and durable instructions, including agent profiles, tool descriptions, and routing rules."
---

# Documentation pact

Apply the [core contract](../codex-orchestration-pact/references/core-contract.md); reuse sources already read and still current.

<a id="процедура"></a>
## Procedure

1. Establish the requested document or fragment, its audience, purpose and authoring or read-only review mode. Separate current behavior, target requirements, accepted decisions and historical records.
2. Verify changed factual claims against their primary sources. Keep one owner for each detailed rule and link to it; retain material reasons, limits and uncertainties.
3. In authoring mode, write the current contract clearly; in read-only review, evaluate it and return findings without editing it. Preserve a correct `description` unless the purpose, scope or skill trigger changes.
4. Check the actual text, affected links and consistency with the request. A local edit checks its dependencies; an explicit whole-set refactor covers the requested set. Use an independent reviewer only where already required.

## Conditional references

| Condition | Read |
|---|---|
| Confusion between current behavior and change history | [Current text](references/documentation-pact.md#что-фиксирует-текст) |
| Changing a document purpose or skill trigger | [Descriptions](references/documentation-pact.md#description-и-назначение) |
| Refactoring a whole document set | [Refactoring](references/documentation-pact.md#рефакторинг-существующей-документации) |
| Creating, updating or reviewing agent instructions, profiles, tool descriptions or routing | [Scoped instruction audit](references/documentation-pact.md#аудит-агентских-инструкций) |
| A substantial user deliverable or formatting problem | [Communication guidance](../codex-communication-pact/SKILL.md#user-facing-markdown) |

## Result and acceptance

Deliver the requested text or review findings, with supported claims, working references and explicit material gaps. A proposed rule is not an implemented capability. Authoring instructions ends with those instructions; creating enforcement, evaluation or process automation remains a separate deliverable under the core contract.
