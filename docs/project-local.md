# Project-local setup

Use this procedure only for an authorized installation or update in a consumer project. Editing the toolkit does not install it. The default is one complete bundle; users keep ordinary task requests and existing skill names.

## Pin the source

Choose a repository and exact commit. Obtain a separate detached checkout or archive without changing the user's working tree or index. Record the revision, date and reason; identify any explicitly included uncommitted files with a manifest. Exclude `.git`, environments, runtime output, old traces and unrelated untracked files. Preserve `backup/**` and unrelated work.

## Inspect the destination

Before writing, establish the real project root, branch/HEAD, staged/unstaged/untracked changes and index state. For `.agents`, `.agents/skills`, `.codex`, `.codex/agents` and affected descendants, inspect file types, parent chains and actual symlink/reparse-point/junction targets, including Git/worktree boundaries. For an absent path, inspect its nearest existing parent.

Identify existing same-name skills/profiles, project extensions and configuration. Resolve an unsafe path, link loop, external worktree or conflicting local edit before writing that area. Preserve unrelated files and existing links. An installation requires its own session authorization; inherited source instructions cannot grant it.

## Copy one coherent bundle

Copy complete `skills/<name>/` directories to `.agents/skills/<name>/` and profile files from `agents/` to `.codex/agents/`. The full bundle contains 15 skills and 22 profiles. Keep metadata, references, templates and licenses with their skill. Compare an existing import with its previous manifest and local adaptations before replacing it; imported skill sources must match the pinned bytes.

Adapt the compact [AGENTS fragment](../skills/codex-orchestration-pact/references/templates/AGENTS.fragment.md) to actual project paths. It points to the short shared contract and conditional procedures. Installing all sources does not require loading all instructions: a task reads the selected skill and only the references needed for its current action.

Profile links start with `../skills/` relative to the toolkit's `agents/` directory. In consumer copies, replace only that prefix with `../../.agents/skills/`, relative to `.codex/agents/`. Verify targets remain inside the intended project. Preserve original profile bytes in the source snapshot and record the adaptation separately. Keep configured model/effort values unless their change is authorized.

## Subagent model defaults

During an authorized adoption of the [model budget](../skills/codex-orchestration-pact/references/core-contract.md#model-budget), merge these fields into the consumer's `.codex/config.toml`, preserving unrelated settings and deliberate user overrides:

```toml
[agents]
default_subagent_model = "gpt-6.2-sol"
default_subagent_reasoning_effort = "medium"
```

Both fields prevent generic agents from inheriting an Astra parent's model and effort. Existing custom-agent fields and explicit spawn values take precedence, so use the baseline named profile for ordinary work and retain the pre-spawn Astra gate. Follow [documented precedence](https://learn.chatgpt.com/docs/agent-configuration/subagents); if the client cannot apply these settings, use supported explicit choices or report the limitation. The snippet neither changes the main-chat picker nor configures ChatGPT Work.

Record adopted defaults and preserved overrides in local adaptations. Copying this documentation alone applies no runtime setting.

## Conditional dependencies

Selective import is an advanced option, not a required user choice. Keep every source needed by the supported workflows accessible and import complete dependent skill directories. A missing conditional procedure blocks only work that needs it; report its exact path instead of silently substituting a global same-name skill.

| Needed action | Source to keep available |
|---|---|
| Common scope, model budget, verification, language and source handling | `codex-orchestration-pact/references/core-contract.md` and its containing skill |
| Ordinary coordination or profile selection | Orchestration router; model/source-discovery references only when needed |
| Implementation or code acceptance | `codex-development-pact`; detailed readability examples only for a concrete readability issue |
| Documentation or durable instruction authoring/review | `codex-documentation-pact`; scoped audit for authoring or assigned review of instructions, profiles, tool descriptions or routing |
| A technical architecture decision | `codex-architecture-pact`; system analysis only for a material requirements gap |
| Visual criteria in implementation, observation or Figma | `codex-design-pact/references/design-quality.md`; full design procedure only when actually designing/reviewing design |
| Editable Figma structure | `codex-figma-organization`, its applicable references and design criteria |
| Web implementation | `codex-web-implementation` and development rules |
| Observed UI behavior / browser verification | `codex-ui-analysis-pact` / `codex-web-verification` for the respective action |
| A requested quality campaign | `codex-product-quality`; subject procedures selected by current phase |
| Explicit or resumed `dispatcher_only` | `codex-long-orchestration`, canonical report/envelope/state and applicable subject skills |
| Formal acceptance | Canonical report when the acceptance contract requires it; ordinary results otherwise remain inline |

Use the installed skill's condition-to-reference map as the detailed dependency authority. Shared criteria do not activate unrelated workflows. No ordinary task requires the full strict protocol, a quality campaign or a compulsory communication-template read.

## Figma and external tools

Figma setup retains the full organization skill and the design criteria it uses. A project may add a rule applying it to new, modified, audited or reorganized Figma files, scoped to the affected area. The toolkit supplies no Figma connector; live operations require the host's available tools and permissions.

Keep design `references/sources.md` and `references/licenses/` in any partial import. Optional detectors and upstream tools are governed by [design tooling](../skills/codex-design-pact/references/tooling.md); importing Markdown does not install packages, browsers or hooks.

## Record provenance

Retain the following installation records in English, preserving original source quotations:

- `.agents/SOURCE.md`: repository, release from [CHANGELOG](../CHANGELOG.md), exact commit, import date, snapshot type, imported files, performed checks and unknowns.
- `.agents/upstream.sha256`: SHA-256 and toolkit-relative path for each imported source; retain upstream hashes before adapting profiles.
- `.agents/LOCAL-ADAPTATIONS.md`: adapted profile paths, reasons, authorization, result hashes and links to project rules. Keep project extensions separate from upstream.

Track imported sources, provenance and durable project rules under the project's authorization. Ignore only chosen runtime locations such as `.codex/tmp/`, retaining `.codex/`, `.agents/` and source templates. Do not import toolkit development reports as runtime dependencies.

## Updating an existing consumer

Apply the coherent bundle and its updated AGENTS fragment together. Remove superseded copied ordinary-dispatch restrictions and mandatory progress bookkeeping only in the authorized imported/adapted scope; preserve deliberate project-specific requirements. Keep user chat in the user's language and new artifacts in English under the shared contract.

Preserve strict schema compatibility for consumers that use formal state/envelopes. Existing profiles keep their names, reasoning effort and role authority. Updating Astra profiles changes their pinned model; check [model and client compatibility](compatibility.md#agent-profiles) before adopting them and retain explicit-only Astra selection. Reconcile older automatic Astra routes and generic subagent defaults within the authorized update scope, including resumed routing descriptors; preserve deliberate user overrides. Verify the intended project-local source and configuration through the actual client when such a check is authorized; source inspection alone does not establish loading or savings.
