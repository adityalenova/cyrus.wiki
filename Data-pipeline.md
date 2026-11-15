# Data refresh pipeline

The repository includes scripts for rebuilding catalog, program, issue,
organization, mentor, and statistics snapshots. The root README describes the
source and output of each command.

## Safe refresh workflow

1. Run the narrowest script for the dataset being changed.
2. Inspect the generated diff for unexpected deletions, duplicates, or source
   changes.
3. Run the relevant tests and `npm run readme:check`.
4. Include the source URL, retrieval date, and reason for the refresh in the
   pull request.

Refresh scripts use public upstream data but may depend on API rate limits,
network availability, and provider response changes. Do not treat generated
output as an excuse to bypass review.
