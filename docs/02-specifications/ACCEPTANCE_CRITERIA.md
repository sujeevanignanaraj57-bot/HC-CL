# ACCEPTANCE_CRITERIA.md — NexusLab Full BDD Test Contract

```gherkin
Feature: Authentication & Governance (AUTH-001, FEAT-003 / FR-001, FR-007)
  Scenario: AC-004-01 — Valid member login sets HTTP-only SSR cookies
    Given seeded account "fellow@nexuslab.edu" has is_active = true
    When they submit valid credentials on /login
    Then Supabase sets HTTP-only SSR cookies, user redirects to /dashboard, and identity verifies via auth.getUser().

  Scenario: AC-004-02 — Archived alumni or invalid login blocked safely
    Given seeded account "alumni@nexuslab.edu" has is_active = false
    When they attempt to sign in or visit /dashboard
    Then access is denied with an accessible alert without leaking stack traces.

  Scenario: AC-007-01 — Non-PI blocked from PI governance (Security Boundary)
    Given a signed-in Fellow ("fellow@nexuslab.edu")
    When they visit /dashboard/admin/members or invoke promoteMemberAction directly
    Then page returns a 403 view and Server Action returns { success: false, code: 'FORBIDDEN' }.

  Scenario: AC-007-02 — PI promotes member and invalidates public directory
    Given a signed-in Principal Investigator ("pi@nexuslab.edu")
    When they promote an Undergrad to Fellow or toggle is_active
    Then public.profiles updates and updateTag('profiles') refreshes /people immediately.

Feature: Public Showcase & Publications (FEAT-001, FEAT-002 / FR-002..005)
  Scenario: AC-005-01 — Internal grants & confidential amounts stay hidden from anon
    Given public project NEX-2026-NLP01 (is_public = true) and internal NEX-2026-SEC02 (is_public = false)
    When an unauthenticated visitor requests /projects
    Then only NEX-2026-NLP01 renders and grant_amount_lkr is absent from the serialized payload.

  Scenario: AC-006-01 — Zod validates DOI regex, year bounds & BibTeX
    Given a publication form submission with malformed DOI "1234/bad" or year 1980
    When the Server Action runs publicationSchema.safeParse
    Then mutation aborts before PostgreSQL and returns field-level validation errors.

  Scenario: AC-006-02 — Public /publications displays only published papers & copies BibTeX
    Given published and draft papers exist in PostgreSQL
    When an anonymous visitor opens /publications and clicks "Copy BibTeX"
    Then only published rows render and clipboard receives valid BibTeX with aria-live confirmation.

  Scenario: AC-006-04 — Co-author undergrad edits shared draft but cannot read embargoed papers
    Given undergrad@nexuslab.edu is a co-author on a draft paper and not on an embargoed paper
    When they update the shared draft abstract vs. querying the embargoed paper
    Then the draft update succeeds while the embargoed paper and new-paper inserts fail with SQLSTATE 42501.

Feature: Equipment Booking & GiST Concurrency (FEAT-004 / FR-006, NFR-003)
  Scenario: AC-008-01 — Zod rejects invalid time ranges and short purposes
    Given endTime <= startTime, duration > 72 hours, or purpose < 10 chars
    When submitted to createEquipmentBookingAction
    Then Zod rejects the payload before touching PostgreSQL.

  Scenario: AC-008-02 — Overlapping active reservation blocked atomically (23P01)
    Given "8x H100 Cluster" has an active booking from 14:00Z to 16:00Z
    When two users concurrently submit overlapping bookings for 15:00Z to 17:00Z
    Then PostgreSQL EXCLUDE USING gist raises SQLSTATE 23P01 and the UI shows a conflict banner preserving user input.

  Scenario: AC-008-03 — Role-based auto-approval & Undergrad security boundary
    Given "Jetson Orin Rig" has requires_pi_approval = false
    When a Fellow books a free slot vs. an Undergrad submitting a forged status = 'approved' payload
    Then the Fellow booking inserts as 'approved', while the Undergrad forged insert fails with SQLSTATE 42501.

  Scenario: AC-008-04 — PI approves or rejects pending queue items
    Given an Undergraduate booking sits in status = 'pending'
    When "pi@nexuslab.edu" clicks Approve or Reject
    Then status updates atomically and updateTag('equipment-bookings') refreshes the workspace. 

    
```
