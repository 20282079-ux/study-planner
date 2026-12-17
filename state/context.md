# Context

Stable facts. Edit in place; never append. Evidence is named next to each fact.

## Stack

- React 19 and TypeScript 5.9, built by Vite 8. Evidence: `package.json`.
- Tailwind CSS 4 through the Vite plugin; design tokens live in
  `src/styles.css`. Evidence: `vite.config.ts`, `src/styles.css`.
- Icons from `lucide-react`; animation from `motion`. There are no photos.
  Evidence: `package.json`, `README.md`.
- The server is a Hono Worker on Cloudflare. Evidence: `src/worker/index.ts`,
  `wrangler.jsonc`.
- Plan data lives in browser localStorage under `study-planner:v2`. Old
  `study-planner:v1` saves migrate on load. Evidence: `src/lib/store.ts`.
- There is no database, no account and no auth. Evidence: `README.md`,
  `src/worker/index.ts`.

## Commands

- Install: `bun install` (lockfile `bun.lock`).
- Dev: `bun run dev` — Vite plus the Worker, port 5182.
- Build: `bun run build` — `vite build` then `node scripts/postbuild.mjs`.
- Check: `bun run typecheck` — `tsc --noEmit`.
- Preview: `bun run preview`.
- There is no test runner, no lint script and no CI. Evidence: `package.json`.

## Entry points

- `index.html` loads `src/main.tsx`, which renders `src/app/App.tsx`.
- `src/worker/index.ts` is the Worker entry (`main` in `wrangler.jsonc`).
- `src/app/App.tsx` routes by path from `src/lib/router.tsx`.
- `src/data.ts` holds the copy, default subjects, options and seed data.
- `src/lib/store.ts` holds the reducer and the save/load code.
- `scripts/postbuild.mjs` removes hidden files and source maps from `dist/`.

## Build and deploy

- Build output: `dist/client` (assets) and `dist/study_planner/index.js`
  (Worker). Evidence: `README.md`, `deploy.json`.
- `deploy.json` is written for Freebuff Sites. Evidence: `deploy.json`.
- Deployment ids: Worker name `study-planner`, compatibility date `2026-09-29`.
  Evidence: `wrangler.jsonc`, `deploy.json`.

## Words the project uses

- **Item / card**: one entry on a day. `kind` is `session` or `test`.
  Evidence: `src/data.ts`, `src/lib/store.ts`.
- **Session**: a study block with minutes and a subject. It counts towards the
  day total.
- **Test**: a deadline card with a subject, a date and a target. It does not
  count towards the day total.
- **Subject**: a named colour and icon; cards point at it by id.
- **Board / days view**: the horizontally scrolling day columns at `/`.
- **Readiness**: study time on a test's subject in the three weeks before it,
  against the test's target.
- **Rebalance**: move late sessions off an overloaded day to the nearest days
  with room, never past their test.
- **Focus**: a Pomodoro timer per card; a finished run marks the card done and
  logs the minutes.
- **Log**: the saved study history (`log` in the store) behind the progress page.
- **Seed**: the sample plan and sample history new visitors get.

## Routes

- `/` days board, fills forward from a date.
- `/week` Monday to Sunday, with drag and drop.
- `/month` month grid; a day opens the board.
- `/stats` progress page.
- `/subjects` subject editor.
- `/focus/<card id>` full-screen timer.
- `/print?d=YYYY-MM-DD` one-page printable week.
- `/styleguide` live design system.
- Anything else: `NotFound`.

## Do not touch

- The storage key `study-planner:v2` and the `v1` migration path.
- The route paths above; links and saved sessions depend on them.
- The order of keys in `subjectIcons` (`src/data.ts`); saved plans store them.
- `dist/` and `node_modules/` — build output, never committed.
- Other chats' worktrees and the shared git config.

## Links

- Repo README: `README.md`.
- No public URL and no git remote are configured in this worktree.
