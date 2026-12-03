# Baseline verification — 2026-12-03

Fresh checks in the preparation environment (Node 22.16.0, npm 10.9.2, TypeScript 5.8.3 globally installed).

| Check | Observed result |
| --- | --- |
| `npm test` | PASS: 16 availability + 20 explanation + 13 robustness = 49/49; exit 0 |
| `npm run typecheck:core` | PASS; exit 0 |
| `npm ci --offline --ignore-scripts --no-audit --no-fund` | BLOCKED; exit 1, ENOTCACHED (yocto-queue 0.1.0) |
| Full Vite build, UI typecheck, ESLint | Not run; require dependencies |
| Archived offline preview, Chromium | PASS: 11:00–13:01 gives the original duration-limit message, no page errors. Loaded via Playwright set_content because file navigation was blocked. This is not a fresh Vite build. |

The accompanying test output is from the current preparation, not an earlier submission. The offline HTML and screenshot are supplied separately and are not part of the source baseline. The team must repeat checks, record the actual GitHub baseline commit ID, and complete its own review/merge workflow.
