# UI implementation checklist

Use the applicable checks for the changed interaction; a checklist does not expand its write scope.

## Scenario coherence

- Requirement, current design, and actual data agree; reuse components/tokens that cover the task.
- Controls use appropriate semantics: action button, resource link, labeled input.
- Actions produce a clear state change, confirmation, error, or next step.

## Input and states

- Fields have accessible names, necessary hints, and validation messages tied to the error.
- Focus after opening, submission, failure, and dismissal is predictable; keyboard operation supports the changed scenario.
- Loading, empty results, errors, and retry preserve data/input unless an established rule requires otherwise.
- Required long, localized, and empty content remains meaningful and actionable.

## Size and evidence

- The scenario works at target sizes with usable ordering and visibility.
- Check applicable changed states and dependencies; unrelated screens remain outside the task.
- In a campaign, use the accepted batch criteria and their sources. Author self-checks do not establish required independent acceptance.
- When actually using Playwright, use semantic locators/current references and state-based waits instead of arbitrary delays.
