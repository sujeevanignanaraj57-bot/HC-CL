# NexusLab — Product Requirements Document (PRD)

**Document ID:** `PRD-NEXUSLAB-MVP`  
**Status:** Approved Baseline (Post-Discovery Sign-Off)  
**Source Baseline:** [PROJECT_BRIEF.md](file:///Users/selvamkeerthanan/Documents/dev/HC-CL/docs/01-discovery/PROJECT_BRIEF.md)  
**Scope:** Single-Lab Instance (MVP)  

---

## 1. Purpose & Requirement Conventions

This Product Requirements Document translates the approved MVP discovery baseline for **NexusLab** into formal, testable engineering requirements.

- **Functional Requirements (`FR-001` … `FR-036`):** Immutable identifiers specifying system behavior across the Public Research Showcase and Internal Operations Portal.
- **Non-Functional Requirements (`NFR-001` … `NFR-012`):** Immutable identifiers specifying accessibility, security, RBAC, concurrency, verification, and operational constraints.
- **Business Rules (`BR-01` … `BR-16`):** Deterministic state-transition, access-gating, and edge-case rules enforced by the system.
- **MoSCoW Priorities:** `P0 Must` (mandatory for MVP launch), `P1 Should` (high-value MVP completeness), `P2 Could` (desirable reporting/convenience if time permits).

---

## 2. Target User Personas

| Persona ID | Persona / Status | Representation | Primary Scope & Objectives |
| :--- | :--- | :--- | :--- |
| **`PER-01`** | **Principal Investigator (PI)** | Primary Role | Lab director holding sole authority over onboarding/offboarding, role assignments, public release sign-offs, full grant financials, policy configuration, and booking overrides. |
| **`PER-02`** | **Research Fellow / Senior Researcher** | Primary Role | Leads research workstreams, authors/reviews manuscripts and datasets, self-books certified Tier 1–3 instruments, approves eligible Undergrad Tier 2 requests, nominates Undergrads/Visiting Scholars, and views scoped project allowances. |
| **`PER-03`** | **Lab Manager** | Capability Flag *(assigned to a senior Fellow or coordinator)* | Manages operational readiness: places/clears equipment `Maintenance` lockouts, maintains safety/training certification records, and reviews/resolves routine Tier 2/3 booking requests without overriding PI-only approvals or financials. |
| **`PER-04`** | **Undergraduate Assistant** | Primary Role | Contributes to assigned projects, self-books Tier 1 equipment (with general safety cert), requests Tier 2 equipment (approval-gated), and views lab publication pipeline metadata—with zero financial access and restricted peer PII visibility. |
| **`PER-05`** | **Visiting Scholar** | Time-Bounded Fellow or Undergrad Account | Temporary external collaborator provisioned under `PER-02` or `PER-04` permissions with an explicit `expiration_date` enforcing automatic access revocation. |
| **`PER-06`** | **Alumni** | Read-Only / Archived Status | Departed, graduated, or expired members whose portal login and booking rights are revoked while historical public attributions (projects, publications, datasets) remain intact. |
| **`PER-07`** | **Public Visitor** | Unauthenticated | Prospective students, external collaborators, and reviewers browsing research thrusts, published papers, member directory, and open/controlled dataset catalogs. |

---

## 3. Business Rules (`BR-01` – `BR-16`)

### 3.1 Role Boundaries, Onboarding & Lifecycle

* **`BR-01` — Invite-Only Two-Tier Onboarding:** Public self-registration is disabled. Only `PER-01` (PI) may directly invite and activate accounts across any role. `PER-02` (Research Fellows) may submit nomination requests for `PER-04` (Undergraduate Assistants) or `PER-05` (Visiting Scholars), which enter a `Pending PI Approval` queue until explicitly approved or rejected by `PER-01`.
* **`BR-02` — Strict PI-Only Authority vs. Lab Manager Scope:** Actions restricted exclusively to `PER-01` are: (a) member onboarding approval, role changes, and manual offboarding; (b) public release approval for publications and datasets; (c) grant budget allocation, financial edits, and lab policy/role configuration; and (d) overriding locked/restricted bookings or incident sign-offs. `PER-03` (Lab Manager) is restricted to equipment `Maintenance` locks, safety/training certification management, and routine Tier 2/3 booking approvals/conflict resolution, and cannot override `PER-01` decisions or access `PER-01`-only financials.
* **`BR-03` — Visiting Scholar Automated Expiration & Horizon Guard:** Every `PER-05` account must specify an `expiration_date`. At `00:00` in the configured lab timezone on `expiration_date`, the system automatically revokes active login sessions and equipment booking rights, transitions the account to `Alumni` (`PER-06`), cancels future reservations beyond expiration, and notifies `PER-01`. Equipment reservations starting or ending past a member's `expiration_date` are blocked at creation time.
* **`BR-04` — Offboarding, Alumni Transition & Student/Alumni Opt-In:** When `PER-01` offboards an active member (or `BR-03` triggers), portal authentication is immediately revoked, future equipment bookings are automatically cancelled, and the public directory entry moves to the **Alumni** section preserving all historical project, publication, and dataset attributions. For `PER-04` and `PER-06`, public display defaults to minimal attribution (name, role/alumni status, linked outputs), while bio, photo, institutional email, and external links (ORCID/GitHub/website) are opt-in.

### 3.2 Data Privacy & Financial Isolation

* **`BR-05` — Tiered Grant Financial Visibility:** `PER-01` has full visibility across all grant awards, indirect/overhead costs, burn rates, line-item expenses, and salaries/stipends. `PER-02` is strictly scoped to assigned grants only, viewing exclusively Grant Name/ID, Grant End Date, and remaining project consumables/travel allowance—with all salaries, stipends, total awards, burn rates, and overhead hidden. `PER-04`, `PER-06`, `PER-07`, and non-author/unassigned `PER-02`/`PER-05` accounts have zero financial data visibility.
* **`BR-06` — PII & Safety Certification Isolation:** Personal contact details, student/staff IDs, and emergency contacts are accessible only to `PER-01`, `PER-03` *(for operational/safety contact needs)*, and the record owner. Safety and training certification records are accessible only to `PER-01`, `PER-03`, the owner, and automated booking validation checks. Neither PII nor certification records are ever exposed to general peers or `PER-07`.

### 3.3 Publication & Dataset Release Governance

* **`BR-07` — Publication State Machine:** Publication records follow the workflow: `Draft` $\leftrightarrow$ `Internal Review` $\rightarrow$ `Submitted` $\rightarrow$ `Accepted / Embargoed` $\rightarrow$ `Published (Public)`, with an `Archived / Rejected` branch (reversible by `PER-01` or `PER-02` co-authors back to `Draft`). Only records in `Published (Public)` are rendered on the public website.
* **`BR-08` — Publication Draft Gating & PI Sign-Off:** Manuscript draft files, pre-prints, and attachments are viewable and editable only by listed internal co-authors, assigned internal reviewers, and `PER-01`. Once a record enters `Internal Review` or later, basic bibliographic metadata (title, target venue, status, authors) is visible lab-wide to prevent duplicate work. Transition to `Published (Public)` strictly requires explicit `PER-01` approval.
* **`BR-09` — Publisher Embargo Enforcement:** A `Published (Public)` record may carry an `embargo_until` date. While `current_date < embargo_until`, the public page exposes bibliographic metadata, abstract, BibTeX citation, external DOI link, and an optional PI-approved open-access preprint link, while blocking full-text publisher PDF downloads. Once `current_date >= embargo_until`, the full-text PDF unlocks automatically.
* **`BR-10` — Dataset State Machine & Access Control:** Dataset records follow: `Private / Raw` $\rightarrow$ `Internal / Controlled` $\rightarrow$ `Embargoed` $\rightarrow$ `Public Open`.
  * `Private / Raw`: Accessible only to dataset authors, assigned project leads, and `PER-01`.
  * `Internal / Controlled`: File downloads require a documented access request/reason and `PER-01` approval; metadata is internal by default (or externally requestable if explicitly flagged by `PER-01`).
  * `Embargoed`: Metadata is publicly visible with a `"Request Access"` form; files remain gated until `embargo_until` or `PER-01` approval.
  * `Public Open`: Transition requires an explicit standard license (`CC BY 4.0`, `MIT`, `ODbL`, etc.) and `PER-01` sign-off; anonymous public downloads are permitted and logged (timestamp, dataset version, anonymized session/IP hash, plus optional non-blocking attribution/intent metadata).
* **`BR-11` — IRB & Export-Control Hard Gate:** Every dataset must declare compliance metadata flags (`Contains IRB/Human-Subjects Data`, `Export-Controlled`). If either flag is true, the system hard-blocks transition to `Public Open` unless `PER-01` completes and signs a mandatory clearance attestation record.

### 3.4 Equipment Booking, Check-In & Accountability

* **`BR-12` — Three-Tier Equipment Classification & Certification Gates:**
  * **Tier 1 (Low-Risk / Routine):** Self-booking enabled for all active members holding a valid, non-expired **General Lab Safety Certification**.
  * **Tier 2 (Moderate / Trained):** Requires an active, non-expired **Instrument-Specific Certification**. `PER-01` and `PER-02` self-book immediately; `PER-04` requires per-booking approval from `PER-01`, `PER-02`, or `PER-03` (and is blocked if the instrument is flagged `Restricted`).
  * **Tier 3 (High-Risk / Hazardous or High-Value):** Requires active **Instrument-Specific Certification** plus per-instrument configurable flags: `Requires Sign-Off` (default `true` for all non-PIs, requiring `PER-01` or `PER-03` approval) and `No Undergrad Access` (default `true`).
* **`BR-13` — Advance Cancellation Cutoffs:** Confirmed bookings may be cancelled freely prior to the instrument's cancellation cutoff—defaulting to **2 hours** before slot start for Tier 1 and **12 hours** before slot start for Tier 2–3 (configurable per instrument by `PER-01`/`PER-03`). Cancellations inside the cutoff window are flagged as late cancellations in the booking log.
* **`BR-14` — No-Scanner Check-In Window & No-Show Escalation:** Active bookings expose an in-portal web/mobile **"Check In"** action starting **15 minutes before** slot start. If the member does not check in within **30 minutes after** slot start, the system automatically flags a `No-Show` and releases the remaining slot duration for booking. Accumulating **3 `No-Show` flags within 30 rolling days** automatically downgrades the member to `Approval-Required` status across all equipment tiers until manually cleared by `PER-01` or `PER-03`, or after 30 consecutive clean days.
* **`BR-15` — PI Booking Override:** Only `PER-01` may override or bump an active reservation outside maintenance. Executing an override cancels/replaces the target slot, records an immutable audit entry, and dispatches immediate email and in-app notifications to the displaced user and `PER-03`.
* **`BR-16` — Maintenance Lockout Cascade:** Setting an instrument status to `Maintenance` (`PER-01` or `PER-03`) immediately blocks all new booking requests for that instrument and automatically cancels overlapping upcoming reservations, dispatching immediate email and in-app notifications to affected reservation holders.

---

## 4. Functional Requirements (`FR-001` – `FR-036`)

### 4.1 Public Research Showcase

| ID | Requirement Title & Specification | Priority | Target Personas | Rules |
| :--- | :--- | :--- | :--- | :--- |
| **`FR-001`** | **Public Research Thrusts & Projects Directory:** The public site shall display active research thrusts and individual project pages linked to associated active/alumni members, `Published (Public)` publications, and public/embargoed datasets. | `P0 Must` | `PER-07`, `PER-01`, `PER-02`, `PER-04`, `PER-05`, `PER-06` | `BR-04`, `BR-07`, `BR-10` |
| **`FR-002`** | **Public Member Directory (Active & Alumni):** The public site shall render distinct **Active Members** and **Alumni** directory sections, displaying name, role/title, bio/research focus, institutional email (if opted in), external links (ORCID/GitHub/website), and linked outputs subject to student/alumni opt-in defaults. | `P0 Must` | `PER-07`, `PER-01`, `PER-02`, `PER-04`, `PER-05`, `PER-06` | `BR-04`, `BR-06` |
| **`FR-003`** | **Public Publications Showcase & BibTeX Export:** The public site shall list all `Published (Public)` publications with search/filter by thrust, year, and author, rendering full bibliographic metadata, abstract, external DOI link, and one-click **BibTeX** copy/download. | `P0 Must` | `PER-07`, `PER-01`, `PER-02`, `PER-06` | `BR-07`, `BR-08` |
| **`FR-004`** | **Public Publication Embargo & Preprint Asset Gating:** For `Published (Public)` publications where `embargo_until > current_date`, the public page shall suppress the publisher PDF download control, display the embargo release date, and expose an approved open-access preprint link if configured, unlocking the PDF automatically once the embargo date is reached. | `P0 Must` | `PER-07`, `PER-01`, `PER-02` | `BR-09` |
| **`FR-005`** | **Public & Embargoed Dataset Catalog:** The public site shall list `Public Open`, `Embargoed`, and externally-requestable `Internal / Controlled` datasets, displaying title, description, version, license (`Public Open`), linked project/publication, and access state. | `P0 Must` | `PER-07`, `PER-01`, `PER-02` | `BR-10` |
| **`FR-006`** | **Controlled / Embargoed Dataset Access Request Form:** For `Embargoed` and externally-requestable `Internal / Controlled` datasets, the public catalog shall replace direct file downloads with a **"Request Access"** form capturing requester name, affiliation, email, and documented justification, routing submissions to `PER-01` for review. | `P0 Must` | `PER-07`, `PER-01` | `BR-10` |
| **`FR-007`** | **Public Open Dataset Download & Access Logging:** The system shall allow unauthenticated downloads of `Public Open` datasets after displaying the assigned license, recording an access log entry (timestamp, dataset version, anonymized session/IP hash, and optional non-blocking attribution/intent fields) on each download. | `P0 Must` | `PER-07`, `PER-01`, `PER-02` | `BR-10` |
| **`FR-008`** | **Institutional Email & Profile Opt-In Controls:** Active members and Alumni shall have self-service toggles controlling public display of their institutional email and (for `PER-04`/`PER-06`) optional bio, photo, and external links. | `P1 Should` | `PER-01`, `PER-02`, `PER-04`, `PER-05`, `PER-06` | `BR-04`, `BR-06` |

### 4.2 Authentication, Onboarding & Account Lifecycle

| ID | Requirement Title & Specification | Priority | Target Personas | Rules |
| :--- | :--- | :--- | :--- | :--- |
| **`FR-009`** | **Invite-Only Local Authentication:** The portal shall authenticate invited users via local email/password (enforcing strong password complexity) and/or single-use time-bounded magic login links, rejecting all uninvited registration attempts. | `P0 Must` | `PER-01`, `PER-02`, `PER-03`, `PER-04`, `PER-05` | `BR-01` |
| **`FR-010`** | **Two-Factor / Multi-Factor Authentication (2FA/MFA):** The system shall support TOTP/authenticator-based 2FA/MFA for all portal accounts and strictly block privileged actions/routes for `PER-01` and `PER-03` accounts until MFA is enrolled and verified. | `P0 Must` | `PER-01`, `PER-02`, `PER-03`, `PER-04`, `PER-05` | `BR-02` |
| **`FR-011`** | **PI Direct Member Provisioning & Role Management:** `PER-01` shall be able to create invitations for any primary role (`PER-01`, `PER-02`, `PER-04`), assign/revoke the `PER-03` Lab Manager capability flag, configure `PER-05` Visiting Scholar expiration dates, and modify existing member roles. | `P0 Must` | `PER-01` | `BR-01`, `BR-02`, `BR-03` |
| **`FR-012`** | **Two-Tier Sponsored Nomination Queue:** `PER-02` shall be able to submit member nomination forms for `PER-04` or `PER-05` candidates into a `Pending PI Approval` queue; `PER-01` shall be able to approve (triggering an invite) or reject nominations with an optional reason. | `P0 Must` | `PER-01`, `PER-02` | `BR-01`, `BR-02` |
| **`FR-013`** | **Visiting Scholar Automated Expiration Job:** The system shall evaluate `PER-05` `expiration_date` thresholds daily at `00:00` lab timezone, automatically revoking portal sessions, cancelling future bookings, transitioning the account to `PER-06` Alumni, and notifying `PER-01`. | `P0 Must` | `PER-01`, `PER-05`, `PER-06` | `BR-03`, `BR-04` |
| **`FR-014`** | **Manual Offboarding & Alumni Preservation:** `PER-01` shall be able to offboard any active member on demand, immediately revoking login tokens, cancelling future equipment reservations, archiving the account as `PER-06`, and moving their profile to the public Alumni directory while retaining all attributions. | `P0 Must` | `PER-01`, `PER-06` | `BR-02`, `BR-04` |
| **`FR-015`** | **Internal Profile & Scoped PII Management:** Authenticated members shall be able to view and update their own personal contact details and emergency contacts; `PER-01` and `PER-03` shall be able to view authorized operational PII and student/staff IDs while peers and `PER-07` are blocked. | `P0 Must` | `PER-01`, `PER-02`, `PER-03`, `PER-04`, `PER-05` | `BR-06` |

### 4.3 Internal Publication, Dataset & Project Governance

| ID | Requirement Title & Specification | Priority | Target Personas | Rules |
| :--- | :--- | :--- | :--- | :--- |
| **`FR-016`** | **Publication Record Authoring & BibTeX Import:** `PER-01`, `PER-02`, `PER-04`, and `PER-05` shall be able to create `Draft` publication records via structured forms or BibTeX file/text import, attaching internal manuscript PDFs, supplementary files, DOIs, and internal co-author lists. | `P0 Must` | `PER-01`, `PER-02`, `PER-04`, `PER-05` | `BR-07`, `BR-08` |
| **`FR-017`** | **Publication Draft Access Control & State Transitions:** The system shall enforce role- and authorship-scoped read/write access on `Draft` files and transition records through `Draft` $\leftrightarrow$ `Internal Review` $\rightarrow$ `Submitted` $\rightarrow$ `Accepted / Embargoed`, allowing `Archived / Rejected` transitions and blocking direct non-PI promotion to `Published (Public)`. | `P0 Must` | `PER-01`, `PER-02`, `PER-04`, `PER-05` | `BR-07`, `BR-08` |
| **`FR-018`** | **Lab-Wide Publication Pipeline Board:** Authenticated active members (`PER-01`, `PER-02`, `PER-04`, `PER-05`) shall have read access to an internal pipeline board displaying metadata only (title, target venue, status, authors) for publications in `Internal Review` or later without exposing gated draft files. | `P1 Should` | `PER-01`, `PER-02`, `PER-04`, `PER-05` | `BR-08` |
| **`FR-019`** | **PI Publication Sign-Off & Embargo Configuration:** `PER-02` co-authors shall be able to submit finalized publication metadata and PDFs to a PI review queue; `PER-01` shall have a one-click approval action to set `Published (Public)` status and configure `embargo_until` and optional open-access preprint links. | `P0 Must` | `PER-01`, `PER-02` | `BR-02`, `BR-08`, `BR-09` |
| **`FR-020`** | **Dataset Registration, Compliance Attestation & Licensing:** Active members (`PER-01`, `PER-02`, `PER-04`, `PER-05`) shall be able to register datasets in `Private / Raw` or `Internal / Controlled` states, upload dataset files to object storage, declare IRB/export-control flags, and select a standard open license prior to public release submission. | `P0 Must` | `PER-01`, `PER-02`, `PER-04`, `PER-05` | `BR-10`, `BR-11` |
| **`FR-021`** | **PI Dataset Release & Controlled Access Approval Workflow:** `PER-01` shall review and approve/reject transitions to `Embargoed` or `Public Open` (enforcing `BR-11` clearance attestation when flagged) and review incoming `"Request Access"` submissions to grant time-bounded or per-request download links for `Internal / Controlled` and `Embargoed` datasets. | `P0 Must` | `PER-01`, `PER-02` | `BR-02`, `BR-10`, `BR-11` |
| **`FR-022`** | **Research Thrust & Project Management:** `PER-01` and `PER-02` shall be able to create and update research thrusts and projects, assign participating lab members, and link related publications and datasets. | `P1 Should` | `PER-01`, `PER-02` | `BR-04` |

### 4.4 Equipment Booking, Safety & Accountability

| ID | Requirement Title & Specification | Priority | Target Personas | Rules |
| :--- | :--- | :--- | :--- | :--- |
| **`FR-023`** | **Equipment Registry & Policy Configuration:** `PER-01` and `PER-03` shall be able to register lab instruments, assign Risk Tiers (`Tier 1`, `Tier 2`, `Tier 3`), set `Restricted` / `No Undergrad Access` and `Requires Sign-Off` flags, configure cancellation cutoff windows, and toggle operational status (`Available`, `Maintenance`). | `P0 Must` | `PER-01`, `PER-03` | `BR-12`, `BR-13`, `BR-16` |
| **`FR-024`** | **Safety & Instrument Certification Tracking:** `PER-01` and `PER-03` shall be able to issue, renew, set expiration dates for, and revoke General Lab Safety Certifications and Instrument-Specific Certifications for active members; members shall view their own certification status and expiry dates. | `P0 Must` | `PER-01`, `PER-03`, `PER-02`, `PER-04`, `PER-05` | `BR-06`, `BR-12` |
| **`FR-025`** | **Tiered Equipment Reservation & Gate Enforcement:** Active members (`PER-01`, `PER-02`, `PER-04`, `PER-05`) shall view an equipment availability calendar and submit booking requests; the system shall validate non-expired certifications, `No Undergrad Access` blocks, `Maintenance` locks, `expiration_date` bounds (`PER-05`), and no-show downgrade status before creating confirmed or pending bookings. | `P0 Must` | `PER-01`, `PER-02`, `PER-04`, `PER-05` | `BR-03`, `BR-12`, `BR-14` |
| **`FR-026`** | **Equipment Booking Approval Queue & Penalty Reset:** `PER-01`, `PER-02` *(for `PER-04` Tier 2 requests)*, and `PER-03` shall review pending Tier 2/3 and `Approval-Required` booking requests, approve or decline them with reason, and (`PER-01`/`PER-03` only) manually reset a member's no-show `Approval-Required` downgrade. | `P0 Must` | `PER-01`, `PER-02`, `PER-03`, `PER-04` | `BR-02`, `BR-12`, `BR-14` |
| **`FR-027`** | **Advance Cancellation Handling:** Members shall be able to cancel their upcoming reservations; cancellations before the configured cutoff release the slot cleanly, while cancellations inside the cutoff window release the slot and record a late-cancellation flag. | `P0 Must` | `PER-01`, `PER-02`, `PER-04`, `PER-05` | `BR-13` |
| **`FR-028`** | **Web/Mobile Self Check-In & Automated No-Show Job:** Members shall check in to active reservations via an in-portal **"Check In"** button from `-15 min` to `+30 min` around slot start; a scheduled background job shall automatically flag `No-Show` and release remaining slot time at `+30 min` for unchecked bookings, triggering the 3-in-30-days downgrade rule. | `P0 Must` | `PER-01`, `PER-02`, `PER-04`, `PER-05` | `BR-14` |
| **`FR-029`** | **PI Booking Override Workflow:** `PER-01` shall be able to override any existing confirmed or pending reservation, replacing or cancelling the displaced slot and automatically dispatching email and in-app notifications to the displaced user and `PER-03`. | `P0 Must` | `PER-01`, `PER-03` | `BR-02`, `BR-15` |
| **`FR-030`** | **Maintenance Lockout & Overlapping Reservation Alerts:** Placing an instrument into `Maintenance` (`PER-01` or `PER-03`) shall immediately reject new bookings, automatically cancel overlapping upcoming reservations, and notify all affected reservation holders via email and in-app alerts. | `P0 Must` | `PER-01`, `PER-03`, `PER-02`, `PER-04`, `PER-05` | `BR-02`, `BR-16` |
| **`FR-031`** | **Read-Only `.ics` Calendar Feed & Export:** Authenticated active members shall be able to download `.ics` files for individual bookings or subscribe to a read-only personal `.ics` calendar feed of their confirmed reservations. | `P1 Should` | `PER-01`, `PER-02`, `PER-04`, `PER-05` | `BR-12` |

### 4.5 Scoped Grant Financials, Audit Trail & Notifications

| ID | Requirement Title & Specification | Priority | Target Personas | Rules |
| :--- | :--- | :--- | :--- | :--- |
| **`FR-032`** | **PI Grant & Financial Management:** `PER-01` shall be able to create and manage grant records, assign `PER-02` leads to grants/workstreams, track total award amounts, indirect costs, burn rates, line-item expenses, salaries/stipends, and consumables/travel allowances. | `P0 Must` | `PER-01` | `BR-02`, `BR-05` |
| **`FR-033`** | **Scoped Research Fellow Grant Allowance View:** `PER-02` shall view a read-only dashboard scoped exclusively to their assigned grants, showing Grant Name/ID, Grant End Date, and remaining consumables/travel allowance while completely excluding salaries, stipends, total awards, burn rates, and overhead. | `P0 Must` | `PER-01`, `PER-02` | `BR-05` |
| **`FR-034`** | **Immutable Governance Audit Log Viewer:** `PER-01` shall be able to filter and inspect immutable audit logs covering role/flag changes, onboarding/offboarding, PII/controlled-dataset access, publication/dataset approvals, and booking overrides (`PER-03` scoped to equipment/certification operational logs only). | `P0 Must` | `PER-01`, `PER-03` | `BR-02`, `BR-06` |
| **`FR-035`** | **Governance Event Notification Dispatcher:** The system shall send automated in-app and email notifications for invite/nomination decisions, Visiting Scholar expiration warnings/revocations, booking approvals/rejections, PI booking overrides, maintenance lockouts, and controlled dataset access requests. | `P1 Should` | `PER-01`, `PER-02`, `PER-03`, `PER-04`, `PER-05` | `BR-03`, `BR-15`, `BR-16` |
| **`FR-036`** | **Dataset Grant-Reporting Metrics Summary:** `PER-01` and `PER-02` dataset owners shall be able to view and export aggregated download counts and optional non-blocking attribution/intent summaries per dataset version for grant reporting. | `P2 Could` | `PER-01`, `PER-02` | `BR-10` |

---

## 5. Non-Functional Requirements (`NFR-001` – `NFR-012`)

| ID | Category & Requirement Specification | Priority | Target Personas |
| :--- | :--- | :--- | :--- |
| **`NFR-001`** | **WCAG 2.1 Level AA Accessibility:** All public website pages and internal portal interfaces (including booking calendars, data tables, modals, and forms) shall conform to **WCAG 2.1 Level AA**, supporting full keyboard navigation, visible focus indicators, semantic HTML landmarks, programmatic form labels/error associations, minimum 4.5:1 text contrast (3:1 for large text/UI components), and ARIA live-region announcements for dynamic updates. | `P0 Must` | `PER-01`–`PER-07` |
| **`NFR-002`** | **Server-Side & Database-Level Role-Based Access Control (RBAC):** All authorization checks (`BR-01`–`BR-16`) must be enforced both at the server API/action layer and at the database layer (row-level security / query-scoped projection enforcement) so that unauthorized queries or direct API calls cannot leak grant financials, PII, certifications, draft manuscripts, or private/controlled datasets. | `P0 Must` | `PER-01`–`PER-07` |
| **`NFR-003`** | **Concurrency & Race-Condition Integrity:** Equipment reservation creation, modification, check-in, no-show auto-release, maintenance lockout cancellation, and PI override operations must execute inside atomic database transactions with concurrency controls (e.g., exclusion constraints / pessimistic or optimistic locking) guaranteeing zero double-booked overlapping slots and deterministic state transitions under concurrent requests. | `P0 Must` | `PER-01`–`PER-05` |
| **`NFR-004`** | **Strict TypeScript Compilation & Automated CI Verification:** The repository shall enforce zero-error `strict` TypeScript compilation across all application and shared modules, backed by an automated Continuous Integration (CI) pipeline running type-checking, linting, and automated unit/integration test suites covering RBAC boundaries, workflow state machines, and booking concurrency prior to merge/deployment. | `P0 Must` | `PER-01`–`PER-07` |
| **`NFR-005`** | **Authentication Hardening & Mandatory Privileged MFA:** Local passwords must enforce strong complexity and salted slow-hashing; magic links must be single-use and short-lived; 2FA/MFA must be cryptographically verified and strictly enforced before `PER-01` or `PER-03` users can execute privileged routes. | `P0 Must` | `PER-01`–`PER-05` |
| **`NFR-006`** | **Encryption in Transit & at Rest:** All external and internal network traffic shall require HTTPS/TLS 1.2+, and all primary database storage, backups, and object-storage buckets shall enforce encryption at rest. | `P0 Must` | `PER-01`–`PER-07` |
| **`NFR-007`** | **Upload Size Bounds, Malware Scanning & Checksums:** File ingestion shall enforce hard limits of **50 MB** per manuscript/supplementary PDF, **5 GB** per individual dataset file, and **25 GB** per dataset bundle; all uploaded files must pass malware scanning before becoming downloadable and store cryptographic integrity checksums. | `P0 Must` | `PER-01`–`PER-05` |
| **`NFR-008`** | **Immutable Audit Trail Integrity:** Audit log records (actor ID, role/flag snapshot, action type, target entity, timestamp, metadata delta) shall be append-only with no update or delete capability exposed to any application role, including `PER-01`. | `P0 Must` | `PER-01`, `PER-03` |
| **`NFR-009`** | **Object Storage Decoupling:** Manuscript PDFs and dataset binaries shall reside in dedicated object storage accessed via scoped, short-lived signed transfer mechanisms rather than storing large binary payloads inside the primary relational database. | `P0 Must` | `PER-01`–`PER-07` |
| **`NFR-010`** | **Hosting Portability, Data Residency & Backups:** The system architecture shall support deployment to either managed cloud hosting (with configurable data-residency region and automated daily point-in-time/snapshot backups) or university on-premise infrastructure without application code rewrites. | `P1 Should` | `PER-01` |
| **`NFR-011`** | **Rate Limiting & Abuse Protection:** Authentication endpoints, magic-link requests, public dataset access-request forms, and public download endpoints shall enforce configurable rate limiting to mitigate brute-force and automated scraping abuse. | `P0 Must` | `PER-01`–`PER-07` |
| **`NFR-012`** | **Deterministic Timezone & Expiration Evaluation:** All timestamps shall be persisted in UTC and evaluated deterministically against the configured lab timezone for equipment booking slots, cancellation cutoffs, check-in/no-show windows, `PER-05` account expirations, and `embargo_until` PDF unlocks. | `P0 Must` | `PER-01`–`PER-07` |

---

## 6. Explicit Out-of-Scope Boundaries (MVP)

Consistent with [PROJECT_BRIEF.md](file:///Users/selvamkeerthanan/Documents/dev/HC-CL/docs/01-discovery/PROJECT_BRIEF.md), the following capabilities are **excluded** from MVP scope:

1. **External Integrations Excluded:** University SSO/SAML authentication; two-way Google Calendar or Outlook sync; automated syncing with ORCID, Crossref, PubMed, or Google Scholar; automated DOI minting (DataCite/Zenodo); institutional finance, grant accounting, or procurement ERP connectors.
2. **Functional Modules Excluded:** Electronic Lab Notebooks (ELNs) or protocol version control; chemical/reagent stock and hazard tracking; equipment usage billing, chargebacks, or payment processing; multi-lab/multi-department tenancy; real-time collaborative manuscript editing inside the portal.

---

## 7. Persona-to-Requirement Traceability Summary

| Persona ID | Functional Requirements | Key Non-Functional Requirements |
| :--- | :--- | :--- |
| **`PER-01` (PI)** | `FR-001`–`FR-036` (full governance & approvals) | `NFR-001`–`NFR-012` (mandatory MFA via `NFR-005`) |
| **`PER-02` (Fellow)** | `FR-001`–`FR-004`, `FR-007`–`FR-010`, `FR-012`, `FR-015`–`FR-022`, `FR-024`–`FR-028`, `FR-030`–`FR-031`, `FR-033`, `FR-035`–`FR-036` | `NFR-001`–`NFR-007`, `NFR-009`, `NFR-011`–`NFR-012` |
| **`PER-03` (Lab Manager)** | `FR-009`–`FR-010`, `FR-015`, `FR-023`–`FR-024`, `FR-026`, `FR-029`–`FR-030`, `FR-034`–`FR-035` | `NFR-001`–`NFR-006`, `NFR-008`, `NFR-011`–`NFR-012` (mandatory MFA via `NFR-005`) |
| **`PER-04` (Undergrad)** | `FR-001`–`FR-002`, `FR-008`–`FR-010`, `FR-015`–`FR-018`, `FR-020`, `FR-024`–`FR-028`, `FR-030`–`FR-031`, `FR-035` | `NFR-001`–`NFR-007`, `NFR-009`, `NFR-011`–`NFR-012` |
| **`PER-05` (Visiting Scholar)** | `FR-001`–`FR-002`, `FR-008`–`FR-010`, `FR-013`, `FR-015`–`FR-018`, `FR-020`, `FR-024`–`FR-025`, `FR-027`–`FR-028`, `FR-030`–`FR-031`, `FR-035` | `NFR-001`–`NFR-007`, `NFR-009`, `NFR-011`–`NFR-012` |
| **`PER-06` (Alumni)** | `FR-001`–`FR-003`, `FR-008`, `FR-013`–`FR-014` | `NFR-001`–`NFR-002`, `NFR-006` |
| **`PER-07` (Public Visitor)** | `FR-001`–`FR-007` | `NFR-001`–`NFR-002`, `NFR-006`, `NFR-009`, `NFR-011`–`NFR-012` |
