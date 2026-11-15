# Local development

## Requirements

- Node.js 20.9 or newer
- The preferred version from `.nvmrc`
- npm
- Git

## First-time setup

```bash
git clone https://github.com/adityalenova/cyrus.git
cd cyrus
npm ci
cp .env.example .env.local
npm run dev
```

The development server runs at `http://localhost:5330`.

The application is designed to degrade gracefully when optional provider and
database variables are empty. Read `.env.example` before adding credentials.
Never put secrets in source files, issue comments, screenshots, or test
fixtures.

## Daily commands

| Command | Use |
| --- | --- |
| `npm run dev` | Start the local Next.js server |
| `npm run typecheck` | Run strict TypeScript validation |
| `npm test` | Run the Vitest suite |
| `npm run test:e2e` | Run Playwright browser tests |
| `npm run build` | Create the production build |
| `npm run readme:check` | Verify generated README figures |
| `npm run check` | Run TypeScript validation and a production build |

Run the narrowest relevant check while iterating. Before opening a pull
request, run:

```bash
npm run typecheck
npm test
npm run build
npm run readme:check
```

Use `npm run test:e2e` for navigation, responsive, browser, or accessibility
changes. E2E tests may need a running local server depending on the test
configuration.

## Data and optional services

Refresh commands call external providers and can rewrite checked-in snapshots.
Run them only when the issue requires it, inspect the complete diff, and
include source and retrieval details in the pull request.

The local GitHub relay and database commands require additional environment
variables:

```bash
npm run gh-relay
npm run db:push
npm run db:seed
```

Do not run schema or seed commands against production unless the change has
been reviewed and the migration plan is explicit.

## Common failure modes

- **Missing command:** run `npm ci` from the repository root.
- **Authentication appears disabled:** check the relevant provider variables
  and callback URLs, but do not paste secret values into a report.
- **Data tests fail after refresh:** inspect generated changes and run the
  narrowest relevant data test before changing application code.
- **Build fails while fetching fonts:** check network access or use the
  repository's documented font strategy; do not silently remove typography.
