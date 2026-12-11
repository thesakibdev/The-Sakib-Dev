## Purpose

Makes every page of the portfolio discoverable by search engines and shareable on social/professional platforms with correct titles, descriptions, and preview cards, including statically reachable project detail pages.

## ADDED Requirements

### Requirement: Per-route metadata

Every route (`/`, `/about`, `/service`, `/showcase`, `/testimonials`, `/contact`, and each `/showcase/<id>`) SHALL serve a unique, descriptive `<title>` and meta description; project detail pages SHALL derive theirs from the project's title and description.

#### Scenario: Main page titles are unique

- **WHEN** a visitor or crawler requests each main route
- **THEN** each page has a distinct title naming the page and the site owner, and a distinct meta description summarizing that page

#### Scenario: Project page metadata matches the project

- **WHEN** `/showcase/chemistrywala` is requested
- **THEN** the title and description refer to Chemistrywala, not to the generic site or another project

### Requirement: Social preview cards

Every route SHALL provide OpenGraph and Twitter card metadata including title, description, canonical URL, and a preview image; project pages SHALL use the project image when available.

#### Scenario: Link shared on LinkedIn renders a preview

- **WHEN** any page URL is pasted into a platform that reads OpenGraph tags
- **THEN** a preview with the page title, description, and image is available without platform-side guessing

### Requirement: Structured data for the person

Pages SHALL include valid JSON-LD describing the site owner as a `Person` with name, job title, profile links (LinkedIn, GitHub), and known technologies, consistent with visible page content.

#### Scenario: Structured data validates

- **WHEN** the JSON-LD block is parsed by a structured-data validator
- **THEN** it parses as valid JSON-LD and its name/links match the visible header and social links

### Requirement: Crawlable site inventory

The site SHALL publish `robots.txt` permitting crawling and a `sitemap.xml` listing every main route and every showcase project route with absolute URLs on the production origin.

#### Scenario: Sitemap covers all projects

- **WHEN** `sitemap.xml` is fetched
- **THEN** it contains the six main routes and one entry per showcase project currently in the data file

### Requirement: Shareable statically generated project routes

Each showcase project detail URL SHALL be directly requestable (bookmark, refresh, external link) and return the correct project page; URLs for unknown project ids SHALL return the custom 404 page.

#### Scenario: Direct visit to a project page

- **WHEN** a user opens `/showcase/coffee-star` directly in a new tab or refreshes it
- **THEN** the Coffee Star case study renders with its correct title instead of "Project Not Found" or a blank page

#### Scenario: Unknown project id

- **WHEN** a user opens `/showcase/does-not-exist`
- **THEN** the custom 404 page is shown with links back to Home, Showcase, and Contact

### Requirement: Custom 404 page

Requests for unmatched paths SHALL render a branded 404 page with a clear not-found message and navigation to Home, Showcase, and Contact.

#### Scenario: Unknown path

- **WHEN** a user visits `/nonexistent-page`
- **THEN** they see the custom 404 page (not the framework default) and can reach Home or Showcase in one click
