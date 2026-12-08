# NexusLab — Project Brief & Discovery Decisions (Phase 1)

**Document Status:** Baseline Requirements Brief  
**Phase:** 01 — Discovery  
**Scope:** Single-Lab Instance (Phase 1)  

---

## 1. Executive Summary & Vision

**NexusLab** is a unified **Research Institution Website** and **Internal Lab Portal** designed for a single research laboratory in Phase 1. It bridges two operational surfaces under shared governance:

1. **Public Website:** Showcases the lab’s research thrusts and active projects, peer-reviewed publications (with BibTeX, DOI, and compliant PDF/preprint access), active and alumni member directory, and open/controlled datasets.
2. **Internal Lab Portal:** Centralizes invite-only member onboarding, safety-gated equipment scheduling, an internal publication pipeline, scoped grant allowance tracking, and dataset release governance across three primary roles.

---

## 2. User Roles & Account States

| Role / State | Portal Access | Primary Responsibilities & Scope |
| :--- | :--- | :--- |
| **Public Visitor** | None (Public site only) | Browses research thrusts/projects, published papers, active & alumni directory, and public/embargoed dataset catalogs; submits dataset access requests. |
| **Principal Investigator (PI)** | Full Administrative | Full operational, financial, publishing, onboarding, booking override, and maintenance governance across the lab. |
| **Senior Researcher / PhD Fellow** | Scoped Operational | Manages assigned research/publications, sponsors Undergraduate Assistants/Visiting Scholars, self-books certified Tier 1 & Tier 2 equipment, approves Tier 2 Undergrad bookings, and views scoped non-salary allowances on assigned grants. *(May also hold an optional **Lab Manager** designation for equipment maintenance lockouts.)* |
| **Undergraduate Assistant** | Restricted Operational | Self-books Tier 1 equipment (with valid general safety certification), requests Tier 2 equipment (subject to Senior Researcher/PI approval unless restricted), views lab-wide publication metadata pipeline, and accesses internal/assigned working resources. Zero financial visibility. |
| **Alumni** *(Offboarded State)* | Revoked | Internal login and booking privileges revoked immediately upon departure/graduation. Public profile transitions to the Alumni directory section with preserved project, dataset, and publication attributions. |

*(Note: **Visiting Scholars** can be nominated/sponsored by Senior Researchers into the Pending PI Sign-Off queue; exact role permissions are assigned upon PI provisioning.)*

---

## 3. Public Website Requirements

### 3.1 Research Thrusts & Projects
- Organize lab work by high-level research thrusts and individual projects.
- Link projects to associated lab members (active and alumni), publications, and datasets.

### 3.2 Publications Showcase
- Displays only records promoted to **Published** via PI sign-off.
- Each public entry provides full citation metadata, abstract, **BibTeX** export/copy, and external **DOI** link.
- **Copyright & Embargo Compliance:**
  - If a paper is under publisher embargo, full metadata, abstract, BibTeX, and the DOI link remain public while the full-text PDF is gated until the **embargo release date**.
  - Where publisher policy permits, an approved open-access preprint or accepted manuscript link may be displayed in place of the publisher PDF during the embargo period.

### 3.3 Member Directory (Active & Alumni)
- Split into **Active Members** and **Alumni** sections.
- **Publicly Displayed Fields:** Name, photo, lab role/title, institutional email *(governed by an optional visibility toggle)*, research bio, external links (personal website, ORCID, GitHub), and associated projects/publications/datasets.
- Offboarded members automatically transition to the Alumni section while retaining full historical credit.

### 3.4 Open & Controlled Datasets Catalog
- **Public Open Datasets:** Downloadable directly with mandatory standard license metadata (e.g., `CC-BY 4.0`, `MIT`, `CC0`) selected prior to publication.
- **Embargoed / Controlled Datasets:** Publicly visible at the metadata level only (e.g., awaiting IP review, publication, or IRB/ethics clearance) with a **"Request Access"** contact form instead of direct file downloads.
- **Metrics:** Public dataset downloads record lightweight anonymous download counts, plus optional non-blocking attribution/intent logging for grant reporting.

---

## 4. Internal Lab Portal Requirements

### 4.1 Role Permissions Matrix

