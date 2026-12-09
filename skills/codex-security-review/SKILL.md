---
name: codex-security-review
description: "Review security on explicit request or when a change affects authorization, untrusted input, sessions, secrets, files, outbound requests, or data isolation."
---

# Security review

Apply the [core contract](../codex-orchestration-pact/references/core-contract.md). Scope the review to the requested or changed trust boundary.

<a id="когда-применять"></a>
<a id="входы"></a>
## Inputs

Identify the protected resource, actor, input, trust boundary, server-side access decision and available controls. Use the verified version of a standard such as OWASP ASVS; cite a requirement ID only after reading that requirement.

<a id="действия"></a>
## Procedure

1. Trace the relevant server-side authorization and data path. Select applicable checks for validation, output encoding, sessions/CSRF, tenant isolation, secrets, uploads, outbound URLs and dependencies.
2. Establish reachability, prerequisites and impact for each finding. Keep unsupported risks separate from confirmed defects.
3. Use permitted local analysis and redact sensitive evidence. Active testing of external systems, access changes and fixes require applicable authorization; a review alone does not grant it.
4. If a source or tool is unavailable, finish independent analysis and name the unresolved path and affected conclusion.

## Conditional references

| Condition | Read |
|---|---|
| Assessing a trust boundary or preparing a finding | [Security checklist](references/security-checklist.md) |
| A separate correction is authorized | [Development pact](../codex-development-pact/SKILL.md) |

<a id="результат"></a>
<a id="проверка"></a>
## Result and acceptance

Return ranked confirmed findings and material unverified questions. Each finding identifies location, violated invariant, prerequisites, reachable scenario, impact, redacted evidence, minimal mitigation and a way to verify it. A clean review applies only to the examined scope. A required unavailable check remains `unable_to_verify`; a recommendation is not an executed fix.
