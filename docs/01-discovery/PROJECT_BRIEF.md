# NexusLab — Project Brief (MVP Discovery & Scope Baseline)

**Document Status:** Approved MVP Baseline  
**Phase:** 01 — Discovery & Systems Architecture  
**Scope:** Single-Lab Instance (MVP)  

---

## 1. Problem Statement

University research laboratories frequently operate across fragmented, ad-hoc tools—static websites that fall out of date, shared spreadsheets for equipment scheduling, scattered drives for manuscripts and datasets, and informal email threads for onboarding and approvals. This fragmentation creates three recurring operational risks:

1. **Public Showcase Lag:** Approved publications, active projects, alumni transitions, and open datasets are not cleanly promoted from internal lab work to the public web presence.
2. **Governance & Safety Gaps:** High-value or hazardous instruments lack enforceable certification gates, fair cancellation/no-show controls, and auditable override or maintenance lockout workflows.
3. **Data Exposure Risk:** Sensitive grant financials, student/staff PII, safety certifications, and pre-publication manuscripts or controlled datasets often lack strict role-based boundaries.

**NexusLab** addresses these gaps by unifying a **Public Research Showcase** and an **Internal Operations Portal** under clean, enforceable role governance without over-engineering v1.

---

## 2. Target User Personas

| Persona / Status | Model Representation | Core Responsibilities & Goals |
| :--- | :--- | :--- |
| **Principal Investigator (PI)** | Primary Role | Lab director holding sole authority over member onboarding/offboarding, role assignments, public release approvals, grant budgets, policy configuration, and locked/restricted booking overrides. |
| **Research Fellow / Senior Researcher** | Primary Role | Leads research workstreams, manages manuscripts and datasets, self-books certified Tier 1–3 instruments, and monitors scoped budgets or consumables allowances assigned to their workstreams. |
| **Lab Manager** | Capability Flag *(typically on a senior Fellow or coordinator)* | Manages operational readiness: places/clears equipment `Maintenance` locks, maintains safety/training certification records, and resolves routine booking conflicts without overriding PI-only approvals or financials. |
| **Undergraduate Assistant** | Primary Role | Contributes to active lab projects, books routine Tier 1 equipment (and higher tiers where certified/approved), and views approved internal metadata—with zero financial access and restricted peer PII visibility. |
| **Visiting Scholar** | Time-Bounded Fellow or Undergrad Account | Temporary external collaborator provisioned under an existing Fellow or Undergraduate Assistant role with an **explicit account expiration date**. |
| **Alumni** | Read-Only / Archived Status | Departed or graduated members whose active operational and booking access is archived/revoked while preserving historical attributions across public projects, publications, and datasets. |
| **Public Visitor** | Unauthenticated | Prospective students, collaborators, sponsors, and external researchers browsing research thrusts, published papers, member profiles, and open/controlled dataset catalogs. |

---

## 3. Core Value Proposition

- **Unified Public & Internal Lifecycle:** Connects internal manuscript, dataset, and member records directly to the public showcase through explicit PI sign-off gates, eliminating manual double-entry.
- **Pragmatic Least-Privilege Governance:** Enforces clear boundaries across three primary roles, an operational Lab Manager flag, time-bounded Visiting Scholar accounts, and Alumni archiving.
- **Safety-Gated Hardware Accountability:** Ties Tier 1–3 equipment bookings to non-expired certifications, advance cancellation rules, no-scanner web/mobile check-ins, no-show tracking, and instant maintenance lockouts.
- **Privacy & Compliance by Design:** Isolates grant financials, PII, safety records, embargoed PDFs, and controlled datasets behind strict visibility rules and immutable audit logs.

---

## 4. MVP In-Scope Capabilities

### 4.1 Role Boundaries & Permission Tiers
- **Three Primary Roles + Operational Modifiers:**
  - Primary roles: **Principal Investigator (PI)**, **Research Fellow / Senior Researcher**, **Undergraduate Assistant**.
  - Capability flag: **Lab Manager** (assignable to a senior Fellow or coordinator).
  - Lifecycle/temporal states: **Alumni (Read-Only / Archived)** and time-bounded **Visiting Scholar** accounts (Fellow or Undergrad role with explicit expiration date).
- **Strict PI-Only Actions:**
  - Member onboarding approval, role changes, and offboarding/deactivation.
  - Public release approval for publications and open/controlled datasets.
  - Grant budget allocation, financial record edits, and policy/role configuration.
  - Override of locked/restricted equipment bookings and incident/safety sign-offs.
- **Lab Manager Flag Scope:**
  - Place/clear equipment maintenance locks, manage safety/training certification records, and view/resolve routine booking conflicts.
  - Cannot override PI-only approvals or access/edit PI-only financials.

### 4.2 Public vs. Private Data Visibility
- **Grant Financials:**
  - **PI:** Full visibility across grants, budgets, burn rates, and expense lines.
  - **Research Fellow:** Scoped view of project-linked budgets or consumables allowances assigned to their workstreams.
  - **Undergraduate Assistant, Alumni, & Public Site:** Zero financial data access.
- **Personal / Student PII & Safety Certifications:**
  - **PII (personal contact details, student/staff IDs, emergency contacts):** Visible only to the **PI**, **Lab Manager** *(operational contact/safety info as needed)*, and the individual owner; hidden from general lab peers and public visitors.
  - **Safety & Training Certifications:** Visible to **PI**, **Lab Manager**, and the member *(plus automated booking gate checks)*; hidden from peers and public visitors.
