# Compatibility and loading

Source format, documented discovery, actual loading and observed behavior are separate evidence levels. This toolkit supplies instructions and profiles; it does not change the host's permissions, available models, scheduler or context transport.

## Skills

The 15 skills use Markdown with YAML `name` and `description`; `agents/openai.yaml` carries interface metadata and invocation policy. The initial catalog and a selected skill's full instructions are different context layers. Keep trigger descriptions precise and load references only for their stated conditions. See [Build skills](https://learn.chatgpt.com/docs/build-skills).

Communication is explicitly selected or reached through common rules. Strict long orchestration is reached by an explicit request or continuation of a strict workflow. Product quality retains a narrow natural-language campaign trigger; general requests to optimize or improve a known task do not start a campaign. Inspect the installed `agents/openai.yaml` for the actual policy rather than inferring it from a directory name.

Codex documents repository `.agents/skills` discovery, user/admin/system locations, skill symlinks and separate entries for duplicate names. These rules do not prove that a particular project-local copy was loaded. Confirm the selected source path when a local and global name coexist. Skill symlink support does not establish profile-symlink or Windows-junction support.

## Agent profiles

The 22 TOML profiles retain `name`, `description`, `developer_instructions`, `model`, `model_reasoning_effort` and `sandbox_mode`. The configured values are authoritative source settings, not evidence of effective runtime configuration. Read [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) for the current client's precedence, approval and sandbox behavior.

Profile names, reasoning effort and role authority remain stable. The nine Astra profiles pin `gpt-6.3-astra`: five use `high`, and four `_astra_max` variants use `max`, both supported by the [model documentation](https://developers.openai.com/api/docs/models/gpt-6.3-astra). Sol profiles and generic subagent defaults remain on `gpt-6.2-sol`, the current Sol model in [Codex Models](https://learn.chatgpt.com/docs/models?surface=cli); Luna/Terra settings are unchanged.

For Codex CLI with ChatGPT login, Astra 6.3 requires [version 0.177.1 or later](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex). Consumer copies must adopt the updated Astra profiles to change their pinned model. Updating this repository does not change an installed copy or establish account access.

Astra requires an explicit user assignment to Astra; Astra Max additionally requires an explicit Max request under the [model budget](../skills/codex-orchestration-pact/references/core-contract.md#model-budget). Complexity, retries and a main-chat model choice do not permit automatic escalation. `reviewer_fast` remains literal-only; behavioral, semantic, security and cross-part acceptance use the appropriate full reviewer on Sol unless the user explicitly selects Astra.

Adopt the updated core contract and nine Astra profiles together. The [Astra 6.3 behavior](../skills/codex-orchestration-pact/references/core-contract.md#astra-63-behavior) section applies only to that active model and owns the shared Astra subject reporting rule. It changes instructions, not model settings, runtime permissions or independent acceptance. No improvement in performance or cost is established without comparable runs.

Pinned custom-agent settings can differ from a parent's requested spawn defaults. Changing the parent does not update TOML values. Parent permissions and live runtime restrictions still apply; `workspace-write` in a file does not independently grant access. Availability, supported effort, service tier and context window depend on the actual host and account. Consult current [Models](https://learn.chatgpt.com/docs/models) when using a profile; toolkit edits do not install a model or prove support.

For generic Codex subagents, the [consumer configuration](project-local.md#subagent-model-defaults) pins both default model and effort to Sol/medium. Explicit spawn settings and custom-agent fields can override those defaults, so the coordinator must also apply the selection gate before spawning. These instructions and defaults are not a host-enforced spending cap and do not change an existing main chat or already-running agents. ChatGPT Work uses its own supported controls; a local Codex configuration does not configure Work.

## Ordinary and strict coordination

Ordinary coordination accepts bounded assignments, concise subject results and material evidence. A coordinator may synthesize the result while preserving original requirement references and independent review. This is the default coordination contract.

Only explicit/resumed `dispatcher_only` restricts root to process metadata and artifact references. Subject owners write and read the needed reports. A prompt rule cannot prevent a client from inheriting or automatically delivering other context; follow the [strict dispatcher procedure](../skills/codex-long-orchestration/SKILL.md) without claiming technical isolation or forcing a restart because content was already delivered.

Strict source capture and final coverage follow [request intake](../skills/codex-orchestration-pact/references/request-intake.md#strict-intake). Consumers retain exact input records, source checkpoints and required approvals. Older active tasks reconcile missing confirmation before affected work proceeds. Native immutable history, access restrictions and enforced transitions depend on host capabilities.

The [delivery gate](../skills/codex-long-orchestration/references/templates/envelope.md#delivery-gate) distinguishes owner completion from independent whole-task acceptance. Keep state version 1 and the six report keys. To support owner completion, update `codex-long-orchestration` and `codex-orchestration-pact` together, including their references and templates. A consumer requiring whole-task approval can keep that rule. Reuse current legacy approvals. Missing metadata never turns an ordinary completion into permission to deliver.

Parallel work uses actual client capacity, native completion and distinct write ownership. The toolkit introduces no scheduler. Strict consumers keep existing report/envelope/state fields and read [extended tracking](../skills/codex-long-orchestration/references/extended-tracking.md) only for its stated conditions; the shorter examples do not remove optional or legacy fields. Ordinary work does not require those files or weighted progress records.

## Installation and evidence

Follow [project-local setup](project-local.md) to copy a pinned bundle and adapt profile paths. Existing installations, consumer rules and global registrations remain under their own authorization. Historical CLI/model observations and their dates are retained in [sources](sources.md); they do not establish today's installed version or account access.

| Evidence | Establishes | Does not establish |
|---|---|---|
| Source/format inspection | Files, syntax, references and preserved settings in a specific snapshot | Correct model behavior |
| Independent instruction review | Supported conclusions about requirements, consistency and role authority | Successful client execution |
| Official documentation or CLI help | Documented behavior for the cited surface/version | Loading in the user's session |
| Actual host events | Observed profile selection and available capabilities | All possible task outcomes |
| Task execution | Observed results under stated conditions | General token or quota savings |

Client loading, task performance and savings require observations outside this source refactor. Optional evaluation is documented separately in [benchmark](benchmark.md); no runtime evaluation is implied by structural checks.
