# Workflow starter templates

Select a template from a target repository's **Actions → New workflow** page. GitHub copies the selected starter into the target repository, where its maintainers own and customize it.

## Rust CI

The Rust template is intended for repositories with a root Cargo manifest and committed lockfile. It uses [KyrboForge/actions](https://github.com/KyrboForge/actions) for toolchain setup, caching and the default native platform matrix. It provides formatting, Clippy and tests with a stable `CI Gate` job. Superseded runs for the same branch or PR are canceled.

Review Cargo feature compatibility, supported runners, toolchain requirements and check names before enabling it. Replace `--all-features` if features are mutually exclusive. Override the runner list in the matrix call when required. For organization rulesets, configure the exact check name reported in the target repository after its first run.

The checkout and shared actions are pinned to full commit SHAs. Update pins deliberately after reviewing upstream changes. Release workflows are not included here: release commands, package names, signing and permissions must remain explicit in the consuming repository; reuse the shared helpers from `KyrboForge/actions` when needed.
