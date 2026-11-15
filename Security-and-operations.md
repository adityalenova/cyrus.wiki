# Security and operations

## Repository controls

The repository checks dependency changes, JavaScript and TypeScript with
CodeQL, production dependency vulnerabilities with `npm audit`, and committed
secrets with Gitleaks. Dependabot opens grouped weekly npm updates and monthly
GitHub Actions updates. CodeRabbit provides an additional review pass using
the rules in `.coderabbit.yaml`.

These checks complement, rather than replace, human review. Keep workflow
permissions narrow and do not add credentials to pull-request jobs.

## GitHub settings to enable

The following controls are repository settings rather than files and must be
enabled by an administrator:

- Require pull requests and at least one approval on `main`.
- Require all CI, CodeQL, dependency-review, and security checks before merge.
- Dismiss stale approvals when new commits are pushed.
- Require conversation resolution and prevent force pushes to `main`.
- Enable Dependabot security updates, secret scanning, and push protection.
- Enable private vulnerability reporting.
- Restrict repository and environment secrets to the workflows that need them.

## Incident handling

Report vulnerabilities through the private process in `SECURITY.md`. Do not
publish exploit details in an issue or pull request. Rotate affected
credentials, preserve relevant logs, and document the impact and remediation
after the report is contained.
