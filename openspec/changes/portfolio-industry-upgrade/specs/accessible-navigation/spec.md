## Purpose

Guarantees every portfolio page is navigable and consumable by keyboard, touch, and assistive-technology users, with labeled navigation, visible focus, sufficient contrast, and motion that respects user preferences.

## ADDED Requirements

### Requirement: Labeled navigation at all breakpoints

Primary navigation SHALL expose a text label or accessible name for every destination at mobile and desktop widths, and SHALL programmatically indicate the current page (`aria-current`) rather than relying on color alone.

#### Scenario: Mobile visitor identifies destinations

- **WHEN** a visitor uses the mobile bottom/top navigation on first visit
- **THEN** each icon is accompanied by a perceivable label and the current route is indicated in text/ARIA, not only by red color

### Requirement: Accessible names for icon controls

Every icon-only link or button (social profiles, header download icon, carousel controls, card actions) SHALL have an `aria-label` describing its destination or action.

#### Scenario: Screen reader announces social links

- **WHEN** a screen-reader user tabs through the social links
- **THEN** each is announced by platform name (e.g. "GitHub — thesakibdev"), never as an unlabeled graphic

### Requirement: Keyboard operability and visible focus

Tabs, filters, cards, carousel controls, and forms SHALL be fully operable by keyboard with a visible focus indicator and logical tab order; interactive tabs SHALL use tablist semantics or native buttons.

#### Scenario: Keyboard-only completion

- **WHEN** a user navigates with only a keyboard
- **THEN** they can switch About tabs, filter Showcase, open a project, and submit Contact, seeing focus at every step

### Requirement: No hover-only essential content

Content or actions required to understand or use a page SHALL NOT depend solely on hover, `group-hover`, or pointer position.

#### Scenario: Touch navigation of showcase cards

- **WHEN** a touch user views Showcase and Testimonials
- **THEN** project titles/actions and testimonial quotes are available without any hover gesture

### Requirement: Contrast and heading semantics

Body and secondary text SHALL meet WCAG AA contrast (4.5:1 for normal text) against their backgrounds; each page SHALL contain exactly one `<h1>` with a non-skipping heading hierarchy; decorative oversized background headings SHALL be hidden from assistive technology (`aria-hidden`).

#### Scenario: Heading outline is sane

- **WHEN** the heading outline of any main page is extracted
- **THEN** there is one h1, levels do not skip (h2→h4), and duplicated watermark text is absent from the outline

#### Scenario: Secondary text contrast

- **WHEN** placeholder/secondary text colors on Contact and Testimonials are measured against the page background
- **THEN** normal-size text meets at least 4.5:1 contrast

### Requirement: Reduced motion and no perpetual animation

With `prefers-reduced-motion: reduce`, looping/perpetual animation (typewriter, pulse, bounce, rainbow color cycling, page-wipe transitions, autoplaying carousels) SHALL be disabled or replaced with static equivalents; by default, decorative elements SHALL NOT animate perpetually.

#### Scenario: Reduced-motion user

- **WHEN** the operating system requests reduced motion and any page is loaded
- **THEN** no infinite pulse/bounce/color-cycle animation runs and page transitions are instant or simple fades

### Requirement: Mobile usability without clipping

No page SHALL lock content inside a fixed viewport height or hide primary content at small widths; navigation and CTAs SHALL remain reachable and primary tap targets SHALL be at least 44×44 CSS pixels.

#### Scenario: Small-screen scroll and tap

- **WHEN** Home, About, and Showcase are viewed at 360px width
- **THEN** all content can be scrolled into view (nothing clipped by `overflow:hidden`/100vh locking or the bottom nav) and primary nav/social targets are at least 44×44px

### Requirement: Meaningful alternative text

Images SHALL carry alternative text describing their subject (person projects, people); generic alt text such as "banner" or "testimonialIMG" SHALL NOT be used, and purely decorative images SHALL have empty alt.

#### Scenario: Alt text review

- **WHEN** images on Home, Showcase, and Testimonials are listed with their alt text
- **THEN** each informative image describes its subject (e.g. portrait of the owner, project screenshot title) and none uses the placeholder values above
