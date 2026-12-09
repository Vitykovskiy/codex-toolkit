# Browser verification checklist

Use for a browser scenario, evidence capture, or visual comparison. Tool selection and permission boundaries are in [SKILL.md](../SKILL.md).

## Manual CLI session

Start the application using project instructions. Default to headless Chrome with a temporary profile unless the user/project specifies otherwise. Substitute the actual URL and use `eN` only as a placeholder for a reference from the latest snapshot. Run commands sequentially in one session:

```bash
playwright-cli -s=web-check open http://localhost:4200
playwright-cli -s=web-check snapshot
playwright-cli -s=web-check click eN
playwright-cli -s=web-check snapshot
playwright-cli -s=web-check console error
playwright-cli -s=web-check requests
playwright-cli -s=web-check screenshot
playwright-cli -s=web-check close
```

Refresh the snapshot after navigation/state changes. Use `fill <ref> <text>` for input and `resize <width> <height>` for a required size. Capture screenshots when visual evidence matters. Start a useful failure trace before reproduction with `tracing-start`, then finish with `tracing-stop`. Confirm actual-version syntax through `playwright-cli --help <command>` or the [official capabilities](https://playwright.dev/agent-cli/capabilities). A manual session does not require new Playwright Test/spec files.

## Scenario evidence

Record the actual launch method/URL, browser/viewport when known, allowed test data, and critical steps. For each scenario give `expected` with its source, `observed`, and `passed | failed | unable_to_verify`. Name the missing prerequisite precisely. Link only screenshots, traces, or other evidence actually created.

Keep code evidence separate from runtime observation. A campaign additionally records current revision/time where available; an independent reviewer obtains their own observation when required.

## Applicable checks

- Relevant successful and failed outcomes.
- Keyboard, focus order/visibility, roles, and accessible names only when accessibility is explicitly included and permitted by project rules.
- Console/network events classified as path-related evidence, confirmed scenario failure, or unrelated noise. An unrelated event does not establish a scenario defect.
- API mocks labeled as controlled scenarios rather than backend integration evidence.

## Visual and measured results

Compare images only with comparable browser, viewport, data, and state. For exact geometry record CSS-pixel viewport and DPR; PNG dimensions or filenames do not establish them. Preserve unknowns and unestablished comparability.

Report performance numbers only after measurement, with method, conditions, and units. A visual detector does not replace the scenario observation or prove criteria it cannot observe.
