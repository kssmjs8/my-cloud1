# جسر الملفات — FileBridge

تطبيق شخصي وآمن لنقل الملفات بين الهاتف والكمبيوتر بكلمة سر خاصة.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/file-bridge run dev` — run the frontend (port 20990)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `SESSION_SECRET` — session signing secret (already set)
- Optional env: `APP_PASSWORD` — app login password (default: `changeme`)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS + shadcn/ui + Framer Motion
- API: Express 5 + express-session + multer
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI contract (source of truth)
- `lib/db/src/schema/files.ts` — files table schema
- `artifacts/api-server/src/routes/auth.ts` — login/logout/me endpoints
- `artifacts/api-server/src/routes/files.ts` — file upload/download/delete/list endpoints
- `artifacts/api-server/uploads/` — stored file blobs on disk
- `artifacts/file-bridge/src/` — React frontend (PWA, Arabic RTL, dark mode)

## Architecture decisions

- Single-password auth using express-session (no multi-user, no OAuth — fully personal)
- File blobs stored on filesystem (`uploads/` dir), metadata in PostgreSQL
- File upload handled via raw `fetch + FormData` (not codegen) because multipart breaks Orval Zod codegen
- PWA manifest for install-to-homescreen on mobile and desktop
- Always dark mode, Arabic RTL — no light mode toggle

## Product

- Password-protected personal file vault
- Upload any file from phone or computer, download or delete from any device
- Dark mode UI in Arabic, responsive for mobile and desktop
- Installable as a standalone app (PWA) — no browser chrome needed

## User preferences

- Personal & private app — single owner, no registration
- Arabic UI, dark mode always on
- PWA support for homescreen installation

## Gotchas

- `APP_PASSWORD` defaults to `changeme` — always change this via environment secret before deploying
- File uploads are stored in `artifacts/api-server/uploads/` — this directory is ephemeral on serverless deploys; for persistence, consider object storage
- Session cookie is `sameSite: "none"` in production to work across proxy domains

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
