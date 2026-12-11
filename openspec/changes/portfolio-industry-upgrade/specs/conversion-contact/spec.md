## Purpose

Turns portfolio visits into actionable leads by giving every page clear calls to action and an end-to-end working contact flow with validation, feedback, and direct-contact fallbacks.

## ADDED Requirements

### Requirement: Primary calls to action on Home

The Home hero SHALL present text-labeled actions to view the showcase, download the resume (PDF), and contact the owner, without requiring scroll or hover on desktop or mobile.

#### Scenario: First-screen actions

- **WHEN** the Home page loads at mobile and desktop widths
- **THEN** "View Work", "Download Resume", and "Contact" (or equivalent clear labels) are visible and operable

### Requirement: Persistent header and footer actions

The site header SHALL expose Resume and Contact/Hire actions on every page, and every main page SHALL end with a footer containing navigation, social profile links, a contact/resume action, and copyright.

#### Scenario: Action available from any page

- **WHEN** a visitor is on any main route
- **THEN** the header actions are present, and scrolling to the bottom reveals the footer with the same conversion actions

### Requirement: Labeled, validated contact form

The contact form SHALL collect name, email, subject, and message (and MAY collect project type/budget) with a visible `<label>` per field bound to its input, required-field and email-format validation, and inline error messages associated with the field.

#### Scenario: Empty submission is rejected inline

- **WHEN** a visitor submits the contact form with empty or invalid fields
- **THEN** submission does not occur, each invalid field shows a specific error, and focus moves to the first invalid field

#### Scenario: Labels and placeholders

- **WHEN** the contact page is inspected with assistive technology or placeholders are ignored
- **THEN** every field still has a perceivable label (placeholder text alone is never the only label)

### Requirement: Successful and failed submission handling

On valid submission the form SHALL send the message to the configured endpoint and show a success confirmation without navigating to an error page or losing the entered data silently; on failure it SHALL show an error with retry guidance and a direct email alternative.

#### Scenario: Valid message is sent

- **WHEN** a visitor submits valid contact details and the endpoint accepts them
- **THEN** a success message is displayed, the form is cleared or disabled against duplicate sends, and no navigation to a 404 occurs

#### Scenario: Submission fails

- **WHEN** the endpoint is unreachable or returns an error
- **THEN** the entered text remains in the form, an error explains what happened and how to retry, and a `mailto:` link to the owner is offered

### Requirement: Direct contact alternatives

The contact page SHALL display a clickable email address (`mailto:`) and labeled links to LinkedIn, GitHub, and Upwork, independent of the form.

#### Scenario: Contact without the form

- **WHEN** a visitor who does not want to use the form looks for another channel
- **THEN** the email address and profile links are visible on the contact page in text form

### Requirement: Resume download

The resume action SHALL download or open a real owner-supplied PDF resume asset; no resume CTA SHALL link to an external marketplace profile in its place.

#### Scenario: Resume action works

- **WHEN** a visitor activates "Download Resume" on any page where it appears
- **THEN** the owner's resume PDF is downloaded/opened from the site origin
