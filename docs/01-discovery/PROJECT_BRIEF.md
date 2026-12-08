# NexusLab — Project Brief & Requirements Synthesis

**Document Status:** Phase 1 Discovery Complete  
**Role:** Senior Requirements Analyst  
**Scope:** Functional Requirements, Governance Workflows, Privacy Boundaries, and Phase 1 Scope Cuts  

---

## 1. Executive Summary

**NexusLab** is a dual-surface web platform for a research institution consisting of:
1. **Public Institutional Showcase:** Presents the lab's research thrusts and projects, scholarly publications (with BibTeX, DOI, and conditionally gated PDFs), active and alumni member directory, and curated open datasets.
2. **Authenticated Internal Lab Portal:** Supports day-to-day lab operations across three core role tiers—**Principal Investigator (PI)**, **Senior Researcher / PhD Fellow**, and **Undergraduate Assistant**—enforcing strict approval workflows, publication IP protection, safety-gated equipment scheduling, and compliance-driven data privacy boundaries.

---

## 2. User Roles, Attributes & Lifecycle States

### 2.1 Core Roles
| Role | Primary Responsibilities & Authority |
| :--- | :--- |
| **Principal Investigator (PI)** | Full administrative, governance, financial, and compliance authority. Initiates member onboarding, approves restricted equipment, holds final publication sign-off, and has exclusive access to member PII, stipends, and full grant financials. |
| **Senior Researcher / PhD Fellow** | Leads research execution and content stewardship. Can directly publish updates to research thrusts, projects, and open datasets; reviews Undergraduate Assistant drafts; approves restricted equipment bookings (see §8 regarding Senior Researcher vs. PhD Fellow distinction); and may receive project-level delegation as Co-PI or Publication Approver. |
| **Undergraduate Assistant** | Supports research and lab operations. Can self-book standard equipment once safety-certified and author content/dataset drafts for review, but cannot directly publish to the public site or access restricted operational/financial records. |
| **Public Visitor (Unauthenticated)** | Read-only access to published research thrusts/projects, public member and alumni directory profiles, public open-dataset metadata/links, and permitted publication metadata/PDFs. No account registration allowed. |

### 2.2 Role Attributes & Contextual Delegations
- **`Safety Trained` Flag (Profile Attribute):** Boolean/verified compliance marker required on any authenticated member's profile before they can book **any** lab equipment.
- **`Co-PI` Designation (Grant-Scoped):** Explicit assignment granting a Senior Researcher visibility into detailed budgets, remaining balances, and burn rates for that specific grant.
- **`Delegated Publication Approver` (Project-Scoped):** Explicit PI delegation granting a Senior Researcher final authority to promote a publication on a specific project to `Published`.
- **`Alumni` Status (Lifecycle State):** Post-offboarding public directory state preserving historical paper and project attributions after internal portal access is revoked.

---

## 3. Core Functional Capabilities

### 3.1 Public Website
- **Research Thrusts & Projects:** Public overview of lab focus areas, active/completed projects, associated members, and non-financial funding attribution (funding agency name, grant title, grant/award number).
- **Publications Directory:** Searchable/filterable catalog displaying bibliographic details, author attributions, BibTeX export, DOI links, and full-text PDF downloads (subject to visibility and embargo rules in §5).
- **Member & Alumni Directory:** Public profiles for active members and former members (`Alumni` state), maintaining historical links to projects and publications without exposing private contact or compliance data.
- **Open Datasets Catalog:** Structured dataset records containing descriptions, licenses, versions, and external repository links (e.g., Zenodo, GitHub, Hugging Face)—without internal hosting of raw dataset files.

