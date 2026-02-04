# Stack Profile — Next.js SaaS MVP (Web App / Dashboard / Auth / DB)

## When to use
- MVP SaaS con login, ruoli, dashboard, CRUD, pagine dinamiche.
- Priorità: time-to-ship + maintainability + security baseline.
- Iterazione veloce senza “architetture astronautiche”.

## Default stack (recommended)
- Next.js (App Router) + TypeScript
- Tailwind CSS
- DB: Postgres (managed)
- ORM: Prisma
- Auth:
  - Option A: Clerk (fastest for MVP)
  - Option B: NextAuth (more control, more work)
- Validation:
  - Zod for input validation (server-side mandatory)
- Hosting:
  - Vercel (frontend + server actions)
  - DB managed (Neon/Supabase/Railway) based on budget/ops
- Emails: Resend (transactional)
- Storage (if needed): S3-compatible (Cloudflare R2 / AWS S3)
- Observability minimal: error tracking (Sentry optional), structured logs

## Core engineering rules
- Server-first by default; client components only when necessary.
- Every mutation validated server-side (Zod).
- RBAC (roles/permissions) explicit, not “if user then ok”.
- Use transactions for multi-step DB operations where needed.
- No premature microservices. Single repo, clear modules.

## Standard modules (create early)
- Auth & session
- RBAC & authorization helpers
- Data access layer (Prisma) + schema discipline
- API/actions conventions (server actions or route handlers)
- UI patterns for CRUD (table, filters, pagination)
- Error/empty/loading states baseline

## Data model discipline
- Entities defined before UI coding.
- Use “migration-first”: schema -> migration -> typed access.
- Avoid “JSON blobs everywhere” unless justified.

## Security baseline
- Protect every route/action.
- CSRF: use framework defaults; avoid unsafe forms.
- Rate limiting for public endpoints (basic).
- Audit: no user-controlled queries without validation.
- Secrets only server-side. Env vars documented.

## Performance baseline
- Pagination for lists, never load unbounded datasets.
- Caching where sensible for read-heavy pages.
- Avoid chatty client fetching; prefer server queries.

## “Done” definition for MVP
- Critical user flow works end-to-end
- Auth + RBAC in place
- CRUD stable with validation + errors
- Basic analytics/events if required
- Deployment reproducible + env vars + seed instructions
- Minimal test coverage on critical logic OR documented decision to defer

## Decision checklist (ask user early)
1) Users/roles: who does what?
2) Billing now or later?
3) Data sensitivity & compliance constraints?
4) Expected scale (low/med) to choose infra simplicity
5) Integrations (CRM, webhooks, AI, n8n) scope for v1
