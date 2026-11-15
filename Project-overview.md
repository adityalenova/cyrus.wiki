# Project overview

cyrus.ai helps contributors discover realistic ways to participate in
open-source work. It brings together good-first issues, mentored-program
archives, organization intelligence, and agent-oriented repositories in one
searchable product.

## Product surfaces

| Route | Purpose |
| --- | --- |
| `/` | Product introduction, current signals, and contributor entry points |
| `/issues` | Searchable open issues from the catalog |
| `/programs` | Mentored programs and their participation windows |
| `/projects` | Archived program projects and technology information |
| `/organizations` | Organization profiles and program participation |
| `/organizations/stats` | Cross-program organization statistics |
| `/skills` | Agent skills, rules, MCP servers, and developer tools |
| `/dashboard` | Saved items and contributor utilities |
| `/platform/trust` | Data, privacy, and product trust information |
| `/llms.txt` | Plain-text site index for AI agents |

## Technology

- **Next.js 16 App Router** for pages, layouts, metadata, and API routes
- **React 19 and strict TypeScript** for the application and domain modules
- **Vitest** for unit, route, data-integrity, and server-helper tests
- **Playwright** for browser smoke tests and accessibility coverage
- **Drizzle ORM and Neon Postgres** for server-side persistence
- **Vercel** for production hosting and deployment

## Data model in plain language

The catalog has two kinds of information:

1. **Snapshots:** checked-in JSON or TypeScript data generated from public
   sources. These power fast, reproducible catalog pages.
2. **Live server features:** authentication, saved items, applications,
   submissions, and selected provider-backed operations. These run through
   server-side helpers and API handlers.

Treat a snapshot as a published data product. A refresh should preserve source
provenance, explain changes, and be reviewed like code.

## Project boundaries

cyrus.ai does not claim that a catalog item is an endorsement, an open
position, or a guarantee of acceptance. Upstream project pages remain the
authority for deadlines, eligibility, issue status, and program requirements.
