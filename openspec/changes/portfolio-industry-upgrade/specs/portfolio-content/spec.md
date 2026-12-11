## Purpose

Ensures all portfolio content across Home, About, Services, Showcase, project case studies, and Testimonials is truthful, readable without hover, and free of placeholder copy, so claims can be verified by a hiring manager or client.

## ADDED Requirements

### Requirement: Home value proposition and proof

Home SHALL state in its single h1 who the owner is and their role/niche, show availability and location, and present only proof points (stats, technologies, featured work) that match underlying data.

#### Scenario: Five-second comprehension

- **WHEN** a first-time visitor lands on Home
- **THEN** without interacting they can state the owner's role, primary stack, availability, and find featured flagship work and social/resume links

#### Scenario: Stats match data

- **WHEN** any count displayed on Home or About is compared to its data source
- **THEN** the displayed number equals the data value (no screenshot/code mismatches, no inflated round numbers without a source)

### Requirement: Truthful About profile

About SHALL show a visible bio at all viewport widths; experience entries SHALL include role, organization (linked when public), period, and at least one outcome bullet; technologies SHALL be presented as icon-plus-text chips; any retained skill bars SHALL have label percentages equal to bar widths and be backed by linked project evidence.

#### Scenario: Experience is verifiable

- **WHEN** a reader opens the Experience tab/section
- **THEN** each role names the organization with a period and outcome, company names are spelled correctly (e.g. Fiverr, Udemy), and technology names appear as readable text, not unlabeled icons

#### Scenario: Mobile bio visible

- **WHEN** About is viewed at a mobile width
- **THEN** the bio paragraph and key stats are visible (not hidden behind desktop-only classes)

### Requirement: Complete service descriptions

Each service card/section SHALL render the service description and deliverables from the data source and a labeled CTA to Contact; no service CTA SHALL link to Home or another unrelated route.

#### Scenario: Service detail readable without interaction

- **WHEN** a visitor views Services at any width
- **THEN** every service shows its description text and a working route to Contact (ideally carrying the service as context)

### Requirement: Curated showcase with visible-by-default cards

Showcase SHALL present flagship projects before secondary/learning projects while keeping every existing project URL reachable. Each project card SHALL show title, category, and technology stack by default (before hover/focus), and visitors SHALL be able to filter projects by stack or category.

#### Scenario: Card content without hover

- **WHEN** Showcase is viewed on a touch device and no hover occurs
- **THEN** each project title, category, and stack are readable and a labeled link to the detail page is reachable

#### Scenario: Existing URLs preserved

- **WHEN** any of the nine current `/showcase/<id>` URLs is opened
- **THEN** the corresponding project page still resolves (demotion in ordering is the only change for secondary projects)

#### Scenario: Filtering works

- **WHEN** a visitor selects a technology/category filter
- **THEN** only matching projects are shown and the active filter is programmatically indicated

### Requirement: Case-study project detail pages

Each project detail page SHALL contain Problem, Approach/owner role, Technologies, Key Features, and Outcome sections; outcome metrics SHALL be owner-verifiable and SHALL NOT be invented where unavailable (qualitative outcome text is used instead). The description SHALL appear once, Live Site and GitHub actions SHALL be labeled by target, and navigation to the next project or full showcase SHALL be offered.

#### Scenario: Complete case study

- **WHEN** a hiring manager opens a flagship project page
- **THEN** they can identify the problem, the owner's specific role/approach, the stack, key features, and a concrete outcome, then visit the live site or source code

#### Scenario: No invented metrics

- **WHEN** a project's outcome data is unavailable from the owner
- **THEN** the Outcome section states qualitative results only and contains no fabricated user counts, durations presented as fact beyond the data file, or percentages

### Requirement: Readable attributed testimonials

Each testimonial SHALL render its quote as readable text with reviewer name, role or company when known, and a star rating; source screenshots, when shown, SHALL be secondary zoomable proof rather than a replacement for the quote text.

#### Scenario: Quote readable at card size

- **WHEN** a visitor views Testimonials
- **THEN** every quote can be read as text (not only inside a small screenshot image), with attribution visible

### Requirement: No placeholder copy or known typos

Published content SHALL NOT contain lorem ipsum, placeholder descriptions (e.g. text beginning "Testimonial Page Description"), or misspellings of the owner's title/brands; role wording SHALL use correct terms ("Programmer", "MERN") consistently (MERN uppercase).

#### Scenario: Content sweep passes

- **WHEN** the rendered copy of all main pages and project pages is reviewed/searched
- **THEN** no "Lorem ipsum", placeholder sentences, "Programer", "Fiver", or "udamy" strings remain
