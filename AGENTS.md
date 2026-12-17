# AGENTS.md

How to start and finish work here. Trust these files and the code over memory of
a chat.

## Start every session

1. Read `state/now.md` — goal, status, next action.
2. Read the last three entries of `state/progress.md`.
3. Skim `state/decisions.md` — settled choices you must not undo.
4. Run `git log --oneline -20` and `git status --short`.
5. Run the fastest check, `bun run typecheck`, before you edit.

Then read the code you will change. Do not guess its content.

## The project

Study Planner is a study-scheduling single-page app. Vite + React 19 +
TypeScript, served by a Hono Cloudflare Worker. Plan data lives in the browser
(localStorage). There is no account and no database.

The full map is in `state/context.md`.

## Real commands

| Need | Command | Notes |
|---|---|---|
| Install | `bun install` | from `bun.lock`; never upgrade |
| Dev | `bun run dev` | port 5182, Vite + Worker in workerd |
| Build | `bun run build` | `vite build`, then `scripts/postbuild.mjs` |
| Check | `bun run typecheck` | `tsc --noEmit`; the only check |
| Preview | `bun run preview` | serves the build |

There are no tests, no lint script and no CI. Never claim a check you did not
run.

## Rules

- Make the smallest change that finishes the job. Keep it in the project's style.
- Keep the storage key `study-planner:v2` and the `v1` migration working.
- Keep these paths working: `/`, `/week`, `/month`, `/stats`, `/subjects`,
  `/focus/<id>`, `/print`, `/styleguide`.
- Add new subject icons at the end of `subjectIcons` in `src/data.ts`. Saved
  plans store the keys.
- Put user-facing strings in `copy` in `src/data.ts`, not inline in components.
- Use the tokens in `src/styles.css`. Do not add new colour literals.
- Add a component to `/styleguide` when you add or change it.
- Keep motion inside `MotionConfig` and honour "reduce motion".
- Do not commit `dist/`, `node_modules/`, `.wrangler/` or `.dev.vars`.
- Do not edit other chats' worktrees or the shared git config.

## Finish every session

1. Rewrite `state/now.md`.
2. Append one entry to `state/progress.md` (newest last, keep 50).
3. Add any decision to `state/decisions.md`.

A session that skips these three is not finished, even when the code works.
