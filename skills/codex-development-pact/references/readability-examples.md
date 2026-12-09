# Readability examples

Read for a concrete decision-flow or comment issue. Compare with [C1–C6](development-pact.md#человекочитаемый-код). The illustrative HTTP policy and TypeScript syntax are not project requirements.

- [Several decision reasons](#решение-по-нескольким-причинам)
- [Comparison](#что-проверять-в-сравнении)
- [Simple operation](#простая-операция)
- [Current-condition comment](#комментарий-о-действующем-условии)

<a id="решение-по-нескольким-причинам"></a>
## Several decision reasons

Both versions use one teaching contract: local errors, 401, cancellation and stale requests produce no global notification. Read operations report status 0 and 5xx; other operations report the remaining HTTP failure. An absent `isCurrent` permits the decision to continue. Authorization owns 401; the screen owns read-operation 4xx.

`HttpErrorResponse`, `HttpStatusCode`, `HttpErrorNotificationMetadata` and `isAborted` are example types and helpers, not new toolkit dependencies. These fragments illustrate structure, not an executed program.

**Harder to inspect:** independent rejection reasons are combined and operation selection depends on negating an intermediate flag.

```typescript
function shouldNotify(error: unknown, metadata: HttpErrorNotificationMetadata): boolean {
  if (
    !(error instanceof HttpErrorResponse) ||
    error.status === HttpStatusCode.Unauthorized ||
    isAborted(error) ||
    metadata.isCurrent?.() === false
  ) {
    return false;
  }

  const isRead = ['load', 'check', 'unique-check', 'download'].includes(
    metadata.operation ?? 'action'
  );
  return !isRead || error.status === 0 || error.status >= HttpStatusCode.InternalServerError;
}
```

**Clearer for this contract:** reasons appear in order and the operation directly selects the policy.

```typescript
/**
 * Decide whether an HTTP failure needs a global notification.
 * notificationOptions comes from request context. Its optional isCurrent
 * callback checks relevance to the current screen or session.
 * An absent callback leaves the request eligible for notification.
 */
function shouldNotify(error: unknown, notificationOptions: HttpErrorNotificationMetadata): boolean {
  if (!(error instanceof HttpErrorResponse)) {
    return false;
  }

  // The authorization owner restores or ends the session for 401.
  if (error.status === HttpStatusCode.Unauthorized) {
    return false;
  }

  if (isAborted(error)) {
    return false;
  }

  // A previous screen's or session's request no longer needs user attention.
  if (notificationOptions.isCurrent?.() === false) {
    return false;
  }

  switch (notificationOptions.operation) {
    case 'load':
    case 'check':
    case 'unique-check':
    case 'download':
      // The screen handles read-operation 4xx; report server unavailability.
      return error.status === 0 || error.status >= HttpStatusCode.InternalServerError;
    default:
      return true;
  }
}
```

<a id="что-проверять-в-сравнении"></a>
## Comparison

- **C1:** `notificationOptions` identifies the object's role.
- **C2–C3:** rejection reasons and operation selection are visible without a chain of helpers.
- **C5–C6:** the comment explains optional callback semantics and branch ownership.
- **Preserved behavior:** `isAborted` and `isCurrent` retain their order; exceptions from the callback still propagate; an absent operation and `action` reach the same result. This is source comparison, not a claim of runtime verification.

The function returns a decision; its caller owns notification delivery. Verify actual project owners before adopting the sample comments. Keep simple expressions when their meaning is direct; no operator, Boolean or line-count rule follows from this example.

<a id="простая-операция"></a>
## Simple operation

The contract removes surrounding whitespace:

```typescript
function normalizeTitle(title: string): string {
  return title.trim();
}
```

The name and action already communicate the result. Add a helper, intermediate value or explanation only for a non-obvious contract.

<a id="комментарий-о-действующем-условии"></a>
## Current-condition comment

Given a dialog rendered in `body`, a history-only comment says:

```scss
// Dialogs were moved to body, so their styles no longer depend on :host.
```

If the selector needs explanation, state the current reason:

```scss
// The dialog is rendered in body and needs a global selector.
```

Remove the comment if context already makes the reason clear. The stale-request comment above remains useful: it explains the request lifecycle, not the history of an edit.
