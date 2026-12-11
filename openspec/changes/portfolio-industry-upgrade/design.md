## Context

Current state (see proposal.md Why): a Next.js 14.2 Pages Router app (`pages/`, `_app.jsx`) that imports the App-Router-style `app/layout.jsx` as a plain component (it renders a `<div>`, not `<html>/<body>`, so App Router `metadata` exports there are inert), builds with `output: "export"` + `images.unoptimized` (`next.config.mjs`), and keeps all content in one file, `app/constant/data.js`, which mixes JSX icon elements with pure data and uses `module.exports`. There is no `<Head>`/metadata anywhere, no footer or 404 page, `components/NavBar.jsx` reads the active route via `next/navigation`'s `usePathname` inside the Pages Router, and the contact form (`pages/contact/index.jsx`) has no endpoint — the `app/api/admin/*` routes cannot serve it because static export does not run API routes. Owner-supplied inputs (resume PDF, verifiable metrics, production domain, public email, form endpoint) do not exist in the repo yet.

## Goals / Non-Goals

**Goals:**

- Deliver the four spec capabilities (`seo-discovery`, `conversion-contact`, `portfolio-content`, `accessible-navigation`) without leaving the Pages Router or changing any public URL.
- Make `/showcase/[id]` statically generated and deep-linkable under `output: "export"`.
- Establish a single pure-data source for projects usable by pages, static generation, and the sitemap script.

**Non-Goals:**

- No migration to the App Router, no CMS, no blog, no analytics platform selection in this change.
- No new runtime dependencies unless a task proves one necessary (sitemap generation and contact submission use first-party code / a configurable external endpoint).
- No redesign of the dark theme/tokens beyond contrast fixes; brand colors and layout shell language stay.

## Decisions

### Stay on Pages Router; add metadata via a shared `Seo` component

Add `components/Seo.jsx` using `next/head` (per-page title/description/OG/Twitter/canonical via props with site defaults) instead of migrating to App Router `metadata`. Rationale: `app/layout.jsx` is not a real App Router root layout, so metadata there does nothing today; a full router migration is a big-bang rewrite risk disproportionate to this change. Alternative considered: App Router migration — rejected for scope/risk, recorded as possible future change. Site-wide constants (name, role, email, socials, `NEXT_PUBLIC_SITE_URL`) live in a new `app/constant/site.js` consumed by `Seo`, header, footer, and JSON-LD.

### Extract pure project data for static generation and sitemap

Create `app/constant/projects.js`: a plain-JS array (no JSX) with the nine projects plus new fields (`featured`, `order`, `problem`, `approach`, `role`, `outcomes[]`, optional `gallery[]`). Reason: `data.js` contains JSX icons, which (a) cannot be passed through `getStaticProps` serialization for unrelated sections and (b) cannot be imported by a plain Node sitemap script. `pages/showcase/index.jsx` and `[id].jsx` will import from `projects.js` directly; `data.js` keeps the remaining icon-bearing data (nav, about, services) and re-exports or drops `showcase` once pages are migrated. A shared flattener (current nested `slides[].images[]` shape becomes a flat list ordered by `featured` then `order`) normalizes the existing grouping without changing project `id`s/URLs.

### Static showcase routes via `getStaticPaths`/`getStaticProps`

`pages/showcase/[id].jsx` will use `getStaticPaths` (custom `fallback: false`) from `projects.js` and `getStaticProps` returning the serializable project object; unknown ids therefore serve `pages/404.jsx` automatically under static export. Alternative: keep client-side `useRouter` lookup — rejected because it breaks refresh/deep-links and per-page metadata. The page also gains the case-study sections (Problem/Approach/Outcome), a single description render, correctly labeled Live/GitHub actions, and next-project navigation from the flattened order.

### Sitemap/robots generated at build time from pure data

A small Node script (`scripts/generate-seo.mjs`, run from the `build` script before `next build`) imports `projects.js` + `site.js` constants and writes `public/sitemap.xml` (six routes + one per project) and `public/robots.txt`. Rationale: deterministic, no new dependency, works with static export; `next-sitemap` was considered but adds a dependency/config the Pages Router + export setup does not need. The script fails the build if `NEXT_PUBLIC_SITE_URL` is unset (owner input) rather than emitting placeholder-origin URLs.

### Contact form posts to a configurable external endpoint, with `mailto:` fallback

Because static export cannot run the existing `app/api` routes, the form will `fetch`-POST JSON to `NEXT_PUBLIC_CONTACT_FORM_ENDPOINT` (Formspree/Web3Forms-style URL supplied by the owner), with client validation, inline errors (`aria-describedby`), a honeypot field, submitting/success/error states, and Enter-key native semantics (`<label htmlFor>` + named inputs). If the endpoint env var is unset or the request fails, the UI offers a prefilled `mailto:` action preserving the typed message. Alternatives: server-side API route (incompatible with `output: "export"`), pure `mailto:` only (poor UX, retained as fallback), third-party embedded widget (vendor lock-in, styling/privacy loss — rejected). Launch gate: the endpoint must be configured before the form is considered done; `mailto:` degradation is interim only.

### Replace icon rail + Swiper galleries with labeled, grid-first navigation