### 3.2 Internal Lab Portal
- **Member Onboarding & Offboarding Management:** PI-initiated invitations restricted to university email addresses, role assignment, safety certification tracking, and structured offboarding.
- **Equipment Scheduling & Safety Gating:** Risk-tiered equipment catalog, availability calendar, booking conflict prevention, approval queue for restricted instruments, and auditable usage logs.
- **Content & Dataset Stewardship:** Authoring and draft-review workflow for Research Thrusts, Projects, and Open Datasets.
- **Publication Pipeline:** Multi-state manuscript tracking (`Internal Draft`, `Under Review`, `Embargoed`, `Published`) with co-author isolation and decoupled metadata/PDF visibility.
- **Grant Metadata & Budget Tracking:** High-level grant tracking for public attribution plus restricted internal budget, balance, and burn-rate visibility.
- **Internal Operations & Safety Auditing:** Internal meeting notes repository and safety/equipment audit logs restricted by role.

---

## 4. Role Permissions & Approval Workflows

### 4.1 Equipment Bookings (Two-Tier Risk Model)
Booking eligibility is governed first by a **profile prerequisite** and second by **equipment risk tier**, rather than user role alone:

1. **Universal Prerequisite:** Every authenticated member (PI, Senior Researcher, PhD Fellow, Undergraduate Assistant) must have a verified **`Safety Trained`** flag on their profile to submit or auto-confirm any booking.
2. **Tier 1 — Standard Equipment:**
   - **Rule:** Auto-booked immediately upon submission by any authenticated member with a verified `Safety Trained` flag. No manual approval required.
3. **Tier 2 — Restricted / High-Risk Instruments:**
   - **Rule:** Always requires manual approval before confirmation, regardless of the requester's role (assuming requester is `Safety Trained`).
   - **Approvers:** Senior Researcher or PI.

### 4.2 Member Onboarding & Offboarding Workflow
- **Onboarding (Invite-Only):**
  - Only the **PI** can initiate invitations.
  - Invitations must target an official **university email address** to prevent unauthorized access.
  - Self-registration / public sign-up is disabled.
- **Offboarding / Graduation:**
  - When a member departs or graduates, the system must execute the following transition atomically/reliably:
    1. **Revoke Login Credentials:** Immediately terminate internal portal access.
    2. **Cancel Future Bookings:** Automatically cancel all upcoming equipment reservations while **preserving all historical usage logs** for auditing.
    3. **Transition Public Profile to `Alumni`:** Do **not** delete the member record; retain their public profile in `Alumni` status so historical publication and project attributions remain intact.

### 4.3 Content & Dataset Stewardship Workflow
| Action | Undergraduate Assistant | Senior Researcher / PhD Fellow | Principal Investigator (PI) |
| :--- | :--- | :--- | :--- |
| Create Draft (Thrust, Project, Open Dataset) | Yes | Yes | Yes |
| Publish / Update Directly to Public Site | No (Drafts only) | Yes | Yes |
| Review & Approve Undergraduate Drafts | No | Yes | Yes |

---

## 5. Public vs. Draft Publication Visibility Rules

### 5.1 Four-State Publication Lifecycle
1. **`Internal Draft`**
   - **Visibility:** Strictly restricted internally to the paper's **listed co-authors** and the **PI**. Hidden from all other internal lab members and the public.
2. **`Under Review`**
   - **Visibility:** Strictly restricted internally to the paper's **listed co-authors** and the **PI** to protect unpublished intellectual property and prevent premature leaks. Hidden from other lab members and the public.
3. **`Embargoed`**
   - **Visibility:** Can be surfaced publicly with **citation metadata only** (title, abstract, authors, BibTeX, DOI link) while the **downloadable PDF remains hidden/gated** until the embargo expires.
4. **`Published`**
   - **Visibility:** Live on the public site. Metadata is public; PDF availability remains independently controllable (e.g., for paywalled journal articles where publisher copyright restricts PDF hosting).

### 5.2 Promotion Authority & Metadata/PDF Decoupling
- **Publication Promotion Authority:** Only the **PI**—or a **Senior Researcher explicitly delegated** on that specific project—can promote a publication to `Published`.
- **Decoupled Visibility Controls:** Citation metadata (`title`, `abstract`, `authors`, `BibTeX`, `DOI link`) and full-text `PDF` availability must be managed as independent visibility settings so public bibliographic entries can coexist with gated or embargoed PDFs.

