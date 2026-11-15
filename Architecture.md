# Architecture

The application uses the Next.js App Router. Page routes live under
`src/app`, reusable UI lives under `src/components` and `src/views`, and
domain logic is grouped under `src/lib`.

## Request boundaries

- Public catalog pages read typed snapshots and server-safe helpers.
- API handlers live under `src/app/api` and validate request input before
  reaching server helpers.
- Authentication and provider integrations live under `src/lib/server`.
- Database schema and access are isolated under `src/lib/db`.

## Data flow

```text
External sources
  -> scripts/*
  -> checked-in snapshots under src/data and public/data
  -> typed readers in src/lib
  -> App Router pages and API handlers
```

Keep external fetches out of request-time rendering unless the route is
explicitly designed for live data. Preserve source provenance when changing a
snapshot or its generating script.
