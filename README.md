# KyrboForge organization defaults

Central home for shared community health files, contribution guidance and GitHub Actions starter templates across [KyrboForge](https://github.com/KyrboForge).

## Responsibilities

| Location | Responsibility |
| --- | --- |
| [`.github`](https://github.com/KyrboForge/.github) | Organization profile, community defaults, issue and PR templates, workflow starter templates |
| [`actions`](https://github.com/KyrboForge/actions) | Reusable workflows and composite actions |
| Individual repositories | Project-specific architecture, requirements, build commands, release configuration and exceptions |

GitHub uses supported community health files from this repository as defaults for repositories without their own equivalents. Repository-specific guidance takes precedence. Workflow templates are opt-in starter files, not automatically installed or synchronized workflows. Rulesets and repository settings are managed separately in GitHub settings.

## Contents

- [Contribution guidelines](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [Support](SUPPORT.md)
- [Workflow templates](workflow-templates/README.md)
- [Public organization profile](profile/README.md)

Keep these defaults small and technology-neutral. Changes should be reviewed in a pull request; do not put credentials, private operational details or customer data in this public repository.