---

## 6. Data Privacy & Compliance Boundaries

### 6.1 Data Classification & Access Matrix
| Data Category | Public Site | Undergraduate Assistant | PhD Fellow | Senior Researcher | Co-PI / Delegated (Scoped) | PI |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Grant Sponsor, Title & Award Number** | Visible | Visible | Visible | Visible | Visible | Visible |
| **Grant Budgets, Balances & Burn Rates** | Hidden | Hidden | Hidden | Hidden | Visible (assigned grant only) | Visible |
| **Member Public Profile & Alumni Bio** | Visible | Visible | Visible | Visible | Visible | Visible |
| **Member PII (Personal Email, Phone)** | Hidden | Hidden (self only*) | Hidden (self only*) | Hidden (self only*) | Hidden (self only*) | Visible (FERPA/compliance) |
| **Member Stipends & Funding Sources** | Hidden | Hidden | Hidden | Hidden | Hidden | Visible (FERPA/compliance) |
| **Safety Training / Compliance Records** | Hidden | Hidden | See §8 | Visible (lab safety audit) | Visible (lab safety audit) | Visible |
| **Detailed Equipment Usage Logs** | Hidden | Hidden | See §8 | Visible (lab safety audit) | Visible (lab safety audit) | Visible |
| **Internal Meeting Notes** | Hidden | Visible (internal) | Visible (internal) | Visible (internal) | Visible (internal) | Visible (internal) |

*\*Self-view of own contact details is assumed for profile maintenance; cross-member PII and stipend visibility is strictly restricted to the PI.*

### 6.2 Key Compliance Rules
- **No Public Financials:** Dollar amounts, budget breakdowns, burn rates, and stipend figures must never appear on any public endpoint or page.
- **FERPA / Privacy Isolation:** Personal contact information (non-work email, phone) and stipend/funding source records are strictly PI-only internally.
- **Co-Author IP Isolation:** Unpublished manuscripts (`Internal Draft`, `Under Review`) must not leak to non-author lab members.

---

## 7. Explicit Phase 1 Non-Goals (Out of Scope)

To keep Phase 1 focused on core workflow governance and public portfolio presentation, the following capabilities are **explicitly excluded**:

1. **No Internal Hosting of Large Datasets:** NexusLab will store dataset metadata, descriptions, and external repository links (e.g., Zenodo, GitHub, Hugging Face) only—no large binary/dataset file storage or streaming.
2. **No Financial or Accounting Integrations:** Only high-level grant metadata and manual/internal budget tracking are included; purchase orders, expense reimbursements, and ERP/accounting system integrations are out of scope.
3. **No External Guest Accounts or Public Sign-Ups:** Authentication is strictly limited to PI-invited internal lab members with university emails.
4. **No IoT or Hardware Integrations:** Equipment booking operates purely as a scheduling and approval system, with no physical smart-lock, badge-reader, or live instrument telemetry integrations.
5. **No Automated Third-Party API Syncing:** Publications, citations, and member profiles are managed manually in Phase 1; automated polling or scraping from ORCID, Google Scholar, or Crossref is out of scope.

---

## 8. Items to Confirm Before Functional Design

The following minor boundary details surfaced during synthesis should be confirmed prior to detailed specification:
1. **PhD Fellow vs. Senior Researcher Parity:** In Content Stewardship, PhD Fellows and Senior Researchers share publishing and review authority; however, Restricted Equipment approval and Safety Audit log/certification access explicitly named "Senior Researcher" and "PI". Confirm whether **PhD Fellows** should also have Restricted Equipment approval and safety-audit read permissions, or if those two capabilities are restricted strictly to **Senior Researchers** and the **PI**.
2. **Embargo Expiration Mechanism:** When an `Embargoed` publication reaches its embargo end date, should the PDF unlock automatically on a configured date or require manual confirmation by the PI / Delegated Approver?
3. **Internal Meeting Notes Scope:** Confirm whether internal meeting notes are visible to all authenticated lab members (including Undergraduate Assistants) or scoped by project/role.
