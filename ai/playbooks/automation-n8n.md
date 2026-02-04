# Playbook — AI Automation (n8n) + Webhooks + Optional Next.js UI

## Goal
Ship a sellable automation solution using n8n as the workflow engine, with production-grade minimum security, observability, and a clean handoff.

This playbook covers:
- Automations triggered by webhook/schedule/manual trigger
- Integrations (CRM, email, Google Sheets/Drive, Slack, Stripe, etc.)
- AI steps (LLM calls, classification, extraction, routing)
- Optional “control panel” UI in Next.js for operators/admin

---

## When to use
- The project’s core value is automation, not a complex web app.
- You need fast integration + reliability + easy iteration.
- You may need a thin UI for:
  - triggering flows
  - showing status
  - configuring API keys (via server env) / settings
  - listing runs/errors (basic)

---

## Default architecture (recommended)
### Core components
1) n8n (workflow engine)
2) Webhook gateway (recommended):
   - A small Next.js Route Handler (or lightweight API) that:
     - validates requests
     - applies auth/rate limit
     - normalizes payloads
     - forwards to n8n webhook
3) Storage (optional, based on requirements):
   - If you must store runs, logs, jobs, or settings:
     - Postgres (small schema)
4) Optional UI (Next.js):
   - admin dashboard (runs, errors, settings)
   - manual trigger for workflows

### Why this works
- Keeps n8n endpoints protected (no public raw n8n webhooks)
- Lets you implement proper validation/auth without fighting n8n
- Enables a sellable “productized automation” experience

---

## Non-negotiable rules (production minimum)
- Never expose raw n8n webhooks publicly unless strictly necessary.
- Validate every inbound payload (schema validation).
- Use secrets only in server env (never in client).
- Implement at least one of:
  - API key auth
  - HMAC signature validation
  - OAuth verification (if applicable)
- Add basic rate limiting for public endpoints.
- Always implement error handling + retry strategy for external APIs.

---

## AI usage guidelines (LLM steps)
- AI must be optional where possible (fallback behavior).
- Always:
  - constrain outputs (JSON schema)
  - validate AI output (Zod or equivalent)
  - log prompts/outputs carefully (redact PII)
- Use deterministic settings where needed (lower randomness).
- Add guardrails: max tokens, timeout, and a failure branch.

---

## Typical deliverables
- Workflow map (diagram or bullet list of steps)
- Integration inventory (APIs, credentials, scopes)
- Data contract (input/output schemas)
- Security plan (auth, validation, rate limits)
- Runbook (how to operate, how to debug)
- Monitoring/logging basics
- Deployment plan + env var list

---

## Sprint plan (default)

### Sprint 0 — Kickoff & scope lock (no code)
Outputs:
- 1–3 workflows max identified for v1 (must-have only)
- Trigger definition per workflow (webhook/schedule/manual)
- Data contracts:
  - input schema
  - expected output schema
- Integration list + credential requirements
- Stack decision locked (ADR):
  - n8n hosting
  - gateway yes/no
  - UI yes/no
Acceptance criteria:
- Each workflow has a clear “done” definition and success metrics

### Sprint 1 — n8n workflow skeleton + dry-run
Outputs:
- Workflow skeleton with:
  - trigger
  - main path
  - error path
  - logging step (basic)
- One integration connected end-to-end (happy path)
Acceptance criteria:
- Happy path works with test payloads
- Clear failure behavior (no silent failure)

### Sprint 2 — Reliability hardening
Outputs:
- Retries + backoff where needed
- Idempotency strategy (avoid double-processing)
- Rate limits / throttling strategy for external APIs
- Dead-letter behavior (store failed items or notify)
Acceptance criteria:
- Controlled behavior under failures (API down, timeouts, bad payloads)

### Sprint 3 — Security & gateway (recommended)
Outputs:
- Webhook gateway with:
  - auth mechanism (API key or signature)
  - payload validation (schema)
  - request logging (safe)
  - forwarding to n8n
- Secrets management documented
Acceptance criteria:
- Raw n8n endpoints not exposed
- Invalid requests rejected deterministically

### Sprint 4 — Optional UI (only if needed)
Outputs:
- Minimal admin UI:
  - list recent runs (or simplified status)
  - show last error
  - manual trigger (optional)
- Minimal RBAC if multi-user
Acceptance criteria:
- Operator can verify success/failure without opening n8n

### Sprint 5 — Launch & handoff
Outputs:
- Deployment checklist
- Env vars list + rotation notes
- Runbook:
  - how to debug
  - where to check logs
  - how to replay failed jobs
- SLA assumptions (what “support” means)
Acceptance criteria:
- Client/operator can run without you babysitting it daily

---

## Feature Mini-Project Protocol (automation edition)
For each workflow, define:
1) Trigger: webhook/schedule/manual + payload schema
2) Steps: nodes list (transform, enrich, call APIs, AI, store)
3) Branches: error path, fallback path
4) Data handling: PII rules, redaction, storage policy
5) Retries & idempotency
6) Notifications: when and where (Slack/email)
7) Acceptance criteria + test cases

---

## Quality Gate checklist
Security
- inbound validation
- auth present
- secrets in env only
- rate limiting for public endpoints
Reliability
- retries and timeouts configured
- idempotency for webhook triggers
- failure branch + notifications
Observability
- minimal structured logs
- correlation id per run
- error summaries available
Compliance (if needed)
- PII redaction
- data retention policy documented

---

## Common risks & countermeasures
- “It works in test but not in prod”:
  - enforce schema validation + logging + correlation id
- Vendor API limits:
  - throttle + queue pattern
- AI hallucinations:
  - constrained JSON + validation + fallback branch
- Credential sprawl:
  - central env var list + rotation notes + least privilege scopes
