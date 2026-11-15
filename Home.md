# cyrus.ai

## Repository handbook

This Wiki is the operational guide for maintainers and contributors working
on cyrus.ai. It explains what the application does, where the important code
lives, how the catalog is refreshed, and which checks protect every change.

> **Guiding principle:** keep the product useful, the data attributable, and
> every change small enough to review confidently.

## Start here

| Need | Read |
| --- | --- |
| Understand the product | [Project overview](Project-overview.md) |
| Run the app locally | [Local development](Local-development.md) |
| Find the right code | [Architecture](Architecture.md) |
| Refresh catalog data | [Data pipeline](Data-pipeline.md) |
| Configure reviews | [CodeRabbit and review workflow](CodeRabbit-and-review.md) |
| Handle security and operations | [Security and operations](Security-and-operations.md) |
| Contribute a change | [Contribution workflow](https://github.com/adityalenova/cyrus/blob/main/CONTRIBUTING.md) |

## Repository at a glance

cyrus.ai is a Next.js application and open-source discovery platform. It
combines public GitHub data, mentored-program archives, organization records,
and agent-tool catalogs into searchable pages and contributor utilities.

The application is intentionally transparent about its boundaries:

- Public catalog pages primarily use checked-in snapshots.
- Server-side features are isolated behind API routes and database helpers.
- Authentication providers and secrets are handled on the server.
- Generated data keeps source and retrieval context instead of becoming an
  unexplained export.

## A good change looks like this

1. Start from an assigned issue or an agreed maintainer request.
2. Make one focused change and preserve existing visual and accessibility
   conventions.
3. Add or update a focused test when behavior changes.
4. Run the smallest useful checks, then the full pull request gate.
5. Explain data sources, security implications, screenshots, and rollout
   considerations in the pull request.
