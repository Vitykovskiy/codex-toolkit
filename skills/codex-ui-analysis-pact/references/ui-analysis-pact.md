# UI analysis reference

Use for a complex screen, form, responsive behavior, or shared description format. Apply only relevant criteria.

## Sources and statuses

Use actual component code, styles, configuration, API contracts, tests, confirmed requirements, and browser observations without assuming a stack. Each important statement carries its source and status: browser-observed, code-supported, required, or missing/unverified. Preserve disagreements until an authoritative source resolves them.

## Relevant criteria

- Responsibility/boundary, input data, and emitted events.
- User action and visible outcome.
- Actual states and transition conditions, including applicable `loading`, `empty`, `error`, `disabled`, and `focus`.
- Failure, retry, reset, dismissal, and navigation paths that belong to the scenario.
- Field requiredness, format, and validation timing.
- Keyboard order, focus, roles, and accessible names when in scope; missing behavior remains a gap.
- Overflow, long/localized/empty content, collections, target sizes, and applicable layout changes.

## Compact record

| Area | Behavior and status | Source |
|---|---|---|
| Responsibility | <confirmed statement or unknown> | <reference> |
| Actions and states | <behavior and evidence class> | <reference> |
| Boundary or gap | <discrepancy/limitation> | <reference> |

Group larger screens by meaningful areas, forms/tables, dialogs, and data states. The format does not make every criterion mandatory.

## Campaign finding

For an existing campaign use its [finding schema](../../codex-product-quality/references/finding-schema.md) and designated state writer. Keep expected/source separate from observed/evidence, and a possible cause separate from proven causation. Local analysis uses the compact record without starting a campaign or another registry.
