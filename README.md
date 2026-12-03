# Smart Campus Room Availability Checker

Practice 13 — Team Workflow and Collaboration

A fictional, read-only React / TypeScript / Vite application for checking room A101. The simulated current time is 09:00 and the existing booking is 10:00–11:00. No booking is created or changed. The optional explanation uses a mock adapter, not a real AI provider.

## Setup

Use Node.js 22.16 or later (Node 24 recommended) and npm. Run from the repository root:

```bash
npm ci
npm test
npm run typecheck:core
npm run typecheck
npm run lint
npm run build
npm run dev
```

Open the local URL printed by Vite. The test command uses Node's built-in test runner and can run without npm dependencies on a compatible Node version. Full UI checks require installed dependencies.

## Source layout

- `src/App.tsx`: user interface and result display.
- `src/utils/availability.ts`: deterministic rules and result messages.
- `src/utils/explanation.ts`: optional mock explanation.
- `src/utils/time.ts`: time conversions.
- `src/data/roomFixture.ts`: fictional room and booking.
- `tests/`: existing availability, explanation and robustness tests.

## Acceptance criteria

| ID | Requirement |
| --- | --- |
| AC1 | Start strictly after simulated current time. |
| AC2 | Positive duration, at most 120 minutes, within the day. |
| AC3 | Overlapping bookings unavailable; adjacent intervals allowed. |
| AC4 | Blocked room unavailable. |
| AC5 | Clear result; existing bookings unchanged. |
| AC6 | Invalid inputs receive understandable feedback. |

Existing defensive checks for invalid schedule/current time remain in place.

## Practice 13 workflow

1. Commit this unchanged application baseline on `main`.
2. Create issues for improving the duration feedback and adding a focused 121-minute regression test.
3. Make changes on feature branches; reference issues in commits and pull requests.
4. Run checks and request independent human review before merging.
5. Record actual results, review comments and final commit references. Do not fabricate evidence.

This baseline intentionally retains the original validation message and tests. The task changes must be made after the baseline commit.

## Baseline provenance and checks

Imported from the supplied `smart-campus-project-main` archive (commit `7abf4d10a766790e45fc91d313eaa7a5c2f547b2`), `final/` directory (Assignment 05). Application source, dependency manifests, configuration and tests are unchanged. Documentation and ignore rules have been reorganized for Practice 13.

See `docs/baseline-verification.md` for current checks and limitations. The standard Vite build is not verified in the preparation environment because the offline dependency cache is incomplete. Run `npm ci` and the remaining checks on your machine.
