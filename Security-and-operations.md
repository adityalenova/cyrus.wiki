# Security and operations

Security is a release requirement, not a final review checkbox. The
repository combines automated checks, least-privilege GitHub settings, and
human review of authentication, provider, database, and data changes.

## Automated controls

| Control | Purpose |
| --- | --- |
| Dependabot | Weekly npm updates and monthly GitHub Actions updates |
| CodeQL | JavaScript and TypeScript security analysis |
| Dependency Review | Blocks high-severity dependency changes in pull requests |
| npm audit | Audits production dependencies |
| Gitleaks | Detects committed credentials and tokens |
| CodeRabbit | Performs an additional context-aware pull request review |
| CODEOWNERS | Routes changes to the repository owner for review |

Automated checks complement, rather than replace, a maintainer decision.
Workflow permissions should remain read-only unless a job has a documented
reason to write.

## GitHub settings checklist

An administrator should configure these settings in **Settings**:

### Pull requests and branches

- Protect `main` with pull requests.
- Require at least one approving review.
- Require review from Code Owners.
- Require all CI, CodeQL, dependency-review, and security checks.
- Dismiss stale approvals when new commits are pushed.
- Require conversation resolution.
- Prevent force pushes and branch deletion.

### Security

- Enable Dependabot security updates.
- Enable secret scanning and push protection.
- Enable private vulnerability reporting.
- Review installed GitHub Apps and remove unused access.
- Restrict environment and repository secrets to the workflows that need them.

### Deployments

- Keep production deployment credentials in a protected environment.
- Require reviewers for production environments when appropriate.
- Review deployment logs after changes to authentication, routes, or data
  generation.

## Reporting a vulnerability

Use the private process in [`SECURITY.md`](https://github.com/adityalenova/cyrus/blob/main/SECURITY.md).
Do not publish exploit details in an issue, pull request, or Wiki page.

Include a minimal reproduction, affected route or component, impact, and
suggested mitigation when safe. Do not include real credentials or another
person's private data.

## Incident response

1. Confirm the report privately and preserve relevant logs.
2. Assess affected users, data, credentials, and deployments.
3. Rotate exposed credentials and revoke sessions when necessary.
4. Deploy the smallest safe mitigation and verify it independently.
5. Document root cause, impact, and prevention after containment.

## Operational principles

- Fail explicitly instead of returning success-shaped fallbacks.
- Log enough context to investigate without logging secrets or tokens.
- Treat all external input as untrusted, including provider payloads.
- Bound network work with timeouts, pagination, and rate-limit awareness.
- Prefer reversible migrations and staged rollouts for persistent data.
