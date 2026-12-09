# Crapper, Dryer and Mutator experiment

Use only for an explicit tool experiment or an explicit project rule enabling it. Choose one small module/file and a question. Keep the current authorized scope; an already-required reviewer assesses the results. Routine coding does not activate this procedure.

- [Purpose](#назначение)
- [Preparation](#подготовка)
- [First run](#команды-первого-прогона)
- [Completion](#завершение-и-отключение)
- [Pinned sources](#источники)

<a id="назначение"></a>
## Purpose

| Tool | Observation | Decision |
|---|---|---|
| Crapper | Complexity, coverage and `CRAP = CC² × (1 − coverage)³ + CC` | Identify branching, unchecked behavior or both. |
| Dryer | Structurally similar fragment pairs | Establish a shared domain rule and reason to change. |
| Mutator | Test response to temporary code mutations | Inspect executed, surviving and uncovered mutations. |

Metrics alone do not justify splitting a function or merging responsibilities. Any permanent change follows the [code criteria](development-pact.md#человекочитаемый-код).

<a id="подготовка"></a>
## Preparation

1. Identify actual source paths, language, test command and coverage workflow. At the pinned revisions, all three support Clojure, Java, Go, TypeScript, Rust and Python. Crapper and Mutator also accept JavaScript; Dryer omits `.js`, `.jsx`, `.mjs` and `.cjs`. This toolkit's Markdown, YAML and TOML are not a suitable test project.
2. Use prepared tools or applicable installation authority. The pinned versions require Python 3.11+, `tree-sitter` and `tree-sitter-language-pack`. A launcher first run, including `--help`, creates its `.venv` and installs dependencies. Mutator also needs Crapper in its environment or an adjacent `../crapper` checkout.
3. Confirm prepared tree-sitter grammars. Crapper and Dryer call `download([language])`; Mutator uses Crapper. Even `--no-coverage` or `--scan` can need network access and cache writes. Use available parsers or applicable download/cache permission; otherwise leave the dependent run unperformed.
4. Record tool and project revisions in the existing result. For a different version, inspect its CLI and side effects. Use a separate working copy without unrelated uncommitted changes or concurrent writers.
5. Before mutation, establish a passing baseline and a test command that reads worker-local source. An installed package, stale build or absolute source path can bypass the mutation. Workers omit `.venv` and `venv`: use an available interpreter, such as its absolute path, while keeping source imports relative to the worker. Include external test writes and shared resources within authorized scope.

Use explicit existing paths. In all three tools, `--changed` selects `git status` changes, including untracked files, not a committed PR diff. Dryer compares those selected files with each other; include both paths to compare with neighboring code. A nonexistent positional path can be treated as a text filter and yield an empty selection.

<a id="команды-первого-прогона"></a>
## First run

Run from the target project root. Replace `CRAPPER`, `DRYER` and `MUTATOR` with absolute prepared executable paths; `SOURCE_FILE`, `SOURCE_DIR` and `RELATED_DIR` with existing paths; and `TEST_COMMAND` with the confirmed project command. Existing coverage keeps collection and test success independently visible.

### Crapper

Generate fresh coverage with the permitted existing project command and confirm its source revision, test scope and paths.

```bash
"$CRAPPER" --use-existing-coverage "$SOURCE_FILE"
```

Inspect stdout and `.metrics/crap.edn`. CRAP 10 is an experimental triage guide, not a universal quality gate. `--threshold 10` fails only above 10 and does not enforce a strict less-than-10 rule.

If coverage is unavailable, a limited complexity-only run is:

```bash
"$CRAPPER" --no-coverage "$SOURCE_FILE"
```

Coverage and CRAP are N/A in that mode. Missing existing coverage can appear as 0% without any executed test. A default run without these flags can recreate reports, run tests and automatically install coverage packages; use it only with authority for those actions. Check test results separately from Crapper's exit status.

### Dryer

```bash
"$DRYER" --threshold 0.8 "$SOURCE_DIR" "$RELATED_DIR"
```

Inspect stdout and `.metrics/dry.edn`. The 0.8 experimental guide comes from ub-mode; the pinned CLI default is 0.82. Filters require at least 4 lines and 20 normalized syntax nodes, so an empty report does not prove an absence of repetition. Exit 0 can include duplicate findings.

Treat pairs as investigation candidates. Confirm shared meaning and change ownership before consolidating code.

### Mutator

First inspect the selected work:

```bash
"$MUTATOR" --scan --no-coverage "$SOURCE_FILE"
```

`--scan` lists mutation sites without tests or metric writes. Without `--scan`, `--no-coverage` permits executing mutations without the coverage filter; it is not a dry run.

Inspect `target/mutator-backup/` before execution: an ordinary run restores backup files left by an older version into source. If remnants exist, preserve work and establish their origin before restoration. Workers in `target/mutation-workers` copy the mutated file and link parts of the project; they do not isolate external services or test side effects.

With a passing baseline and fresh coverage:

```bash
"$MUTATOR" --use-existing-coverage --mutate-all --max-workers 1 \
  --test-command "$TEST_COMMAND" "$SOURCE_FILE"
```

Start with one file; narrow a large selection using supported `--lines`. `--max-workers 1` bounds concurrency. `--mutate-all` reruns previously killed mutants: the ordinary cache can retain results when only tests changed because it keys on function text. The test command runs first from the project root, then the corresponding worker; verify it loads the changed file.

Interpret `.metrics/mutate/<namespace>.edn` together with stdout and the baseline:

| Status | Interpretation |
|---|---|
| `killed` | A test failed or timed out. Import/environment failures and uncompilable mutants can also produce it; establish the cause. |
| `survived` | Tests passed. Check whether the mutation changes required behavior on valid inputs before proposing a test. Explain an equivalent mutant. |
| `uncovered` | The site is not covered and usually was not executed. The `killed / (killed + survived)` ratio excludes it. |

This pinned version does not retain or display individual mutant failure messages; `--verbose` shows commands and mutations. A passing baseline in the real project does not exclude worker-only failures. Diagnose with available permitted means or retain the actual tool status and label its cause unverified.

Exit 3 reports surviving mutants; exit 2 can mean a failed baseline or missing Crapper. Exit 0 can mean no work. Report selected and executed counts, skips, uncovered sites and baseline status. With no sites, baseline tests may never run. An environment failure, empty selection or cached-only result is not a newly successful execution.

<a id="завершение-и-отключение"></a>
## Completion

Record scope, revisions, commands, actual results, coverage freshness, material findings and limits in the existing report. Apply [behavioral test criteria](development-pact.md#содержательность-тестов) to authorized corrections; new tests or automation follow the [core contract](../../codex-orchestration-pact/references/core-contract.md). Inspect the working changes after mutations, including source files.

Stop after the selected run and its decision. Name an unavailable executable, unsupported language, unsuitable coverage or failing baseline precisely; continue independent authorized work. Enabling this experiment does not create a permanent CI gate or an open-ended cleanup. Disable it by removing the project opt-in or ceasing explicit invocation.

<a id="источники"></a>
## Pinned sources

The toolkit recorded these contract reviews on 2026-10-28. They establish the documented snapshot, not execution in a consumer project; package version numbers do not replace the revisions.

| Source | Reviewed contract |
|---|---|
| [ub-mode](https://github.com/unclebob/ub-mode/blob/57a8bdd28e45ed41900ace0bafa2ff76dd9ed70f/SKILL.md) | Consumer behavior; Crapper, Dryer, Mutator and initial guides. |
| [Crapper](https://github.com/unclebob/crapper/tree/6fd92c4c9bcc56efb64a2f8743d5a2993bcfd42d) | README, `crapper`, `pyproject.toml`, `src/crapper/cli.py`, `discover.py`, `runners.py`, `languages/treesitter.py`: execution, coverage, selection, downloads and exit codes. |
| [Dryer](https://github.com/unclebob/dryer/tree/66ff6d21a42c04afcad89c78a80066176d1294b0) | README, `dryer`, `pyproject.toml`, `src/dryer/cli.py`, `discover.py`, `scan.py`, `treesitter.py`: languages, thresholds, selection, downloads and reports. |
| [Mutator](https://github.com/unclebob/mutator/tree/a5a0cb803b66e0cdb8bf471b3b08af701d424a41) | README, `mutator`, `pyproject.toml`, `src/mutator/cli.py`, `engine.py`, `runner.py`, `workers.py`, `crapper_link.py`: baseline, cache, isolation and recovery. |