Header becomes the primary navigation: text links on `md+`, Resume + Contact actions, active state via the Pages Router (`useRouter().asPath`, with `aria-current="page"`) instead of `next/navigation`. The desktop right rail is removed (it overlaps showcase content and communicates only via hover tooltips). On mobile, a bottom bar keeps icon + visible text label, ≥44px targets. Showcase list becomes a responsive CSS grid with stack/category filter buttons (`aria-pressed`), visible title/category/stack/links by default, and hover kept as pure enhancement; Services likewise become a grid rendering `desc` + new `deliverables[]`. Testimonials keep Swiper only if needed, with labeled prev/next controls, keyboard support, quote text as the primary content, and no fixed-height clipping; otherwise a grid. Rationale: removes hover-only and pagination-only dead ends (spec: `accessible-navigation`) and reduces JS. Alternative: keep Swiper everywhere with added controls — rejected for Showcase/Services where a grid is strictly more discoverable.

### Motion and contrast tokens fixed at the source

Remove the rainbow disc cycle, perpetual `animate-pulse`/`animate-bounce`, and mandatory page-wipe; entrance `fadeIn` animations remain once-only and are disabled when `prefers-reduced-motion` is set (CSS media query kills animation/transition, plus a `useReducedMotion`-style guard for the Transition overlay in `_app.jsx`). Hero typewriter is replaced by a static role line (perpetual looping is itself the defect). Adjust the `gray.50` token in `tailwind.config.js` (currently `#585858`, ~2.8:1 on `#121212`) to a value meeting 4.5:1 for secondary text/placeholders, and audit usages. Alternative: per-component color overrides — rejected; token-level fix prevents recurrence.

### Content model extensions in data files (no CMS)

`data.js`/`projects.js` gain only presentational-content fields: services get `deliverables[]`; experience entries get `organization`, optional `url`, `period`, `outcomes[]`; testimonials get real `message`, `role`/`company`, `stars`, optional `sourceUrl`; stats become derived (project count from `projects.js`) or owner-confirmed constants — unsourced counts (auto-incrementing toward 100/50/80) are removed unless the owner confirms them in the input tasks. Icon chips pair each icon with its text label from the same data entry.

### Keep static export image constraints, optimize at source

`images.unoptimized` stays (required by `output:"export"` without a custom loader); instead, showcase/banner images remain WebP, gain explicit `width`/`height`/`sizes`, and any oversized PNG source (e.g. `app/asset/banner.png`) is converted/resized as a task. Alternative: drop static export for a server deployment to regain image optimization — deferred until the owner confirms hosting (Open Questions); it is not required by any spec scenario except through the OpenGraph image, which reuses project WebP.

## Risks / Trade-offs

- [Owner inputs missing: resume PDF, metrics, domain, public email, form endpoint] → Tasks phase 1 marks these blocking inputs with explicit fallbacks (qualitative outcomes, header without Resume until PDF exists is NOT spec-compliant, so launch waits on inputs); the design fails builds (sitemap) or degrades gracefully (`mailto:`) rather than shipping placeholders.
- [`data.js` migration breaks a page import] → Migrate pages one at a time to `projects.js`, keep a re-export until `grep showcase` shows no stale imports, verify with `npm run build` + export listing of generated routes.
- [Removing the icon rail / page transition changes muscle-memory navigation] → Header text nav + labeled mobile bar preserve all six destinations; active-route indication replaces color-only state.
- [External form endpoint becomes a new runtime dependency/privacy surface] → Endpoint is owner-configured env var, honeypot + no message logging in-repo; failure path retains all user input and offers `mailto:`.
- [Static export + `getStaticPaths` with `fallback:false` on unknown ids depends on host 404 handling] → Custom `pages/404.jsx` is generated for every unmatched path by Next; verified against the export output in tasks.
- [Contrast token change alters perceived design] → `gray.50` is used for secondary text/placeholders only; primary/brand colors untouched, verified against the four spec scenarios.

## Migration Plan

Phased, each phase independently buildable and shippable:

1. **Inputs & foundations** — owner inputs (resume, domain, email, metrics, form endpoint); `site.js` constants; pure `projects.js` extraction; `Seo` component + JSON-LD; sitemap/robots generation; `pages/404.jsx`; footer.
2. **Conversion** — header/footer CTAs, resume wiring, contact form with endpoint/`mailto:` fallback, hero rewrite.
3. **Content** — About/Services/Testimonials rewrites on the extended data model; showcase grid + filters; case-study detail pages with static generation.
4. **Accessibility & motion** — labeled navigation, keyboard/focus/contrast fixes, reduced-motion gating, alt-text pass, mobile clipping fixes.
5. **Verification** — `npm run build` (export route listing includes all 9 project pages), metadata/OG/`sitemap.xml` inspection, keyboard-only walkthrough, 360px viewport pass, reduced-motion pass, placeholder/typo grep sweep.

Rollback: each phase is a commit series on top of the preserved URLs/data ids; reverting a phase restores prior pages without route changes. No data migration exists (content lives in repo files), so rollback is `git revert` + rebuild.

## Open Questions

- Production origin/domain for canonical/sitemap/OG URLs (`NEXT_PUBLIC_SITE_URL`) — owner to confirm; blocks the sitemap build step only.
- Hosting target: static export retained, or moving to a server-capable host (would reopen the image-optimization and API-route decisions)? Assumed static export until answered.
- Public contact email and form provider/endpoint key — owner to supply; design degrades to `mailto:` meanwhile.
- Which projects count as flagship vs secondary, and which verifiable outcome metrics exist per flagship — owner input in phase 1; specs forbid inventing numbers meanwhile.
- Primary audience emphasis (Upwork clients vs employers) for CTA ordering in header/hero — assumed dual (Resume + Contact co-primary) until answered; does not change specs, only ordering.
