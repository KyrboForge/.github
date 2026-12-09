# Workflow starter templates

Select a template from a target repository's **Actions → New workflow** page. GitHub copies the selected starter into the target repository, where its maintainers own and customize it.

## Rust CI

The Rust template is intended for repositories with a root Cargo manifest and committed lockfile. It uses [KyrboForge/actions](https://github.com/KyrboForge/actions) for toolchain setup, caching and the default native platform matrix. It provides formatting, Clippy, pinned nextest, separate Cargo doctests and optional sccache fallback with a stable `CI Gate` job. Manual default-branch CI can warm the same native scopes; fork PRs restore only. Superseded runs for the same branch or PR are canceled.

Review Cargo feature compatibility, nextest compatibility, supported runners, toolchain requirements and check names before enabling it. The all-feature workspace test template and default-feature integration template intentionally use different cache namespaces. Configure `CI_RUNNERS` as a JSON map of native runner labels to provisioned alternatives; `RELEASE_RUNNERS` is reserved for release target routing. Do not select paid runners before benchmarking. Existing repositories are not modified by template updates. Replace `--all-features` if features are mutually exclusive. Override the runner list in the matrix call when required. For organization rulesets, configure the exact check name reported in the target repository after its first run.

The checkout and shared actions are pinned to full commit SHAs. Renovate can update shared pins automatically after required checks. Keep majors manual and require fresh approval after restacking. Never enable auto-merge into a stacked parent branch. Release workflows are not included here: release commands, package names, signing and permissions must remain explicit in the consuming repository; reuse the shared helpers from `KyrboForge/actions` when needed.
