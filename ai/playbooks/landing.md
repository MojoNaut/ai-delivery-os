# Playbook — Landing / Marketing Website (Performance-first)

## Goal
Ship a sellable, high-performance marketing site with strong SEO basics, clean UX, and a conversion-focused funnel.

## Typical deliverables
- Sitemap + page goals
- Content plan (copy blocks + CTAs)
- Design constraints (references + component rules)
- Implementation plan (3–5 steps)
- Lighthouse targets (mobile)
- Deployment + analytics + forms end-to-end

## Success criteria (default)
- Clear value proposition above the fold
- Conversion path: primary CTA visible within first viewport
- Mobile-first usability (no layout shift)
- Lighthouse mobile baseline: Perf ≥ 85, SEO ≥ 90, BP ≥ 90, A11y ≥ 85
- Form submits end-to-end + spam mitigation
- Basic analytics events for CTA/form

## Sprint plan (default)
### Sprint 0 — Kickoff & decisions (no code)
- Inputs: Project Brief + references
- Outputs:
  - Stack decision locked (ADR)
  - Sitemap locked
  - Conversion goal + CTA definition
  - Risk list + performance budget
- Acceptance criteria:
  - Decisions documented, scope boundaries explicit

### Sprint 1 — Skeleton + global layout
- Outputs:
  - App layout, navigation, footer
  - Typography scale + spacing system
  - Reusable section components (Hero, CTA, Features, FAQ)
- Acceptance criteria:
  - Responsive baseline
  - No heavy client JS by default
  - Navigation usable with keyboard

### Sprint 2 — Content implementation + SEO baseline
- Outputs:
  - Pages implemented with real copy (or placeholders if missing)
  - Metadata per page, OG, sitemap, robots
  - Image optimization and font strategy in place
- Acceptance criteria:
  - SEO baseline present and validated
  - No broken links, no placeholder titles

### Sprint 3 — Conversion layer + integrations
- Outputs:
  - Form flow (contact/lead) with server-side handling
  - Analytics setup + key events (CTA click, form submit)
  - Cookie consent strategy if needed
- Acceptance criteria:
  - Form tested end-to-end
  - No secrets on client, no insecure endpoints

### Sprint 4 — Hardening & launch
- Outputs:
  - Performance pass (bundle hygiene, image sizing, lazy loading where needed)
  - A11y pass (headings, focus, contrast, labels)
  - Launch checklist + README handoff
- Acceptance criteria:
  - Lighthouse meets targets or exceptions documented
  - Deploy stable + env vars documented

## Quality Gate checklist (run before launch)
- Performance:
  - next/image everywhere for content images
  - no unbounded images, correct sizes
  - avoid heavy animation libs; if used, justify and lazy load
- SEO:
  - metadata ok, OG ok, sitemap ok, canonical strategy ok
- A11y:
  - keyboard nav, focus states, semantic headings
- Reliability:
  - form error handling + success state
- Privacy:
  - cookie banner if tracking requires consent

## Common risks & countermeasures
- Missing copy -> enforce placeholder structure, block content work as separate task
- Animation bloat -> minimal-by-default, measure impact
- Scope creep -> freeze sitemap early, changes require impact analysis