| Capability | Principal Investigator (PI) | Senior Researcher / PhD Fellow | Undergraduate Assistant |
| :--- | :--- | :--- | :--- |
| **Member Onboarding** | Directly invite & provision any role; approve/reject pending sponsorships | Sponsor/nominate Undergraduate Assistants or Visiting Scholars (to Pending PI Sign-Off queue) | None |
| **Member Offboarding** | Transition members to Alumni (immediate revocation) | None | None |
| **Tier 1 Equipment Booking** | Self-book *(with general safety cert)* | Self-book *(with general safety cert)* | Self-book *(with general safety cert)* |
| **Tier 2 Equipment Booking** | Self-book *(with instrument cert)*; approve requests | Self-book *(with instrument cert)*; approve Undergrad requests | Request booking *(requires Senior Researcher or PI approval)*; blocked from **Restricted** tools |
| **Booking Override / Maintenance** | Override/bump any booking; set Maintenance Lockout | Set Maintenance Lockout *(only if designated Lab Manager)* | None |
| **Publication Pipeline** | View & edit all drafts/files; approve transition to `Published` | View lab metadata board; edit/view drafts where listed as author; submit for PI sign-off | View lab metadata board; edit/view drafts where listed as author |
| **Grant & Financial Data** | Full visibility (awards, burn rates, line items, indirects, salaries/stipends) | Scoped to assigned grants: Name/ID, End Date, remaining consumables/travel allowance only | Zero financial visibility |
| **Datasets** | Full management & public release governance | Manage assigned datasets (`Internal Only`, `Embargoed`, `Public Open` with license) | View/access authorized internal working datasets |

### 4.2 Member Onboarding & Offboarding Workflows
- **Invite-Only Provisioning:** No public self-registration. Authentication in Phase 1 uses standard email/password plus magic links and/or 2FA.
- **Two-Tier Onboarding:**
  1. **Direct Provisioning:** PIs invite and activate any role immediately.
  2. **Sponsored Nomination:** Senior Researchers nominate Undergraduate Assistants or Visiting Scholars, creating a record in a **Pending PI Sign-Off** queue until approved by a PI.
- **Offboarding:** Marking a member as departed/graduated immediately revokes portal login and active equipment booking privileges, changes account status to **Alumni**, and moves their public directory profile to the Alumni section without breaking historical project, dataset, or publication links.

### 4.3 Equipment Booking & Safety Governance
- **Equipment Tiers & Certification Gating:**
  - **Tier 1 (Standard / Low-Risk)** *(e.g., workstations, general benches, basic microscopes)*: Immediate self-booking for all active roles, gated on an active **general lab safety certification**.
  - **Tier 2 (Specialized / High-Value)** *(e.g., sequencers, cleanroom tools, high-power lasers)*: Immediate self-booking for PIs and Senior Researchers/PhD Fellows holding **instrument-specific certification**. Undergraduate Assistants require per-booking approval from a Senior Researcher or PI. Instruments flagged as **Restricted (No Undergrad Access)** block Undergraduate booking requests entirely.
- **Booking Lifecycle & Accountability Rules:**
  - **Cancellations:** Free cancellation up to **2 hours** before the scheduled start time.
  - **Check-In & No-Show Enforcement:** Failure to check in within **30 minutes** of slot start automatically releases the booking and logs a **No-Show** flag. Accumulating **3 No-Shows within 30 days** temporarily downgrades the user to **approval-required status** across bookings.
- **Overrides & Maintenance Lockouts:**
  - **PI Override:** PIs may bump or override any booking; displaced users receive automatic email and in-app notifications.
  - **Maintenance Lockouts:** PIs and designated Lab Managers can mark an instrument as **Maintenance / Out of Service**, automatically cancelling overlapping bookings and notifying all affected users.
- **Calendar Consumption:** Read-only `.ics` calendar feeds/downloads are provided for personal calendar import.

### 4.4 Publication Pipeline & Visibility Rules
- **Lifecycle States:**  
  `Draft` $\rightarrow$ `Internal Review` $\rightarrow$ `Submitted` $\rightarrow$ `Accepted / Embargoed` $\rightarrow$ `Published` *(plus `Archived / Rejected`)*.
