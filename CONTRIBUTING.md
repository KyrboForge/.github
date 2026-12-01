# Contributing to KyrboForge

Thanks for taking the time to contribute. These are organization-wide defaults; follow repository-specific instructions where they differ.

## Before opening a pull request

1. Read the project's README, contribution instructions and any applicable agent guidance.
2. Search existing issues and pull requests. Discuss substantial changes, new dependencies or public API changes before implementation.
3. Branch from the default branch and keep changes focused. Use descriptive commit messages.
4. Run the relevant formatting, lint, test and build checks locally. Add regression tests for fixes and update documentation for behavior changes.
5. Explain the problem, approach, compatibility impact and verification in the pull request. Link related issues when available.

## Engineering expectations

- Prefer simple, explicit, maintainable solutions. Avoid unrelated refactors.
- Treat public APIs, CLI behavior, config schemas and file formats as compatibility surfaces.
- Prefer deterministic tests and reproducible builds. Explain skipped checks or platform limitations.
- Keep secrets out of source, logs, examples, screenshots and issues.
- Follow project-specific rules for AI-assisted contributions; contributors remain responsible for understanding and verifying submitted changes. Do not submit generated changes when a project explicitly prohibits them.
- Use the repository's license and attribution requirements; these defaults do not change project licenses.

## Review and merge

Address review feedback and resolve discussion threads once the underlying concerns are handled. Required checks and approvals are controlled by GitHub rulesets and repository settings. Do not bypass them. Maintainers may request changes or decline contributions that do not fit the project scope.
