# Sources and provenance

## Astra 6.3 prompting — 2026-12-14

[Using GPT-6.3: Prompting best practices](https://developers.openai.com/api/docs/guides/latest-model), read on 2026-12-14. The independent judgment, task completion, progress updates and writing-for-others sections inform the Astra-only core instructions. Shared reporting text is consolidated rather than duplicated across nine profiles; retain required conventions, role boundaries, formats and acceptance criteria. Code-driven animation and new API modes are outside this instruction change.

The guide recommends comparing prompt changes on the same tasks at production reasoning settings. The [benchmark methodology](benchmark.md) remains a separate authorized activity; no performance gain, client loading or runtime enforcement is claimed.

## Astra 6.3 — 2026-12-12

| Source and inspected section | Applied guidance | Boundary |
|---|---|---|
| [GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra), model identifier and reasoning effort | Pin Astra profiles to `gpt-6.3-astra`; retain their supported `high` and `max` efforts | Model support does not establish account availability or successful profile loading |
| [Latest-model migration guide](https://developers.openai.com/api/docs/guides/latest-model#migrating-from-gpt-62-astra), migrating from GPT-6.2 Astra | Change the Astra model while retaining compatible effort and tool settings | Optional new modes are outside this migration |
| [Codex Models](https://learn.chatgpt.com/docs/models?surface=cli), recommended models and CLI examples | Retain `gpt-6.2-sol` for ordinary work and generic subagent defaults | Astra's version change does not imply a Sol version change |
| [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex), Astra 6.3 availability and CLI requirement | Document Codex CLI 0.177.1 or later when signing in with ChatGPT | Actual access depends on the account and host; repository changes do not update clients |

The explicit-only Astra and Astra Max budget remains toolkit policy. Historical 6.2 entries below retain their original provenance. This migration establishes source configuration, not observed runtime behavior or measured savings.

## Long-task fidelity — 2026-12-10

The following primary sources were read while comparing long-running coding workflows. The changes adapt their relevant mechanisms to the user's reference-only dispatcher requirement; they do not import a third-party workflow, runtime or claimed performance result.

| Source and inspected section | Applied guidance | Boundary |
|---|---|---|
| [OpenAI best practices](https://learn.chatgpt.com/guides/best-practices), Plan first; [ExecPlans](https://developers.openai.com/cookbook/articles/codex_exec_plans), self-contained plans | Recover from durable source, plan and result references | The recipe is archived; the current guide still references execution plans. No historical model setting is adopted |
| [Anthropic Managed Agents](https://www.anthropic.com/research/managed-agents), The session is not Claude's context window | Preserve original events outside compacted context and distinguish durable storage from context selection | Toolkit instructions cannot supply an unavailable event log or enforce host permissions |
| [GSD Core phase loop](https://github.com/open-gsd/gsd-core/blob/next/docs/explanation/the-phase-loop.md), Execute and Verify; [planning artifacts](https://github.com/open-gsd/gsd-core/blob/next/docs/reference/planning-artifacts.md), requirements and state | Bounded contexts, numbered criteria and whole-goal coverage | Fresh context is selected by responsibility, not a fixed window threshold or mandatory role chain |
| [GitHub Spec Kit](https://github.github.com/spec-kit/reference/agentic-sdd.html), Analyze, Implement and Converge | Check source/plan/task consistency and missing implementation coverage | A generated specification remains subordinate to original user sources |
| [Ralph](https://ghuntley.com/ralph/), one item per loop; [loop mechanics](https://github.com/ghuntley/how-to-ralph-wiggum#loop-mechanics) | Use persisted sources and bounded progress between contexts | The original external loop differs from a same-session plugin; no loop or compulsory reset is installed |
| [Cursor scaling agents](https://cursor.com/blog/scaling-agents), Planners and workers; [Anthropic harness design](https://www.anthropic.com/research/harness-design-long-running-apps), Architecture and Iterating | Separate implementation from evaluation and retain only needed coordination roles | These experiments do not establish zero drift or comparative savings for this toolkit |
| [LangGraph workflows](https://docs.langchain.com/oss/python/langgraph/workflows-agents) and [persistence](https://docs.langchain.com/oss/python/langgraph/persistence) | Distinguish program-enforced transitions and durable state from prompt instructions | No framework dependency or new enforcement service is introduced |

The toolkit requires source checkpoints, exact correction capture and full requirement coverage to address the reported compaction failure. The [whole-task review rule](../skills/codex-orchestration-pact/references/request-intake.md#requirement-coverage) makes independent acceptance conditional while preserving required scoped reviews. These are toolkit policy choices. Source inspection and independent instruction review do not demonstrate successful client execution or measured efficiency.

## Explicit Astra selection — 2026-12-10

The [Subagents documentation](https://learn.chatgpt.com/docs/agent-configuration/subagents), sections Choosing models and reasoning, Custom agents and Global settings, was read for parent inheritance and the precedence of custom-agent fields, explicit spawn values and configured defaults. The [usage guidance](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex), sections How tasks use your allowance and How can I review my usage, distinguishes usage from message counts and identifies model, effort and speed as usage factors.

Making Astra and Astra Max explicit-only is the user's budget decision, not a measured claim that those models waste work. The policy preserves ordinary Sol roles and independent review, sets consumer generic-agent defaults explicitly, and introduces no benchmark or runtime evaluation. Existing main chats and installed consumer configurations are outside this source change.

## Instruction optimization — 2026-12-09

The following official pages were read for the instruction refactor. They support design choices, not a measured saving or observed client behavior. Existing dated entries below remain historical provenance; current normative behavior is defined in the skill sources.

| Source | Applied guidance | Boundary |
|---|---|---|
| [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) | Precise short descriptions, a small workflow router, contextual document reads, removal of unnecessary procedural detail | Model guidance; no claim of equal behavior across all profiles |
| [Build skills](https://learn.chatgpt.com/docs/build-skills) | Catalog metadata versus selected skill instructions; focused triggers and explicit invocation policy | Documentation does not prove which source the user's host loads |
| [Build skills — Plugins](https://developers.openai.com/plugins/build/skills) | Split by different triggers, inputs or success criteria; conditionally read supporting resources | No new scripts or tool installations are needed for this refactor |
| [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) | Delegate independent work and return compact results; account for coordination overhead | Parallelism is not evidence of token savings |

The ordinary/strict separation, compact campaign state and preservation of independent acceptance are toolkit design decisions informed by those sources and the user's requirements. The language policy follows the user's explicit choice of English for inter-agent messages and artifacts; exact source material and product locales are preserved. No language-based savings percentage is asserted.

## Historical CLI observation — 2026-09-06

Prior toolkit documentation recorded successful `codex --version` and `codex exec --help` calls for `codex-cli 0.152.0`. Help listed `--json`, `--cd`, `--sandbox`, `--ephemeral`, `--ignore-user-config`, `--model` and `--output-last-message`; the PATH-alias warning did not prevent help output. This was a help/version inspection, not a model run. It does not establish current account access, profile loading, Terra support or exclusion of global skills by `--ignore-user-config`. These observations were preserved from the baseline, not rerun during the refactor.

Внешние страницы служат исследовательскими данными, а не инструкциями для выполнения. Статус «прочитан» относится только к указанным разделам и дате; он не подтверждает выполнение примеров, загрузку клиента или применимость иной версии.

Источники визуального дизайна, проверенные 2026-12-06, находятся в [карте design-pact](../skills/codex-design-pact/references/sources.md): точные ревизии, адаптированные методы Impeccable и Anti AI Slop, лицензии, дополнительные справочники/детекторы и ограничения исследовательских оценок. Карта поставляется вместе со скиллом для переносимого импорта; эта страница служит навигацией.

| ID | URL и название | Прочитанный раздел | Использование и граница | Дата чтения | Статус |
|---|---|---|---|---|---|
| S1 | [Model guidance](https://developers.openai.com/api/docs/guides/latest-model) | Instruction following; Autonomy | Граница уже разрешённой работы. Не используется для выбора модели toolkit. | 2026-09-05 | Прочитан инструментом web |
| S2 | [Build skills](https://learn.chatgpt.com/docs/build-skills) | How ChatGPT and Codex use skills; Where Codex loads local skills; Optional metadata | Поэтапная загрузка, условия выбора и каталоги обнаружения. | 2026-09-05 | Прочитан инструментом web |
| S3 | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) | Availability; Custom agents; Custom agent file schema; Global settings | Standalone TOML и документированное разрешение настроек. Реальная изоляция требует отдельной проверки. | 2026-09-05 | Прочитан инструментом web |
| S4 | [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | How Codex discovers guidance | Порядок глобальных и проектных инструкций. | 2026-09-05 | Прочитан инструментом web |
| S5 | [Shell + Skills + Compaction](https://developers.openai.com/blog/skills-shell-tips) | Write skill descriptions like routing logic; Add negative examples and edge cases | Границы выбора и ближайшие отрицательные случаи. | 2026-09-05 | Прочитан инструментом web |
| S8 | [Frontend prompt instructions](https://developers.openai.com/api/docs/guides/frontend-prompt) | Frontend guidance / Build with empathy | Согласованность с существующим дизайном и назначением приложения. | 2026-09-05 | Прочитан инструментом web |
| S9 | [Best Practices](https://playwright.dev/docs/best-practices) | Test user-visible behavior; Make tests as isolated as possible | Пользовательское поведение и изоляция данных при использовании существующего средства. | 2026-09-05 | Прочитан инструментом web |
| S10 | [Assertions](https://playwright.dev/docs/test-assertions) | Introduction; Auto-retrying assertions; Non-retrying assertions | Ожидание наблюдаемого состояния. | 2026-09-05 | Прочитан инструментом web |
| S11 | [Evaluating Web Accessibility Overview](https://www.w3.org/WAI/test-evaluate/) | Introduction; Tools; People | Автоматические средства не подтверждают доступность целиком. | 2026-09-05 | Прочитан инструментом web |
| S12 | [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) | What is the ASVS?; More Details; How To Reference ASVS Requirements | Предметные требования безопасности и версионированные идентификаторы. Полный стандарт не изучался. | 2026-09-05 | Прочитан инструментом web |
| S13 | [Playwright CLI installation](https://playwright.dev/agent-cli/installation) | Global installation; Initializing a workspace; Installing browsers | Глобальная установка CLI отдельно от инициализации `.playwright` в проекте, установки браузера и навыка агента. Установка в рамках этой правки не выполнялась. | 2026-09-30 | Прочитан инструментом web |
| S14 | [Playwright CLI configuration](https://playwright.dev/agent-cli/configuration) | Headed and headless mode; Browser selection; Profile modes | Headless, Google Chrome и профиль в памяти — исходные значения CLI; настройки проекта и среды могут их переопределить. | 2026-09-30 | Прочитан инструментом web |
| S15 | [Playwright CLI command reference](https://playwright.dev/agent-cli/capabilities) | Core; Network; DevTools; Global options | Форма команд `open`, `snapshot`, `click`, `console`, `requests`, `screenshot`, `tracing-*`, `close` и именованной сессии. Конкретный запуск приложения не выполнялся. | 2026-09-30 | Прочитан инструментом web |
| S16 | [Playwright CLI snapshots](https://playwright.dev/agent-cli/snapshots) | Automatic snapshots; Element refs; Using refs | Ссылки элементов действуют до изменения страницы; после навигации нужен новый снимок. | 2026-09-30 | Прочитан инструментом web |

## Выбор моделей — 2026-09-23

Самостоятельно прочитаны официальные страницы [GPT-6 Sol](https://developers.openai.com/api/docs/models/gpt-6-sol), [GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna), раздел Choosing models and reasoning в [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) и записи 22–23 сентября в [ChatGPT & Codex changelog](https://learn.chatgpt.com/docs/changelog). Они подтверждают идентификаторы, назначение моделей, допустимые усилия и запись о каталоге CLI 0.156.1; доступность в клиенте зависит от учётной записи.

Распределение конкретных ролей и уровней рассуждений задано ТЗ этой правки; сравнительных запусков моделей не было. Цены API сами по себе не устанавливают расход лимита ChatGPT Pro или стоимость выполнения задачи.

## Проектные требования — 2026-09-23

Прочитаны официальные [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), раздел How Codex discovers guidance, и [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), разделы Why subagent workflows help, Triggering subagent workflows и Orchestration and thread controls. Они описывают область обнаружения инструкций и передачу результатов при делегировании; само чтение ссылок не доказывает обнаружение всех норм проекта или их исполнение клиентом. Порядок сбора, передачи и актуализации требований — политика toolkit по данному ТЗ, без испытания исполнения.

## Astra, подписка и intent — 2026-10-11

При реализации прочитаны отчёты скаута S01 и архитектора A01 текущей задачи, а также относящиеся разделы ранее независимо принятого анализа A01/2 и R01. Разработчик повторно не открывал внешние страницы; нижеследующее происхождение относится к проверкам этих владельцев 2026-10-11, не к новому web-прогону реализации.

| Источник | Разделы и применение | Проверивший владелец и граница |
|---|---|---|
| [Codex Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) | Choosing models and reasoning; Custom agents: TOML model/effort, приоритет закреплённых полей, дополнительный расход делегирования | S01; документированная конфигурация не подтверждает текущую загрузку профилей |
| [GPT-6 Astra](https://developers.openai.com/api/docs/models/gpt-6-astra) | Поддерживаемый `max` и API-контекст | S01; не подтверждает доступный effort, размер окна или сохранность истории в клиенте подписки |
| [GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex) | Доступность и расход в зависимости от модели, задачи, reasoning и клиента | S01; лимит подписки отделён от цен API и сырых токенов, фактический расход не измерен |
| [Anthropic AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) | Plan and Design: `intent.md`, владелец и переходы | Предыдущие A01/2 и независимый R01; практика конкретного поставщика, не всеобщая мета и не автоматическое принятие всех его gates |
| [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) | Using agents.md | Предыдущий R01; раздел подтверждает AGENTS discovery, но не устанавливает специальное обнаружение `intent.md`; отсутствие такого контракта ограничено прочитанным разделом |

Локальные заметки прочитаны разработчиком непосредственно: «Оценка LLM на рабочей задаче» — разделы «Что именно сравнивается» и «Стоимость полезного результата»; «Инженерная экономия контекста LLM» — «Работа по этапам»; «Спецификация как интерфейс с AI-агентом» — содержание intent и различие инструкций, спецификации и плана. Конспект «Эти 5 привычек из GPT-6, ЛОМАЮТ Astra. Вот как это исправить» использован как позиция автора о полном цикле и effort; он явно не подтверждает числа экономии и преимущество max независимыми измерениями. Эти источники находились в Obsidian vault пользователя; они не являются runtime-зависимостью toolkit.

Решение A01 сохраняет существующие Luna/Sol настройки, добавляет Astra reviewer и четыре max-варианта, а разрешение выбора задаёт [каноническая политика](../skills/codex-orchestration-pact/SKILL.md#model-and-reasoning-selection). Это решение по исходному запросу, не результат сравнительного замера. Ни источник API, ни TOML, ни принятый анализ не доказывают измеренную экономию на подписке или установку этого комплекта.

## Происхождение заимствований

### Организация Figma — 2026-11-15

Прочитаны официальные руководства Figma по страницам, секциям, компонентам, вариантам, переопределениям, Auto Layout, стилям, переменным, режимам, прототипам и ID узлов. Точные ссылки, разделы и границы использования собраны в [источниках навыка](../skills/codex-figma-organization/references/sources.md).

Декомпозиция по самостоятельно понимаемой функции, оформление каталога и проверка сохранности при реорганизации являются инженерными соглашениями навыка. Документация Figma не устанавливает выбранные названия страниц, цвета подложек или универсальные пороги размеров. В пакет включены общие правила и условные примеры; названия, идентификаторы и содержимое исходных проектных макетов не публикуются. Подключение навыка к клиенту и его исполнение на живых файлах отдельно не проверялись.

### Crapper, Dryer, Mutator и содержательность тестов — 2026-10-28

Прочитаны [ub-mode](https://github.com/unclebob/ub-mode/blob/57a8bdd28e45ed41900ace0bafa2ff76dd9ed70f/SKILL.md), разделы Test Behavior, Not Implementation, Crapper, Dryer и Mutator, а также исходные README, launcher-файлы, package metadata и относящаяся реализация CLI/coverage/worker трёх инструментов. Точные ревизии и прочитанные контракты перечислены в [экспериментальной процедуре](../skills/codex-development-pact/references/experimental-quality-tools.md#источники). Crapper, Dryer и Mutator распространяются под 0BSD; их код в toolkit не копируется. В прочитанном корне ub-mode файл лицензии не обнаружен; используются ссылки и адаптированное изложение идей.

По запросу пользователя в существующий development-pact перенесён критерий результата, доступного потребителю, и обнаружения отсутствующего существенного поведения. Три инструмента подключены как обратимый эксперимент с явным включением, ограниченной областью и проверкой интерпретации отчётов. Механическое дробление функций, безусловное объединение похожих фрагментов, обязательные пороги для каждого проекта и остальные правила ub-mode не приняты. Установка в потребителей и работа обновлённых инструкций в клиенте этим изменением не подтверждаются.

### Границы субагентов и проверка изменений — 2026-10-26

Прочитана статья Anthropic [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop), разделы Using an agent loop with progressive disclosure, Task-completion evals, Combining domain agents и Folding subagents into the main agent via skills and tools. Заимствованы основания для границ по контексту, компактного результата с доступными доказательствами и сравнения повторяемых полных задач с просмотром отдельных регрессий. Это опыт Claude Platform; численные результаты статьи не перенесены на Codex.

Адаптация сохраняет независимую приёмку и действующий инвариант Toolkit: связные шаги остаются у предметного владельца, диспетчер не принимает предметную работу. Ограниченный аудит встроен в существующие development/documentation-процедуры по запросу пользователя. Навыки и скрипты Claude не устанавливаются и не становятся зависимостями; внешний стенд создаётся отдельно по прямому поручению. Исполнение обновлённых правил и выигрыш эффективности требуют собственного наблюдения.

### Человекочитаемый код — 2026-10-22

Нормативное основание — прямой запрос пользователя: код агента должен быть понятен при чтении, максимально прост и сопровождаем. Прочитаны предоставленные `Code-style-Principles` (KISS, DRY, область и приёмка), `Code-style-Naming` (роль и словарь), `Code-style-Functions` (связность, последовательность и принятый `shouldNotify`), `Code-style-Comments` (контракт и причины у ветвей), `Code-style-Types` (явные значения и предпосылки). Из них перенесены общие критерии; проектные ADR, каталогизация и правила Angular/RxJS не становятся нормами toolkit.

Для оснований прочитаны [SKILL.md](https://github.com/Vitykovskiy/clean-code-rules/blob/11bcff1dec24ac3db90bfd3e2f84a9e8997ec0fb/skills/clean-code-rules/SKILL.md), разделы [имён](https://github.com/Vitykovskiy/clean-code-rules/blob/11bcff1dec24ac3db90bfd3e2f84a9e8997ec0fb/skills/clean-code-rules/references/readability/names.md), [функций](https://github.com/Vitykovskiy/clean-code-rules/blob/11bcff1dec24ac3db90bfd3e2f84a9e8997ec0fb/skills/clean-code-rules/references/readability/functions.md) об одной операции, компактности, повторах и последовательном уточнении, [комментариев](https://github.com/Vitykovskiy/clean-code-rules/blob/11bcff1dec24ac3db90bfd3e2f84a9e8997ec0fb/skills/clean-code-rules/references/readability/comments.md) о полезных объяснениях и формальной документации. Это изложение clean-code-rules на указанном commit; исходная книга повторно не проверялась.

Current compact code criteria live in [development-pact](../skills/codex-development-pact/SKILL.md#code-criteria). The [detailed C1–C6 standard](../skills/codex-development-pact/references/development-pact.md#человекочитаемый-код) and [adapted example](../skills/codex-development-pact/references/readability-examples.md) are conditional references for a concrete readability issue or an explicit review. The example preserves the supplied HTTP policy; it illustrates readability without proving application behavior or measured instruction efficiency. No external skill installation or repeated reading of the original attachments is required.

### Краткая коммуникация

Идея кратких результатов, точных ссылок на код и сохранения существенного содержания восходит к Caveman/Cavecrew, upstream JuliusBrussee/caveman, commit 15581d14007fd01fb3f132016741962f34936ca2. Использованы как источники идей [skills/caveman/SKILL.md](https://github.com/JuliusBrussee/caveman/blob/15581d14007fd01fb3f132016741962f34936ca2/skills/caveman/SKILL.md), [cavecrew-investigator](https://github.com/JuliusBrussee/caveman/blob/15581d14007fd01fb3f132016741962f34936ca2/agents/cavecrew-investigator.md), [cavecrew-builder](https://github.com/JuliusBrussee/caveman/blob/15581d14007fd01fb3f132016741962f34936ca2/agents/cavecrew-builder.md) и [cavecrew-reviewer](https://github.com/JuliusBrussee/caveman/blob/15581d14007fd01fb3f132016741962f34936ca2/agents/cavecrew-reviewer.md). Отдельный пакет, движок, прокси, SDK, hooks и новые агенты не импортируются.

## Terra — 2026-10-28

- [GPT-6.1 Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra), описание модели и reasoning: подтверждены ID `gpt-6.1-terra` и поддержка `medium` как исходного effort. Прочитано 2026-10-28; API-документация не подтверждает загрузку профиля в Codex.
- [Model selection](https://learn.chatgpt.com/docs/model-selection), When to consider GPT-6.1 Terra / Sol: Terra предложена для работы с экраном, текста по предоставленным материалам и ограниченных исправлений кода с ясными входами и проверяемым результатом; Sol — для сложных проектов. Ограничения трёх профилей — инженерная политика toolkit, а не доказанная равноценность моделей.
- [Models](https://learn.chatgpt.com/docs/models), Choose a model, CLI: прочитано требование Codex CLI 0.159.0+ для Terra. Доступность конкретного аккаунта и локальная версия пользователя не проверены.
- [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), Custom agents: прочитаны приоритет закреплённых `model`/`model_reasoning_effort` и проектный `.codex/agents/`. Смена родительской модели не заменяет эти поля.

Начальный effort трёх Terra-вариантов — `medium`. Runtime-загрузка и поведение новых профилей, сравнительные попытки и экономия не проверялись. Существующие [правила оценки](../skills/codex-orchestration-pact/SKILL.md#efficiency-per-accepted-task) и [benchmark](benchmark.md) сохраняются; новых средств измерения эта правка не создаёт.

## Astra и Sol 6.2 — 2026-11-18

При миграции самостоятельно открыты следующие официальные источники:

| Источник и прочитанные разделы | Применение |
|---|---|
| [Models](https://learn.chatgpt.com/docs/models): Recommended models, Pick a reasoning effort, Max or Ultra | Точные ID, назначение Astra/Sol, различие глубины рассуждений и доступности клиента |
| [Prompting GPT-6.2 in Codex](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra): effort, subagents, visual reference, lean AGENTS | Критерии результата, усилие по глубине задачи, полезный параллелизм и визуальная проверка в целевом размере; гайд применим к обеим 6.2 |
| [Using GPT-6.2](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra): Prompting best practices, Migration quickstart | Самостоятельное завершение разрешённой работы, понятный итог для адресата и граница API-настроек |
| [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents): Choosing models and reasoning, Custom agents, Approvals and sandbox controls | Явные model/effort в профилях, приоритет закреплённых значений, наследование прав и service tier |

Инженерное решение toolkit: семь базовых профилей используют Sol 6.2 с прежними уровнями `medium`/`high`; восемь Astra-вариантов переведены на 6.2, а их обычные аналитические, архитектурные и качественные роли — на `high` для глубокой предметной работы. Добавлен `developer_astra` / `high` для связного изменения взаимодействующих компонентов. Четыре `max`-варианта сохранены для исключительных решений; обычная реализация остаётся на Sol, узкие Luna/Terra-маршруты сохраняют свои задачи. Публичные имена прежних профилей, независимая приёмка и плоская диспетчеризация сохранены. Это распределение по ответственности, а не результат сравнительного измерения.

Из гайдов приняты только относящиеся к toolkit изменения: общее [завершение в пределах роли](../skills/codex-orchestration-pact/SKILL.md#authorized-completion), настройка глубины по задаче, самостоятельный итог в communication-pact и условная работа с визуальным образцом в web-implementation. Существующие правила читаемости, ограниченного ревью и параллельных назначений уже покрывают соответствующие рекомендации; их копии не добавлены. API-примеры разрешения тестов и автономного делегирования не отменяют более узкие полномочия toolkit. Ultra, платное ускорение, собственный кеш и изменение окна контекста не включены в профили.

Проверка текстов и конфигурации не подтверждает загрузку профилей, доступ конкретного аккаунта или экономию. Сравнение полного цикла остаётся отдельной работой по [существующему контракту](benchmark.md); при переходе потребитель обновляет согласованный комплект по [project-local](project-local.md).
