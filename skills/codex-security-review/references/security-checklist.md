# Security checklist

Read for an affected trust boundary or a concrete finding. Use the [entrypoint](../SKILL.md) for scope and authority.

<a id="область-проверки"></a>
## Review scope

For the examined path, identify the protected resource, actor, input, trust boundary, server-side authorization decision and output. Select relevant checks:

- Input validation and output encoding.
- Sessions and CSRF.
- User and tenant isolation.
- Secrets, file uploads, outbound URLs and dependencies.

Explain applicability where it affects coverage or a finding; do not fill a universal checklist for unrelated paths. Keep secret values out of notes and evidence.

<a id="форма-замечания"></a>
## Finding

Record location, violated invariant, prerequisites, reachable scenario, impact, redacted evidence, minimal mitigation and verification method. Distinguish a confirmed defect from a hypothesis. For an unresolved question, name the missing source and the conclusion it prevents. Limit the conclusion to the examined scope.

<a id="исправление-и-приёмка"></a>
## Correction and acceptance

Apply the [development pact](../../codex-development-pact/SKILL.md) only for an authorized correction and its write scope. An independent reviewer preserves the source being accepted. Route a related finding to its owner without expanding the review automatically. Keep the recommendation, implementation and verified outcome distinct.
