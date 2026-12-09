# Toolkit versioning

## Version unit

Release skills, their metadata/references/templates and compatible `agents/` profiles as one `MAJOR.MINOR.PATCH` bundle. Preserve unversioned public names and paths. The only release number lives in [CHANGELOG](../CHANGELOG.md): its top numeric entry is the latest release; pending work stays in `Unreleased`.

## Selecting a version

The contract includes triggers, required behavior, role authority, inputs/results, handoff formats and required dependencies. Compatibility means a previously supported consumer workflow remains usable without adaptation.

| Change | Version |
|---|---|
| Incompatible contract change | Increment MAJOR; reset MINOR and PATCH |
| Compatible extension | Increment MINOR; reset PATCH |
| Correction within the current contract | Increment PATCH |

Use the highest required level when changes are combined. Preserved names alone do not establish compatibility: changed ordinary/strict routing or artifact language can require consumer adaptation. Keep such changes documented under `Unreleased` until a release is authorized.

Use session authorization for commits, tags and publication. For reproducible imports, retain an exact commit or an explicit manifest of an approved uncommitted snapshot under [project-local setup](project-local.md). The version describes compatibility; the snapshot identifies exact bytes.
