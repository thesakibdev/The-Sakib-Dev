## Why

The current portfolio (`public/pages-screenshot/`: home, about, service, showcase + 9 project pages, testimonials, contact) looks cohesive but fails the hiring funnel an industry-standard developer portfolio must pass: the contact form submits nowhere, there is no SEO/social metadata on any page, service descriptions and testimonial text are never actually readable, hover-only interactions hide project information, and placeholder/lorem copy plus typos ship to production. Recruiters and clients therefore cannot discover, verify, or act on the work — the site presents instead of persuading.

## What Changes

- Fix the conversion path: working contact submission with validation, success/error feedback, and a visible email/`mailto:` fallback; primary CTAs (View Work, Resume, Contact) on Home and a persistent footer CTA.
- Add discoverability: per-page `<title>`/description, OpenGraph/Twitter cards, JSON-LD `Person`, `robots.txt` and `sitemap.xml`, and a custom 404 page.
- Rewrite hero positioning (single h1 role + niche statement, availability, proof points) and remove the looping typewriter mislabel, rainbow disc animation, and permanent pulse/bounce motion.
- Make all content real and readable: render existing service descriptions with deliverables/CTAs; About experience entries with company links and outcome bullets (fixing "Fiver"/"udamy" typos); labeled technology chips instead of bare icons; skill claims backed by project evidence rather than unlabeled percentages; no lorem ipsum anywhere.
- Curate showcase: flagship projects first, tutorial-grade projects demoted to a secondary group (existing URLs preserved); project cards show title/stack/links by default (not hover-only); `filter` by stack/category.
- Upgrade project detail pages to case studies: Problem → Approach → Outcome with verifiable metrics, multiple screenshots, no duplicated description, correct Live Site/GitHub actions, next-project navigation.
- Present testimonials as readable quotes with name, role/company, star rating, and source link; authentic Fiverr screenshots become zoomable secondary proof, not the quote itself.
- Accessibility and navigation overhaul: labeled text navigation (desktop + mobile), keyboard-operable tabs/cards, `aria-label`s on icon links, visible focus, WCAG AA contrast for secondary text, `prefers-reduced-motion` support, and no essential interaction gated behind hover.
- Fix structural defects: mobile content hidden by `hidden lg:flex`/viewport-locked layout, mismatched skill bar (90% label vs 85% bar), stat mismatches between screenshot and code, and statically exportable `/showcase/[id]` detail routes (deep-link/refresh must work).
- **BREAKING**: none — all existing routes and showcase URLs are preserved; only content, metadata, navigation labels, and form behavior change.

## Capabilities

### New Capabilities

- `seo-discovery`: per-route metadata, social preview cards, structured data, sitemap/robots, custom 404, and shareable statically generated project routes.
- `conversion-contact`: hero/header/footer CTAs, resume download, and an end-to-end working contact flow with validation and fallbacks.
- `portfolio-content`: truthful, readable content across Home, About, Services, Showcase (curation, filters, case-study detail pages), and Testimonials — no placeholder copy, evidence-backed claims.
- `accessible-navigation`: labeled navigation, keyboard/screen-reader operability, contrast, focus visibility, reduced-motion support, and mobile usability for every page.

### Modified Capabilities

<!-- No existing specs under openspec/specs/; all capabilities above are new. -->

## Impact

- Pages: `pages/index.jsx`, `pages/about/index.jsx`, `pages/service/index.jsx`, `pages/showcase/index.jsx`, `pages/showcase/[id].jsx`, `pages/testimonials/index.jsx`, `pages/contact/index.jsx`, `pages/_app.jsx`; new `pages/404.jsx`.
- Shell/components: `components/Header.jsx`, `components/NavBar.jsx`, `components/SocialIcons.jsx`, `components/Transition.jsx`, `app/layout.jsx`.
- Content/data: `app/constant/data.js` (experience, services, showcase curation/metrics, testimonials), new resume asset under `public/`.
- Styling/config: `app/globals.css`, `tailwind.config.js`, `next.config.mjs` (image optimization + static params for showcase routes).
- New files: `public/robots.txt` (or route), `public/sitemap.xml` (or generated), `public/resume.pdf` (owner-supplied).
- Dependencies: no new runtime dependency planned for contact (mailto + fetch endpoint to be decided in design); existing `swiper`/`framer-motion` usage constrained per accessibility requirements.
- Assumptions recorded for design/tasks: dual audience (clients + employers) until owner confirms otherwise; verifiable metrics and resume PDF are owner-supplied inputs (tracked as blocking-input tasks, not invented).
