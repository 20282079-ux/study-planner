# Now

**Goal:** A calm study planner that spreads study sessions across the days
before each test, and keeps every plan in the browser.

**Status:** working

**Current step:** Set up the state files. No feature work is open.

**Next action:** Take the next request. Start with `bun run dev` on port 5182 and
open the board to see the current build.

**Blocker:** None.

## Invariants (do not change without a decision)

- Plan data stays in localStorage under `study-planner:v2`. Old `v1` saves
  migrate on load.
- The app works with no account and no database.
- These routes stay reachable: `/`, `/week`, `/month`, `/stats`, `/subjects`,
  `/focus/<id>`, `/print`, `/styleguide`.
- The Worker answers `GET /api/health` and falls through to the app for any
  other path.
- `src/data.ts` holds the copy, the default subjects, the sample plan and the
  sample history.
- Tests never count towards a day's total; only sessions do.

## Facts to keep in view

- No tests, no lint script, no CI. `bun run typecheck` is the only check.
- The repo has two commits and no git remote.
- `deploy.json` and `wrangler.jsonc` both point at the build output.

**Last updated:** 2026-12-14 (state files created)
