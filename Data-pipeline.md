# Data pipeline

cyrus.ai treats catalog data as a reproducible publication pipeline rather
than an opaque cache. Each dataset has a source, a generator, a checked-in
output, and tests or validation appropriate to its shape.

## Pipeline stages

```text
External source
  -> fetch and normalize script
  -> generated snapshot
  -> integrity and domain tests
  -> prerendered page or public export
```

Important script families include:

- catalog and repository refreshes
- issue indexing
- program project and roster generation
- mentor and organization indexes
- statistics and summary reports
- README and visual snapshot checks

The root `README.md` and each script are the source of truth for the current
command names and outputs.

## Safe refresh procedure

1. **Choose the narrowest command.** Do not run a full refresh for a one-file
   correction.
2. **Record the source.** Note the provider URL, query or archive, and
   retrieval date.
3. **Run the generator.** Keep credentials in the environment and out of
   command output.
4. **Inspect the complete diff.** Look for accidental deletions, duplicate
   records, changed field meaning, unexpected date shifts, and formatting
   churn.
5. **Run validation.** Use the focused tests, `npm test`, and
   `npm run readme:check` when displayed figures may change.
6. **Describe the result.** The pull request should explain what changed,
   why it changed, and what upstream source supports it.

## Data quality rules

- Prefer the primary organizer or repository source.
- Keep unresolved records visible when dropping them would hide uncertainty.
- Do not infer eligibility, acceptance, activity, or endorsement from a
  missing field.
- Preserve stable identifiers and URLs when normalizing names.
- Avoid committing personal data that is not required for the product.
- Treat provider rate limits and response changes as expected failure modes.

Generated data is still reviewed code. A large diff is not automatically
correct because a script produced it.
