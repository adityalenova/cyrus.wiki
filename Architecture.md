# Architecture

The application uses the Next.js App Router with a deliberately separated
presentation, domain, data, and server boundary.

## Repository map

| Location | Responsibility |
| --- | --- |
| `src/app` | Routes, layouts, metadata, pages, and API handlers |
| `src/components` | Reusable visual components and shared UI primitives |
| `src/views` | Larger page-level view compositions |
| `src/lib` | Domain logic, readers, formatters, and shared utilities |
| `src/lib/server` | Server-only authentication, providers, and queries |
| `src/lib/db` | Drizzle schema, migrations, seed data, and database access |
| `src/data` | Typed catalog data and normalized application datasets |
| `public/data` | Public JSON snapshots and generated catalog assets |
| `scripts` | Refresh, normalization, indexing, and report generation |
| `e2e` | Playwright browser coverage |
| `.github` | CI, security automation, templates, and ownership |

## Request boundaries

```text
Browser
  -> Next.js page or API route
  -> validated input and server/domain helper
  -> snapshot reader or database query
  -> typed response or rendered page
```

- Public pages should not expose server-only credentials or provider tokens.
- API handlers validate input before calling database or provider helpers.
- Authentication and session code stays under `src/lib/server`.
- Database access stays behind the database module rather than being spread
  through components.
- Errors should be explicit and useful to logs without disclosing secrets,
  tokens, or unnecessary personal data.

## Data flow

```text
Public sources and program archives
  -> scripts/*
  -> checked-in snapshots
  -> typed readers and domain modules
  -> pages, API routes, and generated indexes
```

Keep external fetches out of request-time rendering unless a route is
explicitly designed for live data. When changing a reader or generated file,
preserve the source, retrieval date, and normalization rules.

## UI conventions

The visual system is intentionally stable: warm coffee-and-honey colors,
Plus Jakarta Sans, calm motion, accessible focus states, and light/dark theme
support. Reuse existing cards, panels, spacing tokens, and SVG icon patterns.
Do not introduce a new visual language for a single page.

Every interactive change should consider keyboard use, responsive layouts,
loading and empty states, reduced motion, and sufficient text contrast.
