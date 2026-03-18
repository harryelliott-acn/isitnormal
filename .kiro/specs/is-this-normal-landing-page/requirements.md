# Requirements Document

## Introduction

A static landing page for "Is this normal?" — a coaching and community platform for parents. The page introduces the platform's value proposition, communicates the problem it solves, describes the features being built, and captures email sign-ups from interested parents. It is a single-page HTML/CSS/JS site with a clean, minimal design using a purple/lavender accent colour.

## Glossary

- **Page**: The single static HTML webpage being built
- **Hero_Section**: The top section of the Page containing the headline, subtitle, body copy, and primary email sign-up
- **Problem_Section**: The section explaining the gap in parental support that the platform addresses
- **Mission_Section**: The section describing what "Is this normal?" is being built to do
- **Features_Section**: The section listing the three core platform features in a column layout
- **CTA_Section**: The bottom call-to-action section with a secondary email sign-up form
- **Email_Form**: An input field and submit button pair used to capture a visitor's email address
- **Validator**: The client-side logic responsible for validating email input before submission

## Requirements

### Requirement 1: Hero Section

**User Story:** As a prospective user, I want to see a compelling hero section when I land on the page, so that I immediately understand what the platform is and who it is for.

#### Acceptance Criteria

1. THE Page SHALL display the headline text "'Is this normal'?" as the primary heading in the Hero_Section.
2. THE Page SHALL display the subtitle "A coaching & community platform for parents" beneath the headline.
3. THE Page SHALL display the body copy beginning "Nobody prepares you for the moment at 2am..." in the Hero_Section.
4. THE Page SHALL display the sub-text "For expectant parents and parents in the early years." followed by a prompt to sign up.
5. THE Hero_Section SHALL contain an Email_Form for visitor sign-up.

### Requirement 2: Problem Section

**User Story:** As a prospective user, I want to read about the problem the platform solves, so that I feel understood and motivated to learn more.

#### Acceptance Criteria

1. THE Page SHALL display the heading "The village disappeared. Nothing replaced it." in the Problem_Section.
2. THE Problem_Section SHALL contain body copy describing the gap between available parenting tools (books, apps) and the emotional support parents actually need.
3. THE Problem_Section SHALL contain the paragraph beginning "The village that used to hold new parents..."
4. THE Problem_Section SHALL display a decorative illustration or icon element alongside the text.

### Requirement 3: Mission Section

**User Story:** As a prospective user, I want to understand the platform's mission, so that I know whether it is relevant to my situation.

#### Acceptance Criteria

1. THE Page SHALL display the heading "Is this normal? is being built for exactly that gap." in the Mission_Section.
2. THE Mission_Section SHALL contain body copy describing the platform as centred on the parent's milestones, not the baby's.
3. THE Mission_Section SHALL display the tagline "Not a manual for your baby. A companion for your journey."

### Requirement 4: Features Section

**User Story:** As a prospective user, I want to see what the platform will offer, so that I can decide whether to join the waitlist.

#### Acceptance Criteria

1. THE Page SHALL display a Features_Section with the heading "What we're building".
2. THE Features_Section SHALL display three feature columns: "Milestone coaching", "Your stage, your people", and "The village".
3. WHEN the viewport width is 768px or greater, THE Features_Section SHALL display the three columns side by side in a horizontal layout.
4. WHEN the viewport width is less than 768px, THE Features_Section SHALL display the three columns stacked vertically in a single-column layout.
5. THE Page SHALL display a descriptive body text paragraph beneath each feature column heading.

### Requirement 5: CTA / Waitlist Section

**User Story:** As a prospective user who has read the page, I want a clear call to action at the bottom, so that I can easily sign up to the waitlist.

#### Acceptance Criteria

1. THE Page SHALL display a CTA_Section at the bottom of the page with the heading "We're building this with a small founding group of parents right now."
2. THE CTA_Section SHALL contain the supporting text "If you'd like to be part of shaping it — and get early access when we launch — leave your details below."
3. THE CTA_Section SHALL display the reassurance text "No spam. Just updates when we're ready for you."
4. THE CTA_Section SHALL contain an Email_Form for visitor sign-up.

### Requirement 6: Email Form Validation

**User Story:** As a visitor, I want to be told if I've entered an invalid email address, so that I don't accidentally submit a broken sign-up.

#### Acceptance Criteria

1. WHEN a visitor submits an Email_Form with an empty input field, THE Validator SHALL display an inline error message prompting the visitor to enter an email address.
2. WHEN a visitor submits an Email_Form with a value that does not match a valid email format, THE Validator SHALL display an inline error message indicating the email address is invalid.
3. WHEN a visitor submits an Email_Form with a valid email address, THE Validator SHALL clear any existing error messages and display a confirmation message to the visitor.
4. THE Validator SHALL validate email input on form submission without requiring a page reload.

### Requirement 7: Visual Design

**User Story:** As a visitor, I want the page to feel clean and trustworthy, so that I feel confident engaging with the platform.

#### Acceptance Criteria

1. THE Page SHALL use a purple/lavender accent colour for all Email_Form submit buttons and interactive elements.
2. THE Page SHALL use a centered, single-column layout for all sections on mobile viewports.
3. THE Page SHALL use simple, readable typography with sufficient contrast between text and background.
4. THE Page SHALL be a self-contained static file requiring no server-side processing or external build tools.
