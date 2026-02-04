# Playbook — SaaS MVP (Next.js + Auth + DB)

## Goal
Ship a commercially viable MVP with a single critical user flow, authentication, stable data model, and production-grade minimum security.

## MVP success criteria (default)
- Critical flow works end-to-end without manual fixes
- Auth + RBAC implemented (even if simple)
- Data model stable for v1 (documented)
- Validation server-side for every mutation
- Basic observability (structured logs; error tracking optional)
- Deployment reproducible with env vars documented

## MVP scope rules
- Must-have only. Every “nice-to-have” goes to backlog.
- One core persona, one core job-to-be-done.
- No billing unless it’s essential to validate value (otherwise “billing-ready” architecture only).

## Sprint plan (default)
### Sprint 0 — Product & architecture lock (no code or minimal)
- Outputs:
  - Problem statement + MVP boundaries
  - Core user story + acceptance criteria
  - Entity list + rough schema
  - Stack decision locked (ADR): auth choice, DB choice, hosting
- Acceptance criteria:
  - One critical flow defined
  - Scope boundaries explicit

### Sprint 1 — App skeleton + auth + RBAC baseline
- Outputs:
  - Project scaffold + routing structure
  - Auth integrated (Clerk/NextAuth)
  - Authorization helpers (role checks)
  - Protected routes pattern established
- Acceptance criteria:
 a - User can sign in/out
  - Protected pages inaccessible when unauthenticated
  - Role checks exist even if only “admin/user”

### Sprint 2 — Data model + CRUD foundation (small, stable)
- Outputs:
  - Prisma schema + migrations
  - DB connection + typed queries
  - First CRUD module for the core entity
  - UI states (empty/loading/error/success)
- Acceptance criteria:
  - Migrations reproducible
  - Validation (Zod) on create/update
  - Pagination for lists if list can grow

### Sprint 3 — Critical flow end-to-end (the “money path”)
- Outputs:
  - The full core workflow implemented
  - Guardrails: validation, errors, permissions
  - Minimal analytics/events (optional but recommended)
- Acceptance criteria:
  - End-to-end demo scenario passes reliably
  - No manual DB edits required

### Sprint 4 — Hardening & launch
- Outputs:
  - Basic rate limiting for public endpoints
  - Audit key security points (no secrets on client, no open actions)
  - Seed/demo data script if useful
  - Deploy + env vars + README + rollback notes
- Acceptance criteria:
  - Reproducible deploy
  - Known risks documented and accepted

## Feature Mini-Project Protocol (mandatory)
For each feature:
- User story + non-goals
- Data model changes (if any)
- API/actions needed
- UI states
- Validation & permissions
- Acceptance criteria
- 3–7 implementation steps

## Quality Gate checklist (before launch)
- Security:
  - all mutations validated server-side
  - RBAC enforced server-side
  - no public data leaks (check list endpoints)
- Data:
  - migrations tracked
  - no breaking schema drift without ADR
- Performance:
  - pagination, no unbounded loads
- Reliability:
  - error boundaries, consistent empty/loading states
- Ops:
  - env vars documented
  - minimal logs for key actions

## Common risks & countermeasures
- Overbuilding -> enforce must-have only, backlog everything else
- Unstable data model -> freeze schema early; ADR for changes
- Auth complexity -> choose “fast auth” for MVP, refactor later
- Integration creep -> isolate integrations behind a service module
