# Local development

## Requirements

- Node.js 20.9 or newer
- The version in `.nvmrc` for the preferred local runtime
- npm

## Setup

```bash
npm ci
cp .env.example .env.local
npm run dev
```

The development server runs at `http://localhost:5330`.

## Validation

Run the smallest relevant checks during development, then run the full gate
before opening a pull request:

```bash
npm run typecheck
npm test
npm run build
npm run readme:check
```

Use `npm run test:e2e` when changing browser behavior. Data refresh commands
are intentionally separate from CI because they call external sources and can
rewrite checked-in snapshots.

Never commit `.env`, `.env.local`, OAuth credentials, database URLs, or
generated build output.
