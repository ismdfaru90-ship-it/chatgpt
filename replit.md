# AI Chat App (Playwright-powered use.ai interface)

A GPT-style AI chat web app. Users type prompts, and answers are fetched by a Playwright automation engine that logs into use.ai with random emails, sends the prompt using Fable 5, and scrapes the response back to the user.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, also handles Playwright scraping)
- `pnpm --filter @workspace/chat-app run dev` — run the React frontend (port 18228)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + TailwindCSS + shadcn/ui + Wouter
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- Scraper: Playwright (Chromium, headless) targeting use.ai
- API codegen: Orval (from OpenAPI spec)

## Where things live

- `lib/api-spec/openapi.yaml` — API contract (source of truth)
- `lib/db/src/schema/conversations.ts` — conversations table
- `lib/db/src/schema/messages.ts` — messages table
- `artifacts/api-server/src/lib/scraper.ts` — Playwright use.ai scraper
- `artifacts/api-server/src/routes/chat.ts` — POST /api/chat/send, GET /api/chat/stats
- `artifacts/api-server/src/routes/conversations.ts` — conversation CRUD
- `artifacts/chat-app/src/` — React frontend

## Architecture decisions

- Random email generation: the bot tries up to 6 random @gmail.com emails per request; if use.ai asks to verify via email, it closes and retries with a new address
- Playwright runs headless Chromium inside the Express process; each `/api/chat/send` request launches a fresh browser
- Messages are persisted to PostgreSQL so conversation history is preserved across sessions
- The frontend uses React Query to invalidate conversation and message caches after each send, giving zero-latency optimistic updates

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Playwright scraping is slow (~30-90s per request depending on use.ai load); the frontend shows a thinking indicator while waiting
- Chromium binaries live at `.cache/ms-playwright/` — run `pnpm --filter @workspace/api-server exec playwright install chromium` if they are missing after a clean env
