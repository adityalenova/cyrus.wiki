# Project overview

cyrus.ai is a Next.js application that helps contributors discover open issues,
mentored-program projects, organizations, and agent-oriented repositories.
The public catalog is primarily built from checked-in, typed snapshots so
catalog pages can render quickly and remain inspectable.

## Main surfaces

- `/issues` - open issues suitable for contribution
- `/programs` and `/projects` - program archives and project records
- `/organizations` - organization profiles and cross-program statistics
- `/skills` - agent skills, rules, MCP servers, and developer tools
- `/dashboard` - saved items and contributor utilities
- `/platform/trust` - product trust and data boundaries

## Technology

- Next.js 16 App Router
- React 19 and TypeScript in strict mode
- Vitest for unit and route tests
- Playwright for end-to-end tests
- Drizzle ORM with Neon Postgres for server-side persistence
- Vercel for deployment

The canonical commands and environment variables are documented in the root
README and `.env.example`.
