# CodeRabbit and review workflow

CodeRabbit is an additional automated reviewer for pull requests. It does
not replace the repository owner, required GitHub checks, or human review of
security and product decisions.

## Install CodeRabbit for this repository

1. Open the [CodeRabbit GitHub App](https://github.com/apps/coderabbitai).
2. Choose **Install** or **Configure**.
3. Select the account that owns `adityalenova/cyrus`.
4. Choose **Only select repositories** and select `cyrus`.
5. Complete the authorization flow.
6. Open a new non-draft pull request and confirm that CodeRabbit posts a
   review or summary.

CodeRabbit is enabled by the GitHub App, not by adding a username to
`.coderabbit.yaml`. The YAML file in the repository supplies repository-specific
instructions after the App is installed.

## Add yourself as a reviewer

The repository already contains this CODEOWNERS rule:

```text
* @adityalenova
```

To make that request mandatory, enable **Require review from Code Owners** in
the branch protection or ruleset for `main`. GitHub will then request
`@adityalenova` when a pull request changes owned files.

For a one-off request, open the pull request, choose **Reviewers**, and select
`adityalenova`. You can also use the CLI:

```bash
gh pr edit <number> --add-reviewer adityalenova
```

## Request CodeRabbit on one pull request

Once the App is installed, CodeRabbit normally reviews new pull requests
automatically. If it is available in the repository's reviewer picker, select
`coderabbitai` or `coderabbitai[bot]` under **Reviewers**. If the bot is not
listed, use the CodeRabbit dashboard to enable this repository and open a
non-draft pull request; bot accounts cannot be added as ordinary human
reviewers before the App is installed.

## Repository configuration

The root `.coderabbit.yaml` contains path-specific guidance for:

- API authentication, authorization, validation, and cache behavior
- server-side secrets, sessions, provider verification, and queries
- GitHub Actions permissions and untrusted input
- data-refresh timeouts, retries, provenance, and file boundaries

When changing the configuration:

1. Keep instructions specific and actionable.
2. Do not place secrets, tokens, or private incident details in the file.
3. Test the configuration with a small pull request.
4. Review CodeRabbit findings instead of blindly accepting them.

## Recommended merge gate

For `main`, require:

- one approving human review
- Code Owner review from `@adityalenova`
- passing Node.js CI
- passing CodeQL
- passing dependency review
- passing security checks
- resolved review conversations

CodeRabbit can identify issues, but only the configured GitHub branch rules
should decide whether a pull request is mergeable.
