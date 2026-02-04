# Launch Checklist — Websites + SaaS MVP + n8n Automations (Go/No-Go)

## Purpose
Standardize launches so projects are sellable, reliable, and supportable.
This checklist is mandatory before production go-live.

---

## 0) Go/No-Go Criteria (decision gate)
Go live ONLY if:
- Critical user flow works end-to-end (happy path + key failure cases)
- No P0 security issues (secrets exposure, broken auth, open endpoints)
- Observability baseline exists (logs + error visibility)
- Rollback path is defined
- Client-facing content is finalized (or explicitly accepted as placeholder)

No-Go if:
- Auth/RBAC can be bypassed (SaaS)
- Raw n8n webhooks exposed publicly with no auth (Automation)
- Forms fail or silently drop leads (Landing)
- Unbounded data loads cause timeouts (SaaS)
- Missing legal basics (cookie consent when required)

---

## 1) Scope & content freeze
- Requirements are frozen for launch (only bug fixes allowed)
- Sitemap or screens list matches what is shipped
- Copy reviewed and approved (or exceptions documented)
- Assets optimized (images, icons, fonts) and final versions stored in repo/CMS
- “Known limitations” documented in README or release notes

Deliverable:
- Release notes v1.0 (short) + Known limitations

---

## 2) Environments & configuration (mandatory)
- Environments defined: local + staging + production (minimum staging+prod if possible)
- `.env` variables documented (name + purpose + where set)
- Secrets are server-only, never in client bundles
- Production domain configured with correct DNS
- HTTPS active, valid certificates

For SaaS / Automation:
- DB connection strings correct for prod
- Storage credentials validated (if used)
- Webhooks point to prod endpoints

Deliverable:
- `ENV_VARS.md` (or README section) with required env vars

---

## 3) Security baseline
### Websites / Landing
- Form endpoints protected against abuse (rate limit / captcha / honeypot)
- No client-side secrets, no public admin pages

### SaaS MVP
- Auth works correctly: sign-in/out + session expiry
- RBAC enforced server-side (not only UI)
- All mutations validated server-side (schema validation)
- Public endpoints rate-limited if applicable
- No IDOR risks on resource access (user can’t access others’ records)

### n8n Automation
- Raw n8n webhooks NOT exposed publicly (preferred)
- Gateway enforces:
  - auth (API key / signature / OAuth validation)
  - payload schema validation
  - rate limiting
- PII handling defined (redaction policy, retention)

Deliverable:
- Short “Security Notes” section in README (what’s protected and how)

---

## 4) Reliability & error handling
- Every critical operation has:
  - timeout handling
  - clear error messages (user-facing where relevant)
  - retry strategy where appropriate (especially integrations)
- No silent failures:
  - errors are logged with correlation id or run id

SaaS MVP:
- Background jobs (if any) have failure visibility and replay plan

n8n:
- Error path configured (dead letter behavior or notification channel)
- Idempotency strategy for webhook triggers (avoid duplicates)

Deliverable:
- Runbook: “How to debug” + “How to replay failures”

---

## 5) Performance & UX quality gate
### Next.js Website / Landing
- Images served via optimization strategy (e.g., next/image) with correct sizing
- Fonts optimized (next/font or self-host), no layout shift
- Avoid heavy client bundles; client components only when necessary
- Mobile UX verified (scroll, nav, forms, tap targets)

### SaaS MVP
- Lists are paginated or bounded
- No “load everything” queries in production paths
- Loading/empty/error states exist for core screens

Targets (default baseline):
- Lighthouse Mobile: Performance ≥ 85, SEO ≥ 90, Best Practices ≥ 90, A11y ≥ 85
- If targets not met, document exceptions + mitigation plan

Deliverable:
- Performance notes + measured results (screenshots or metrics)

---

## 6) SEO (websites/landing)
- Metadata set per page (title, description, OG)
- Sitemap and robots configured
- Canonical strategy defined where needed
- 404 page exists
- Internal links validated (no broken links)

Deliverable:
- SEO checklist pass note in release notes

---

## 7) Analytics & tracking (if used)
- Analytics tool configured correctly
- Events tracked for primary conversions:
  - CTA click
  - form submit success
  - signup (SaaS) if applicable
- Consent logic implemented if required (EU/GDPR)

Deliverable:
- List of tracked events + where to verify

---

## 8) Data & migrations (SaaS / Automation with DB)
- Migrations applied successfully to staging and production
- Backups enabled (managed DB settings)
- Seed/demo data plan (if needed) documented
- Data retention policy defined if collecting PII

Deliverable:
- DB notes: migration commands + backup policy

---

## 9) Deployment & rollback
- Deploy pipeline known and reproducible (manual steps documented if no CI)
- Staging deploy tested before prod
- Rollback plan defined:
  - previous deployment restore
  - DB rollback strategy (or “forward-only migrations” policy)

Deliverable:
- “Deploy & rollback” section in README

---

## 10) Monitoring & logs (minimum viable observability)
- Logs accessible and meaningful for:
  - auth failures (SaaS)
  - webhook failures (automation)
  - form failures (landing)
- Error tracking optional but recommended (SaaS/Automation)
- Alerts/notifications:
  - at least one channel for critical failures (email/Slack)

Deliverable:
- Where to check logs + what to look for

---

## 11) Legal & compliance (as applicable)
- Privacy policy and cookie policy published (if required)
- Cookie banner configured if tracking requires consent
- Data handling explained (what is stored, why, retention)

Deliverable:
- Links + compliance notes

---

## 12) Client handoff package (sellable delivery)
- README:
  - what it does
  - how to run locally
  - env vars
  - deploy steps
- Content update instructions (CMS or content files)
- Admin/operator guide (SaaS/Automation)
- Support boundaries:
  - what is included
  - what is out of scope
  - SLA assumptions (if any)

Deliverable:
- Handoff folder or README section “Handoff”

---

## 13) Post-launch validation (first 24–72h)
- Verify:
  - forms deliver leads correctly
  - auth sessions stable (SaaS)
  - key workflows run successfully (n8n)
  - analytics events firing
- Collect early signals:
  - conversion rate baseline
  - error rate
  - latency spikes
- Create a “Stabilization backlog”:
  - bugs
  - small UX improvements
  - performance improvements

Deliverable:
- Post-launch report (short) + prioritized stabilization backlog

---

## Sign-off (internal)
- Tech sign-off: ✅
- Content sign-off: ✅
- Client sign-off (if applicable): ✅
- Go-Live timestamp:
- Owner on-call for first 24h:
