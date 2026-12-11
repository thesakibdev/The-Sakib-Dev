## 1. Owner inputs and data foundations

- [ ] 1.1 Collect and record owner inputs (blocking, do not invent): production domain (`NEXT_PUBLIC_SITE_URL`), public contact email, resume PDF (place at `public/resume.pdf`), verifiable per-project outcome metrics, and flagship vs secondary project designation (default assumption to confirm: Chemistrywala, The Islamics, Coral, Coffee Star = flagship)
- [ ] 1.2 Create `app/constant/site.js`: owner name, role, location, email, social URLs (LinkedIn/GitHub/X/Upwork), and tech list; consume `NEXT_PUBLIC_SITE_URL` with a build-time failure if unset
- [ ] 1.3 Create pure-data `app/constant/projects.js` (no JSX): flatten the nine projects from `data.js`, preserving every `id`, add `featured`/`order` per 1.1, add `problem`, `approach`, `role`, `outcomes[]` (verifiable metrics only, otherwise qualitative), optional `gallery[]`
- [ ] 1.4 Add a shared project flattener/helper (featured-first ordering) and migrate `pages/showcase/index.jsx` data import to `projects.js`; keep `data.js` showcase re-export until 2.3 lands, then remove it and grep for stale imports

## 2. SEO, discovery, and static project routes

- [ ] 2.1 Create `components/Seo.jsx` (next/head): unique title/description per route, canonical URL, OpenGraph + Twitter cards (project image on detail pages), default site OG image; set one descriptive `<h1>` per page through headings work in group 4
- [ ] 2.2 Add JSON-LD `Person` (name, jobTitle, sameAs LinkedIn/GitHub, knowsAbout from `site.js`) in the default layout/head output and validate it parses
- [ ] 2.3 Convert `pages/showcase/[id].jsx` to `getStaticPaths` (`fallback: false`) + `getStaticProps` from `projects.js`; remove client-side `useRouter` lookup; unknown ids fall through to the custom 404
- [ ] 2.4 Create `scripts/generate-seo.mjs` (run in `build` before `next build`) writing `public/sitemap.xml` (6 main routes + 9 project routes, absolute URLs from `site.js`) and `public/robots.txt`; fail the build when `NEXT_PUBLIC_SITE_URL` is missing
- [ ] 2.5 Create `pages/404.jsx`: branded not-found message with links to Home, Showcase, Contact
- [ ] 2.6 Verify `npm run build`: export output contains all 9 `/showcase/<id>` pages plus `sitemap.xml`/`robots.txt`, and each project's `<title>` differs

## 3. Conversion path and contact flow

- [ ] 3.1 Rework `components/Header.jsx`: text nav (md+) + Resume (downloads `public/resume.pdf` from 1.1) + Contact/Hire action on every page; remove perpetual `animate-pulse`/`animate-bounce`
- [ ] 3.2 Create `components/Footer.jsx` (nav links, socials with labels, Contact + Resume actions, copyright) and render it in `app/layout.jsx` on all pages
- [ ] 3.3 Rewrite Home hero CTAs (`pages/index.jsx`): visible "View Work" (`/showcase`), "Download Resume", and "Contact" actions above the fold at mobile and desktop widths
- [ ] 3.4 Rebuild `pages/contact/index.jsx`: labeled named fields (name/email/subject/message, optional project type/budget), required + email validation with inline `aria-describedby` errors and focus-to-first-error, honeypot field
- [ ] 3.5 Wire submission to `NEXT_PUBLIC_CONTACT_FORM_ENDPOINT`: JSON POST with submitting/success/error states, duplicate-submit guard; on failure or missing endpoint keep user input and show a prefilled `mailto:` action built from `site.js` email
- [ ] 3.6 Add direct-contact block on Contact page: clickable email (`mailto:`) plus labeled LinkedIn/GitHub/Upwork links; manually test success and failure paths (valid submit, invalid submit, endpoint down)
- [ ] 3.7 Add `aria-label`s and `rel="noopener noreferrer"` to all external icon links in `components/SocialIcons.jsx` and Header/Footer; drop Facebook/Instagram from primary socials (LinkedIn/GitHub/X/Upwork only unless owner confirms otherwise in 1.1)

## 4. Truthful, readable content

- [ ] 4.1 Home (`pages/index.jsx`): single h1 role+niche statement (correct "MERN"/"Programmer", no typewriter), availability + location line, proof strip derived from `projects.js`/owner-confirmed stats only, featured-work teaser linking to detail pages; meaningful portrait alt text; remove rainbow disc color cycle
- [ ] 4.2 About (`pages/about/index.jsx` + `aboutData`): remove `hidden sm:block`/`hidden lg:flex` gating so bio and stats show at all widths; fix Express bar (90% label = 90% width) or replace bars with linked project-evidence chips; icon+text tech chips; experience entries with organization, period, outcome bullets and corrected names (Fiverr, Udemy, Hitesh Chowdhury); tabs as real buttons (full keyboard semantics in 5.2); remove auto-incrementing unsourced counters or replace with 1.1-confirmed values
- [ ] 4.3 Services (`pages/service/index.jsx` + `ServiceData`): replace Swiper with a grid rendering each service's `desc` and new `deliverables[]` from data; card CTA links to `/contact` (with service context, e.g. subject prefill) — no `href="/"` dead links
- [ ] 4.4 Showcase list (`pages/showcase/index.jsx`): responsive grid, flagship projects first (secondary group below, all URLs preserved); cards show title/category/stack links by default; stack/category filter buttons with `aria-pressed`; hover effects kept only as enhancement
- [ ] 4.5 Project detail (`pages/showcase/[id].jsx`): case-study sections Problem / Approach & role / Technologies / Key Features / Outcome (no duplicated description, no invented metrics per 1.3), hero with correct Live Site/GitHub labels (no play icon), gallery when available, next-project + Back to Showcase navigation
- [ ] 4.6 Testimonials (`pages/testimonials/index.jsx` + `testimonialData`): render real quote text per entry with name, role/company, and star rating; replace all lorem ipsum messages with owner-confirmed quotes (fallback: keep only entries with real text); screenshots become click-to-zoom secondary proof with `sourceUrl` links; remove placeholder intro copy and mount-time random avatar colors (deterministic initials avatar)
- [ ] 4.7 Copy sweep: grep all pages/data for `Lorem ipsum`, placeholder sentences, `Programer`, `Fiver`, `udamy`, `testimonialIMG`, `alt="banner"` — zero hits before verification

## 5. Accessible navigation, motion, and responsive fixes

- [ ] 5.1 Navigation: header text nav with `aria-current="page"` from Pages Router `asPath` (replace `next/navigation` `usePathname` in `components/NavBar.jsx`); mobile bar shows icon + visible text label with ≥44px targets; remove desktop right rail (or keep only with persistent visible labels — must not overlap content)
- [ ] 5.2 Keyboard/focus: tablist semantics or native buttons for About tabs and Showcase filters, visible `:focus-visible` styles site-wide, logical tab order through header → page → footer; pass a keyboard-only walkthrough (tabs, filter, open project, submit contact)
- [ ] 5.3 Contrast/headings: raise `tailwind.config.js` `gray.50` so secondary text/placeholders reach 4.5:1 on `#121212`; exactly one h1 per page, no skipped levels, decorative watermark headings `aria-hidden`; meaningful alt text on all informative images
- [ ] 5.4 Motion: delete perpetual pulse/bounce/color-cycle animations; gate `components/Transition.jsx` page-wipe and entrance animations behind `prefers-reduced-motion` (CSS media query + JS guard in `_app.jsx`); verify with reduced-motion enabled that no infinite animation runs
- [ ] 5.5 Mobile/responsive: remove viewport-locked `.page` clipping (`globals.css`) so all pages scroll fully at 360px; ensure bottom nav/footer never obscures content; check Home/About/Showcase screenshots at mobile width

## 6. Verification and launch gate

- [ ] 6.1 Build/export check: `npm run build` passes; exported routes list matches spec (6 main + 9 projects + 404); open every project URL directly (fresh tab + refresh) and confirm correct page/title
- [ ] 6.2 Discovery check: inspect `<title>`/description/OG tags on each route type, fetch `sitemap.xml`/`robots.txt`, validate JSON-LD, test one project URL in a social-preview debugger
- [ ] 6.3 Accessibility check: keyboard-only pass, screen-reader spot check (nav labels, socials, form errors announced), contrast spot measurements, reduced-motion pass, 360px tap/scroll pass
- [ ] 6.4 Conversion check: submit contact form (success), submit with errors (inline messages + focus), simulate endpoint failure (input preserved + `mailto:` offered), download resume from header/hero/footer
- [ ] 6.5 Content check: re-run the 4.7 grep sweep on rendered output; confirm displayed stats equal data values; confirm no route regressed to placeholder copy; capture fresh desktop + mobile screenshots of all six pages for comparison against `public/pages-screenshot/`
