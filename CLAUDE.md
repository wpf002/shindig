# Shindig

Connect a Pinterest board. Shindig reads the look (style, palette, formality, setting, spend level) and matches it to local venues, planners, photographers, DJs, caterers, florists and the rest, with a plain reason for every match and what it costs against your budget.

## Stack
- Node (pnpm), Next.js, React, Fastify, Prisma, Anthropic SDK, Zod, Vitest, Turborepo, TypeScript

## Commands
- `pnpm dev`: `turbo run dev --parallel`
- `pnpm build`: `turbo run build`
- `pnpm test`: `turbo run test`
- `pnpm typecheck`: `turbo run typecheck`
- `pnpm db:deploy`: `pnpm --filter @shindig/db migrate:deploy`
- `pnpm db:generate`: `pnpm --filter @shindig/db generate`
- `pnpm db:migrate`: `pnpm --filter @shindig/db migrate:dev`
- `pnpm db:seed`: `pnpm --filter @shindig/db seed`
- Prisma: `prisma migrate dev` locally, `prisma migrate deploy` in prod

## Layout
- `apps/`: `api`, `web`
- `packages/`: `core`, `db`
- `scripts/`
- Root config: `docker-compose.yml`, `package.json`, `pnpm-workspace.yaml`, `tsconfig.base.json`, `turbo.json`

## Environment
Vars from the env example (values live in `.env`, never commit it): `DATABASE_URL`, `API_PORT`, `WEB_ORIGIN`, `SESSION_SECRET`, `TOKEN_ENCRYPTION_KEY`, `UPLOAD_DIR`, `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL`, `PINTEREST_CLIENT_ID`, `PINTEREST_CLIENT_SECRET`, `PINTEREST_REDIRECT_URI`, `API_INTERNAL_URL`

## Decisions
- _(add as they're made)_
<!-- claude-state:start -->
## Current State
_Snapshot 2026-12-12, generated from the repo. Update this section at the end of every session._

- Branch: `main` · remote: `https://github.com/wpf002/shindig.git`
- Uncommitted changes at snapshot: 1 file(s)
- Recent commits:
  - 2026-10-30 Stretch report brief panel to match list height
  - 2026-10-30 Add chosen options and budget to Download Report
  - 2026-10-30 Add Download Report: a self-contained HTML file of plan matches
  - 2026-10-30 Fix plan page overflow and match brief panel to list height
  - 2026-10-30 Show every category the city has matches for on plan pages
  - 2026-10-30 Import real vendors from Google Places and fix match card height
  - 2026-10-30 Add share links, vendor photos, and full-height brief panel
  - 2026-10-29 Add plan editing
- Working on now: _(next session fills this in)_
- Broken / blocked: _(next session fills this in)_
- Next steps: _(next session fills this in)_

## Session Protocol
- On start: read this file, then run `git log -10 --oneline` and `git status`. Don't re-explore the whole codebase unless the task needs it.
- On end (or when Will says "wrap up" / "handoff"): rewrite **Current State** with what changed, what's broken, decisions made, and the next 1–3 steps. Keep it short. Commit it with the work.
- Record lasting decisions (stack choices, naming, constraints) under **Decisions** so they aren't re-litigated.
<!-- claude-state:end -->
