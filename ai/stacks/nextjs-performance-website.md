# Stack Profile — Next.js Performance Website (Marketing / Landing / Sito vendibile)

## When to use
- Siti marketing/brand, landing, portfolio, brochure site.
- Priorità: SEO, performance, UX, time-to-ship, contenuti aggiornabili.
- Poco o zero “logged-in experience”.

## Default stack
- Next.js (App Router) + TypeScript
- Tailwind CSS
- Content:
  - Option A: MDX / local content (fastest, cheapest)
  - Option B: Headless CMS (Sanity / Strapi) se il cliente deve editare spesso
- Hosting: Vercel
- Analytics: Plausible / PostHog / GA4 (scelta in base a privacy e budget)
- Forms: Formspree / Resend + server action / webhook (no client-only hacks)

## Non-negotiable performance rules
- Image optimization mandatory (next/image), correct sizing, avoid unbounded images.
- Font strategy: self-host or next/font; avoid heavy font stacks.
- Avoid unnecessary client components. Default server components.
- Strict bundle hygiene: no heavy UI libs unless justified.
- Lighthouse mobile target as baseline: Perf ≥ 85, SEO ≥ 90, BP ≥ 90, A11y ≥ 85 (adjust per project).

## SEO baseline
- Metadata per pagina (title/description, OG tags).
- Sitemap + robots.
- Canonicals where needed.
- Structured data only where valuable (Organization/LocalBusiness/Article).
- Clean URL strategy, no param spam.

## Accessibility baseline
- Semantic HTML, headings correct, focus states.
- Color contrast checks for primary UI.
- Keyboard navigation for nav/menu/modal.

## Recommended architecture pattern
- app/(site)/ layout with sections as components
- Content layer:
  - `lib/content` reading MDX or fetching CMS
  - Cache strategy: ISR/revalidate where appropriate
- UI:
  - Component library only if it speeds delivery without performance penalties
  - Prefer minimal primitives + Tailwind

## Security & privacy
- No secrets in client.
- Cookie banner if tracking requires consent (EU/GDPR).
- Avoid embedding third-party scripts unless essential; lazy load if needed.

## “Done” definition
- Core pages shipped + responsive
- Lighthouse targets met (or exceptions documented)
- Basic SEO + analytics wired
- Form works end-to-end + spam mitigation
- Deployment + env vars documented
- Handoff: README + “how to update content”

## Decision checklist (ask user early)
1) Content editing: static (MDX) vs CMS?
2) Languages: single vs i18n?
3) Tracking: none / privacy-first / GA4?
4) Forms: email only vs CRM integration?
5) Animations: minimal vs richer (risk to performance)?
