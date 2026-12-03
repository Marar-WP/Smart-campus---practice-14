# Agent guidelines — Practice 13

Use fictional room A101 data only. The application is read-only and the deterministic availability result must not be changed by the explanation adapter.

- Keep the change focused on the duration message and the regression test, as specified by the assigned issue.
- Preserve booking decisions, reason codes, fixture data, existing tests and dependency versions.
- Do not modify historical test fixtures `tests/fixtures/bug-a.ts` or `bug-b.ts`.
- Allowed verification: inspect files and diffs; run `npm test`, `npm run typecheck:core`, `npm run typecheck`, `npm run lint`, and `npm run build` in an approved local workspace.
- No credentials, real data, production access, deployment, direct main pushes or autonomous merges. Do not change dependencies without approval.
- Report exact changes, actual test results, blockers and review evidence. Do not invent screenshots, commit IDs, approvals or test results.
- A human teammate must independently review and approve a pull request before merge. AI findings must be independently verified.
