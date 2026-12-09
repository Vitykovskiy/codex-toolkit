# Communication reference

Use the relevant section for a substantial document, a consequential decision or a concrete clarity problem. Routine communication follows the [core contract](../../codex-orchestration-pact/references/core-contract.md).

<a id="плотность-и-доказательства"></a>
## Density and evidence

Lead with the outcome and consequence. Include decisive evidence, conditions and material uncertainty. Report checks as performed, unrun or unavailable with the relevant reason. A planned command or another agent's unsupported assertion is not evidence of execution.

<a id="технические-обозначения"></a>
## Technical notation

Preserve identifiers, commands, API fields, errors, numbers and units exactly. Explain an internal term when its role affects the reader's decision. Quote only the decisive part of a log.

<a id="разногласие-и-исправление-объяснения"></a>
## Disagreement and clarification

Assess proposals using evidence, implementation cost, risk and compatibility. When an explanation is unclear, restate the decision, effect and next action in plain language.

<a id="строгая-файловая-передача"></a>
## Strict file handoff

Only explicit `dispatcher_only` applies the [long-orchestration contract](../../codex-long-orchestration/SKILL.md): the subject owner prepares the content and root forwards its reference and process status. Keep subject content out of its envelope. Ordinary delegation may return concise findings inline for root to synthesize.

<a id="пользовательские-markdown-файлы"></a>
## User-facing Markdown files

Use the language policy in the core contract: newly authored artifact files are concise English unless the user explicitly requests another language. Preserve quotations and source requirements; avoid duplicate translations.

<a id="содержание-и-структура"></a>
### Content and structure

Begin with the answer, result or decision requested. Group independent topics with headings only where helpful. Cover the requested scope, explain material findings and retain conditions that could change a decision. Keep necessary reasoning in the delivered document; link detailed evidence separately. A short question can remain a few paragraphs.

<a id="оформление-и-ссылки"></a>
### Formatting and links

Separate Markdown blocks with blank lines, close code fences and keep lists correctly nested. Use tables for comparable values. Give links clear labels and valid targets for the recipient's environment; preserve exact paths and evidence locations. Literal `\n` text does not replace a newline.

<a id="содержание-по-виду-сообщения"></a>
### Content by message type

| Type | Include when relevant |
|---|---|
| Report or final result | Outcome, evidence, check status, material limits and next action |
| Decision question | Exact question, necessary context, consequential options, recommendation and dependent work |
| Progress or blocker | Confirmed state, remaining uncertainty, its effect and next action |

<a id="проверка-перед-передачей"></a>
### Handoff check

Check the actual delivered text for coverage, unsupported claims, repetition and broken links. Inspect rendering only when an existing permitted preview helps resolve a formatting risk; distinguish source inspection from preview.

An already-required independent reviewer checks the delivered version. Recheck affected text after a correction; a presentation-only change does not require rerunning unrelated accepted implementation. This contract creates no additional reviewer, report schema or approval stage.
