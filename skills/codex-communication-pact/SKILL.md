---
name: codex-communication-pact
description: "Prepare or revise a user-facing report, decision, question, or Markdown deliverable when its structure or clarity needs explicit attention."
---

# Communication pact

## Audience and language

Apply the [core contract](../codex-orchestration-pact/references/core-contract.md); reuse it while current. Chat follows the user's language. Newly authored agent messages and artifact files, including user deliverables, documentation and code comments, use concise English unless the user explicitly requests another language. Preserve source quotations, original requirements, identifiers and product locales.

## User-facing Markdown

Make the requested document self-contained: outcome or decision first, necessary evidence, material limits and a next action only when needed. Use headings, lists or tables in proportion to its content. Check the actual file and links before handing it over; an already-required reviewer checks the delivered version. A short question needs no separate report or review role.

Read the [document guidance](references/communication-pact.md#пользовательские-markdown-файлы) for a substantial report, a document with several decisions, or a concrete formatting problem. Routine replies use the core contract without loading templates.

## Compression

State each fact once. Preserve conditions, negation, ordering, uncertainty and evidence. Remove repeated plans, tool narration and procedural fields that do not help the reader decide.

Ordinary delegation may return concise findings inline and let root synthesize them. Only explicit `dispatcher_only` uses [strict file handoff](references/communication-pact.md#строгая-файловая-передача).

## Result

Return the requested message or document with enough context to act. Distinguish a proposed change from an executed change and an unrun check from a successful check.