- **Member Profiles:**
  - **Public Directory:** Name, role/title, bio/research focus, and links to approved public outputs/ORCID *(opt-in for students/alumni)*.
  - **Internal Profile:** Lab contact details, active project assignments, certification status, and availability/booking history.

### 4.3 Public Website Showcase & Release Governance
- **Research Thrusts & Projects:** Public showcase linking lab research areas to active/alumni members, publications, and datasets.
- **Publication Workflow & Embargo Rules:**
  - States: `Draft` → `Internal Review` → `Accepted / Embargoed` → `Published (Public)`.
  - **Drafts & Pre-Prints:** Restricted to co-authors, the **PI**, and explicitly assigned reviewers. Metadata may be visible lab-wide once in `Internal Review` to prevent duplicate work; raw manuscript files stay gated until approval.
  - **Publisher Embargo:** Explicit `embargo_until` date blocks public PDF download until that date passes, while allowing public bibliographic metadata, abstract, BibTeX export, and external DOI links if approved.
- **Dataset Workflow & Access Control:**
  - States: `Private / Raw` → `Internal / Controlled` → `Embargoed` → `Public Open`.
  - **Controlled Datasets:** Require a documented access request/reason and **PI** approval before granting access.
  - **Public Open Datasets:** Require explicit **license selection** (e.g., `CC BY 4.0`, `MIT`, `ODbL`), **PI sign-off**, and **download/access logging** (timestamp, user/requester identity or anonymous session metadata, dataset version).

### 4.4 Equipment Booking & Accountability
- **Three-Tier Equipment Classification & Certification Gates:**
  - **Tier 1 (Low-risk / Routine):** Standard booking for active lab members.
  - **Tier 2 (Moderate / Trained):** Requires an active, non-expired safety/instrument certification.
  - **Tier 3 (High-risk / Hazardous or High-value):** Requires active certification and can require **PI** or **Lab Manager** sign-off.
- **Cancellation, Check-In & No-Show Accountability:**
  - Minimum advance cancellation window (e.g., 12–24 hours prior to start for high-demand / Tier 2–3 instruments) to ensure fair slot release.
  - **No-Scanner MVP Check-In:** Web/mobile **"Check In"** button available within a short window around slot start (e.g., -15 to +15 minutes), paired with a no-show grace period (e.g., 15–30 minutes) after which the system logs a no-show and optionally releases the remaining slot.
- **Overrides & Maintenance Lockouts:**
  - **PI Override:** PIs may override bookings when needed, triggering automatic notifications to the displaced user and Lab Manager.
  - **Maintenance Lockout:** Setting an instrument to `Maintenance` immediately blocks new bookings and alerts holders of overlapping upcoming reservations so they can reschedule.
- **Calendar Consumption:** Read-only `.ics` calendar feeds/downloads for personal calendars.

---

## 5. Explicit Out-of-Scope Boundaries

### 5.1 Excluded External Integrations (MVP)
- University SSO / SAML authentication.
- Two-way external calendar sync (Google Calendar / Outlook).
- Automated ingestion/syncing with ORCID, Crossref, PubMed, or Google Scholar.
- Automated DOI minting (e.g., DataCite / Zenodo APIs).
- Institutional finance, grant accounting, or procurement ERP connectors.

### 5.2 Excluded Functional Modules (MVP)
- Electronic Lab Notebooks (ELNs) or experimental protocol version control.
- Chemical/reagent stock inventory and hazard tracking.
- Internal equipment chargeback, billing ledgers, or payment processing.
- Multi-lab or multi-department tenancy *(MVP is scoped to a single lab instance)*.
- Real-time collaborative manuscript or document editing inside the portal.

---

## 6. Technical & Operational Constraints

### 6.1 Regulatory, Privacy & Auditability
- **Least-Privilege Enforcement:** All role, flag, and visibility boundaries must be enforced server-side across every data view and API operation.
- **Immutable Audit Logs:** Record sensitive operations including role changes, permission updates, PII and controlled-dataset access, publication/dataset approvals, and booking overrides.
- **Compliance Attestation:** Flag datasets requiring **IRB/ethics** or **export-control** review via a mandatory metadata attestation prior to release rather than building complex multi-stage institutional compliance workflows in v1.

### 6.2 Security & Authentication
- **Authentication & MFA:** Support local email/password (enforcing a strong password policy) and/or **magic links**, paired with **2FA/MFA** (specifically required/enforced for **PI** and **Lab Manager** accounts).
- **Transport, Storage & Upload Controls:** Enforce HTTPS/TLS everywhere, encryption at rest, rate limiting, malware scanning on uploaded manuscript PDFs and dataset files, and explicit per-file and per-dataset upload size limits.

### 6.3 Hosting & Storage Architecture
- **Deployment Flexibility:** Support either **managed cloud hosting** (with explicit region/data-residency selection and automated backups for rapid iteration and low ops overhead) or **university on-premise / institutional infrastructure** where local policy mandates it.
- **Blob / Dataset Separation:** Store raw large datasets in dedicated **object storage** referenced by database metadata and integrity checksums rather than storing large binary payloads in the primary relational database.