- **Internal Access Boundaries:**
  - **Full Drafts & Attachments:** Accessible and editable only by listed internal authors and PIs.
  - **Lab-Wide Pipeline Board:** Visible to all authenticated lab members at the **metadata-only level** (title, target venue, workflow status, authors) to reduce duplication and foster collaboration.
- **Publication Authority:** Senior Researchers may prepare and submit final metadata and PDFs, but **PI sign-off** (one-click approval) is mandatory to transition any record to **Published** on the public site.

### 4.5 Dataset Access & Governance
- **Visibility States:**
  1. `Internal Only`: Working data restricted to authorized internal portal members.
  2. `Embargoed / Controlled`: Metadata exposed publicly with a "Request Access" form; files remain restricted pending IP, publication, or IRB/ethics clearance.
  3. `Public Open`: Publicly downloadable with mandatory license selection (`CC-BY 4.0`, `MIT`, `CC0`, etc.).
- **Grant Reporting Support:** Tracks anonymous download counts and optional, non-blocking user attribution/intent entries.

---

## 5. Data Privacy & Security Boundaries

### 5.1 Grant & Financial Data Tiering
- **PIs:** Unrestricted access to all grant records—total award amounts, indirect/overhead costs, burn rates, line-item expenses, and personnel salaries/stipends.
- **Senior Researchers / PhD Fellows:** Strictly scoped to **assigned grants only**, exposing exclusively:
  - Grant Name / ID
  - Grant End Date
  - Remaining project consumables / travel allowance
  - *(All salaries, stipends, total award amounts, burn rates, and overhead figures are completely hidden.)*
- **Undergraduate Assistants:** Zero financial or grant-budget visibility.

### 5.2 Personal & Operational Data Boundaries
- **Strictly Internal (Never Exposed Publicly):**
  - Personal email addresses, phone numbers, emergency contacts
  - Student/staff ID numbers
  - Safety and ethics training certifications/records
  - Granular equipment booking history and no-show logs
- **Publicly Permissible (Member Directory):**
  - Name, photo, lab role/title, institutional email *(opt-in toggle)*, research bio, ORCID/GitHub/personal website links, and linked projects/publications/datasets.

---

## 6. Explicit Phase 1 Non-Goals

To keep Phase 1 focused and deliverable, the following capabilities are **explicitly out of scope**:

### 6.1 Deferred External Integrations
- University SSO / SAML authentication (Phase 1 uses standard email/password, magic links, and/or 2FA).
- Automated syncing with ORCID, Crossref, PubMed, or Google Scholar (Phase 1 relies on manual entry and BibTeX import).
- Institutional finance, grant accounting, or procurement ERP integrations.
- Two-way Google Calendar / Outlook synchronization (read-only `.ics` feeds/downloads only).
- Automated DOI minting via DataCite or Zenodo APIs.

### 6.2 Deferred Functional Scope
- Full Electronic Lab Notebooks (ELNs) or experimental protocol version control.
- Chemical/reagent inventory tracking, barcode scanning, and automated purchase order (PO) workflows.
- Equipment usage billing, internal chargebacks, or payment processing.
- Multi-lab or multi-department tenancy (Phase 1 serves a single lab instance).
- Real-time collaborative manuscript or rich-text editing inside the portal.

---

## 7. Open Questions for Next Discovery / Design Phase

Before moving into domain modeling and UX specification, the following operational edge cases should be confirmed:
1. **Visiting Scholar Permissions & Lab Manager Flag:** Confirm whether *Lab Manager* is modeled as an add-on permission flag on a PI/Senior Researcher account, and whether *Visiting Scholars* map to *Senior Researcher* or *Undergraduate Assistant* defaults upon PI approval.
2. **No-Show Downgrade Recovery:** Define how a temporary "approval-required" status (triggered by 3 no-shows in 30 days) is lifted—automatically after a cooling-off period (e.g., 30 days) or exclusively via manual PI/Lab Manager reset.
3. **Equipment Check-In Mechanism:** Since hardware/barcode scanning is deferred in Phase 1, confirm that the 30-minute check-in window relies on an in-portal self-check-in action (e.g., clicking "Check In" on the active booking).
