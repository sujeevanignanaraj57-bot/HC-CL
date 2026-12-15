# NexusLab — UI/UX Architecture & Page Inventory (`DESIGN.md`)

**Document Status:** UI/UX Architecture Baseline  
**Role:** Principal Design Systems Architect & Accessibility Specialist  
**Source Specifications:**
- [PRD.md](file:///c:/Users/User/nextjs-dashboard/docs/01-discovery/PRD.md)
- [FUNCTIONAL_SPEC.md](file:///c:/Users/User/nextjs-dashboard/docs/02-specifications/FUNCTIONAL_SPEC.md)
- [ACCEPTANCE_CRITERIA.md](file:///c:/Users/User/nextjs-dashboard/docs/02-specifications/ACCEPTANCE_CRITERIA.md)

**Scope Constraint:** Architecture and specification only — no React components or implementation code are included in this document.

---

## 1. Institutional Visual Identity & Design Principles

NexusLab bridges two distinct trust contexts: an **externally facing academic research showcase** and an **auditable internal laboratory operations portal**. The visual language must project scholarly permanence, operational precision, and institutional credibility—explicitly avoiding generic consumer-SaaS tropes (neon gradients, glassmorphism, floating orbs, or playful gamification).

### Core Aesthetic Direction
1. **Archival Paper & Oxford Ink:** Light mode grounds content on warm archival off-white surfaces (`#FAF9F6`-equivalent in `oklch`), crisp white cards, and hairline `1px` structural rules, paired with deep Oxford navy ink and restrained mineral-teal secondary accents. Dark mode uses deep obsidian slate—never pure `#000000`—preserving comfortable long-session reading for researchers.
2. **Editorial Typography Meets Tabular Precision:** Scholarly serif headings (`Newsreader` / `Source Serif 4`) establish academic hierarchy on public research pages and manuscript titles, while clean sans-serif UI text (`Inter`) and `tabular-nums` monospace (`JetBrains Mono`) ensure unambiguous scanning of DOIs, ORCIDs, grant codes, timestamps, and LKR budget figures.
3. **Explicit Governance & Privacy Boundaries in the UI:** Sensitive boundaries (e.g., `is_public = false` projects, `grant_amount_lkr`, `embargoed` manuscripts, `pending` vs. `approved` bookings, and PI-only member governance) are communicated through clear structural separation, explicit role/status badges (Icon + Label + Color), and zero-leakage conditional rendering on the server.
4. **Zero-Surprise State Predictability:** Every route defines deterministic `Loading`, `Empty`, `Error/Conflict`, and `Populated` states, preserving user form input on validation or PostgreSQL GiST concurrency conflicts (`SQLSTATE 23P01`).

---

## 2. Layout Shells

NexusLab uses two primary layout shells mapped cleanly to Next.js App Router route groups, plus a focused authentication shell.

### 2.1 Public SEO Shell (`(public)` Route Group)
**Routes:** `/`, `/projects`, `/publications`, `/people` *(plus `/datasets` if surfaced)*

- **Semantic Landmarks:**
  - **Skip Link:** Visually hidden until focused (`Skip to main content` -> `#main-content`).
  - **`<header>` (Sticky Top Institutional Bar, `64px` height):**
    - Left: NexusLab wordmark + institutional crest/monogram linking to `/`.
    - Center/Right: Primary navigation links (`Research`, `Publications`, `People`), active-route `aria-current="page"` indicator, theme toggle (`Light` / `Dark` / `System`), and a subtle, secondary `Portal Sign In` link (`/login`).
    - Mobile (`< 768px`): Accessible disclosure menu button (`44x44px` minimum, `aria-expanded`, `aria-controls`) opening a full-width vertical drawer with focus containment.
  - **`<main id="main-content">`:**
    - Centered readable container (`max-w-7xl`, horizontal padding `16px` mobile / `32px` desktop).
    - Editorial page header band with `h1` (Serif), concise lead summary (`max-w-[65ch]`), and optional filter toolbar.
  - **`<footer>`:**
    - Lab identity, institutional affiliation notice, quick navigation links, accessibility statement link, and copyright.
- **Caching & SEO Characteristics:**
  - Designed for Server Components and `'use cache'` (`projects`, `publications`, `profiles`) with zero private/session cookies required to render public pages.
  - Zero client-side secret leakage: confidential columns (`grant_amount_lkr`, private draft PDFs, member PII) are never passed across the RSC serialization boundary.

### 2.2 Authentication Shell (`/login`)
**Routes:** `/login`

- **Structure:** Minimal centered single-column card (`max-w-md`) inside a distraction-free `<main>` landmark with the NexusLab wordmark linking back to `/` and an institutional footer notice (`Invite-only access for active NexusLab members`).
- **Behavior:** No public registration link or social-login clutter. Includes a dedicated inline alert banner (`role="alert"`) for `INACTIVE_ACCOUNT` (offboarded/alumni) and invalid-credential errors without exposing internal stack traces.

### 2.3 Authenticated Workspace Shell (`(dashboard)` Route Group)
**Routes:** `/dashboard`, `/dashboard/publications`, `/dashboard/equipment`, `/dashboard/admin/members` *(and supporting `/dashboard/projects`, `/dashboard/grants`, `/dashboard/profile`)*

- **Semantic Landmarks:**
  - **Skip Link:** `Skip to workspace content` -> `#workspace-main`.
  - **Persistent Left Navigation Rail (`<aside>` / `<nav aria-label="Workspace navigation">`):**
    - Desktop (`>= 1024px`): Fixed `256px` (`w-64`) sidebar with hairline right border.
    - Mobile/Tablet (`< 1024px`): Slide-over navigation drawer triggered by a `44x44px` header menu button (`Escape` to close, focus trapped while open).
    - **Navigation Items (Role-Filtered Server-Side):**
      - `Overview` (`/dashboard`) — All active roles
      - `Publications` (`/dashboard/publications`) — All active roles
      - `Equipment & Bookings` (`/dashboard/equipment`) — All active roles
      - `Projects & Grants` (`/dashboard/projects`) — All active roles (financial panels gated by role)
      - `Member Governance` (`/dashboard/admin/members`) — **Visible strictly to `pi` role**
    - **Bottom Rail Identity Card:** Displays signed-in member name, primary role badge (`PI` / `Fellow` / `Undergrad`), safety certification status pill, and `Sign Out` button.
  - **Top Utility Header (`56px` height):**
    - Left: Mobile nav toggle + semantic `<nav aria-label="Breadcrumb">` showing current route hierarchy.
    - Right: Quick-status indicators (e.g., MFA / Safety Cert status), theme toggle, and link to `Public Site (/)`.
  - **`<main id="workspace-main">`:**
    - Fluid bounded workspace (`max-w-[1440px]`, `24px–32px` padding) with page header (`h1` + primary action button) and modular card/table panels.
    - Global `aria-live="polite"` toast/status region for async confirmations (`Status updated`, `Booking submitted`, `BibTeX copied`).

---

## 3. Page & Component Inventory Matrix

| Route | Auth & Role Boundary | Layout Shell | Exact Sub-Components | URL `searchParams` & Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **`/`** | Public (Cached RSC) | Public SEO Shell | `HeroInstitutionalBanner`, `ResearchThrustGrid`, `FeaturedPublicationsList`, `LabMetricsStrip` (counts only: projects, papers, active researchers), `PublicFooter` | None required. Optional `?thrust=` deep-links into `/projects?thrust=`. |
| **`/projects`** | Public (`is_public = true` only; omits `grant_amount_lkr`) | Public SEO Shell | `PageHeader`, `ProjectFilterBar`, `ProjectGrid`, `ProjectCard` (displays `code`, `title`, `abstract`, `status` badge, `grant_agency`), `ProjectDetailDrawerOrSection`, `EmptyFilterState` | `?q=` (string, keyword search on title/code/abstract)<br>`?status=` (`all \| active \| completed`)<br>`?agency=` (string, grant agency filter) |
| **`/publications`** | Public (`status = 'published'` sorted `publication_year DESC`) | Public SEO Shell | `PageHeader`, `PublicationFilterBar`, `PublicationCatalogList`, `PublicationRowCard` (title, authors, venue, year, `doi.org` external link, embargo/PDF download or preprint control, `CopyBibtexButton` with `aria-live` feedback), `PaginationControls` | `?year=` (4-digit integer, `1990..2100`)<br>`?venue=` (string, venue slug/name)<br>`?q=` (string, title/author/DOI keyword)<br>`?page=` (positive int, default `1`) |
| **`/people`** | Public (`is_active = true` grouped `pi \| fellow \| undergrad`, plus `Alumni` section) | Public SEO Shell | `PageHeader`, `PeopleFilterBar`, `RoleSectionGroup` (PI, Research Fellows, Undergraduate Assistants, Alumni), `MemberProfileCard` (photo/avatar fallback, name, role badge, research focus, validated ORCID link `^\d{4}-\d{4}-\d{4}-\d{3}[0-9X]$`, opt-in email/links), `EmptyFilterState` | `?role=` (`all \| pi \| fellow \| undergrad \| alumni`)<br>`?q=` (string, name/research interest search) |
| **`/login`** | Public (Redirects authenticated active users to `/dashboard`) | Auth Shell | `AuthCardHeader`, `SignInForm` (email, password, visibility toggle, submit button), `AuthErrorAlert` (`INACTIVE_ACCOUNT` / invalid credentials), `InviteOnlyNotice` | `?redirectTo=` (validated relative `/dashboard/**` path)<br>`?error=` (`inactive \| unauthorized \| expired`) |
| **`/dashboard`** | Authenticated (`is_active = true`; `AUTH-001`) | Workspace Shell | `WorkspaceHeader`, `RoleWelcomeBanner`, `SummaryStatStrip` (role-scoped counts), `UpcomingBookingsWidget` (with `Check In` / `Cancel` actions), `PendingApprovalsWidget` (PI / Fellow scoped), `RecentPublicationsWidget` | None (role-scoped server render). |
| **`/dashboard/publications`** | Authenticated (`pi \| fellow \| undergrad`; co-author / PI RLS boundaries) | Workspace Shell | `WorkspaceHeader` + `NewManuscriptButton`, `PipelineFilterTabs`, `PublicationPipelineTable`, `ManuscriptStatusBadge`, `ManuscriptFormModalOrPage` (title, abstract, `publication_year`, `doi`, `bibtex`, co-author selector), `PdfUploadDropzone` (`application/pdf`, `<= 25 MB`, private bucket `manuscript-pdfs`), `SignedPdfPreviewAction` (uncached 60s signed URL), `PiPublishControls` (PI-only `Publish` / `Embargo` transition) | `?status=` (`all \| draft \| internal_review \| submitted \| embargoed \| published`)<br>`?scope=` (`mine \| coauthored \| all_lab`)<br>`?q=` (string)<br>`?edit=` (publication UUID for edit drawer/view) |
| **`/dashboard/equipment`** | Authenticated (`pi \| fellow \| undergrad`; tier & safety gates) | Workspace Shell | `WorkspaceHeader`, `SafetyCertStatusBanner`, `EquipmentCatalogGrid` (risk tier badge, `requires_pi_approval` indicator, `Maintenance` lock indicator), `BookingScheduleView` (time-slot timeline/list), `CreateBookingForm` (instrument, start/end timestamps `<= 72h`, `purpose >= 10 chars`), `SlotConflictAlert` (`SQLSTATE 23P01` preserving inputs), `MyBookingsTable` (`Check In`, `Cancel`), `ApprovalQueueTable` (`pi` / eligible `fellow` `Approve` / `Reject` actions) | `?instrument=` (instrument ID/slug)<br>`?view=` (`catalog \| bookings \| approvals`)<br>`?date=` (`YYYY-MM-DD`, lab timezone)<br>`?status=` (`all \| pending \| approved \| rejected \| cancelled`) |
| **`/dashboard/admin/members`** | **`pi` Only** (`requireRole(['pi'])`; non-PI renders 403 boundary) | Workspace Shell | `WorkspaceHeader` + `InviteMemberButton`, `MemberGovernanceTable` (name, email, role selector `pi \| fellow \| undergrad`, `is_active` toggle, safety cert toggle/expiry, `expiration_date`), `InviteMemberDialog` (university email, initial role, optional expiration), `OffboardConfirmDialog`, `AuditNoticeBanner`, `Forbidden403View` (for non-PI access) | `?role=` (`all \| pi \| fellow \| undergrad`)<br>`?active=` (`all \| true \| false`)<br>`?q=` (string) |
| **`/dashboard/projects`** *(Extended PRD)* | Authenticated (`pi \| fellow \| undergrad`; financial panel scoped to PI / assigned Co-PI) | Workspace Shell | `WorkspaceHeader`, `ProjectManagementTable`, `ProjectEditorForm` (`pi \| fellow`), `ScopedGrantAllowancePanel` (PI: full `grant_amount_lkr` / burn rate; Fellow: assigned grant end date & consumables allowance only; Undergrad: hidden) | `?status=` (`all \| active \| completed`)<br>`?visibility=` (`all \| public \| internal`)<br>`?q=` (string) |

---

## 4. Mandatory UI States Per View

Every view in NexusLab **must** implement all four deterministic UI states below. Skeletons must match final component dimensions to prevent Cumulative Layout Shift (CLS = `0`).

### 4.1 Public Routes

#### `/` (Home Showcase)
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Pulsing neutral placeholders (`prefers-reduced-motion: reduce` disables animation to static tint) matching hero headline block, 3-column thrust cards, and 4 publication summary rows. |
| **Empty State** | If no public projects or publications exist yet: institutional welcome banner remains intact; lower grids display `"Research initiatives and publications are currently being curated."` |
| **Validation / Error** | Server data fetch failure renders an accessible error banner (`role="alert"`) with a `"Retry loading"` action while preserving the header, navigation, and institutional mission text. |
| **Populated / Success** | Editorial hero, active research thrust cards, latest published papers with quick DOI/BibTeX links, and active member counts. |

#### `/projects` (Public Projects)
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Filter toolbar skeleton (`44px` height controls) + 6-card responsive grid (`3 cols` desktop, `2 cols` tablet, `1 col` mobile) with title, 3-line abstract, and badge placeholders. |
| **Empty State** | Two distinct copy variants: (a) No public projects exist (`"No public research projects are currently listed."`), or (b) Filter returned 0 matches (`"No projects match your current filters"` + primary `"Clear all filters"` button resetting URL `searchParams`). |
| **Validation / Error** | Invalid `?status=` parameter normalizes safely to `all` or displays a non-blocking filter notice; server fetch errors show `role="alert"` retry panel without exposing internal IDs or stack traces. |
| **Populated / Success** | Grid of public projects (`is_public = true`), each showing `code` (monospace), `title` (serif), `abstract`, `status` badge, and `grant_agency`. Financial amounts (`grant_amount_lkr`) are strictly absent from DOM and RSC payload. |

#### `/publications` (Public Publications Catalog)
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Search/year/venue filter bar skeleton + vertical list of 5 publication row skeletons (title bar, author/venue meta line, 2 action-button placeholders). |
| **Empty State** | Zero matches for `?year=&venue=&q=` displays an accessible empty-state card (`role="status"`) explaining the active filter criteria with a `"Reset search & filters"` link/button. |
| **Validation / Error** | Out-of-bounds `?year=` (outside `1990..2100`) shows inline validation hint on the year filter (`aria-invalid="true"`, `aria-describedby`) and safely falls back or prompts correction; failed clipboard copy announces `"Unable to copy BibTeX — please select and copy manually"` in `aria-live="assertive"` with selectable `<pre>` fallback. |
| **Populated / Success** | Sorted `publication_year DESC` list of `published` papers showing clickable `https://doi.org/...` links (`rel="noopener noreferrer"`), embargoed-PDF notice where applicable, and `Copy BibTeX` button that updates button label to `Copied` and announces `"BibTeX citation copied to clipboard"` via `aria-live="polite"`. |

#### `/people` (Public Member Directory)
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Role filter tab bar + grouped 3-column profile card grids with circular avatar, name, role pill, and ORCID line placeholders. |
| **Empty State** | Filter returns 0 active/alumni members -> renders accessible empty state (`"No lab members match the selected role or search query."`) with `"Show all members"` reset action (`AC-003` / `FEAT-001`). |
| **Validation / Error** | Malformed/unavailable ORCID entries are omitted or flagged safely server-side without crashing the directory; data fetch failure renders a clean retry card. |
| **Populated / Success** | Profiles grouped cleanly into `Principal Investigator`, `Research Fellows`, `Undergraduate Assistants`, and `Alumni`, displaying validated ORCID badges (`tabular-nums`), research areas, and opt-in institutional links. |

---

### 4.2 Authentication & Internal Workspace Routes

#### `/login`
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Initial route transition shows minimal centered card skeleton; during form submission (`isPending`), submit button shows inline spinner + `"Signing in..."`, disables re-submission (`aria-disabled="true"`), and locks inputs. |
| **Empty State** | Clean form ready for input with empty email/password fields, helper note (`"Access is restricted to invited NexusLab members."`), and clear focus order. |
| **Validation / Error** | (a) Client/Zod field errors (`Invalid email format`, `Password is required`) attach via `aria-invalid="true"` + `aria-describedby`; (b) Server auth failures (`Invalid credentials` or `INACTIVE_ACCOUNT` for offboarded/alumni users) render a high-contrast top `role="alert"` banner with generic/safe messaging and zero stack traces (`AC-004-02`). |
| **Populated / Success** | Brief accessible status confirmation (`"Signed in. Redirecting to workspace..."`) followed by server redirect to `/dashboard` (or validated `?redirectTo=`). |

#### `/dashboard` (Workspace Overview)
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Sidebar shell remains steady; main area shows 4 KPI summary card skeletons + 2-column action panel skeletons (upcoming bookings + pending items). |
| **Empty State** | Newly onboarded member with no bookings or drafts sees helpful onboarding checklist cards (`"No upcoming equipment bookings"`, `"No manuscripts in progress"`) with direct links to `/dashboard/equipment` and `/dashboard/publications`. |
| **Validation / Error** | Session expiry redirects cleanly to `/login?error=expired`; widget-level load errors isolate to the failing card (`role="alert"`) so remaining dashboard panels stay usable. |
| **Populated / Success** | Role-tailored overview showing next equipment reservations (with active `Check In` window controls), pending approvals (if PI/Fellow), and recent manuscript activity. |

#### `/dashboard/publications` (Manuscripts & Private Storage)
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Pipeline filter tabs + full-width table skeleton (`6` rows) with status-badge and action-column placeholders; signed URL generation triggers a localized button spinner (`"Preparing PDF..."`). |
| **Empty State** | Zero drafts/manuscripts in current tab displays `"No manuscripts in this stage"` with a `"New Manuscript Draft"` CTA (or `"Clear filter"` if search active). |
| **Validation / Error** | (a) Zod validation failures on `doi` (`^10\.\d{4,9}/...`), `publication_year` (`1990..2100`), or empty `bibtex` highlight exact fields (`aria-invalid="true"`, `aria-describedby`) and preserve all entered text; (b) PDF > 25 MB or non-`application/pdf` MIME rejects before upload with explicit constraint message; (c) RLS/role violations (`42501` / `FORBIDDEN` on unrelated `embargoed` papers or non-PI `publish` attempts) show a `role="alert"` authorization error without leaking record existence. |
| **Populated / Success** | Filterable manuscript table displaying title, co-authors, year, accessible status badge (`Draft`, `Internal Review`, `Submitted`, `Embargoed`, `Published`), uncached 60s signed-URL PDF download action, and PI-only `Publish` control that triggers `updateTag('publications')` and announces `"Publication promoted to public catalog"` via `aria-live="polite"`. |

#### `/dashboard/equipment` (Inventory & GiST Bookings)
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Equipment card grid skeleton + time-slot schedule skeleton + bookings table skeleton. Submission disables the `Book Slot` button with `"Checking availability..."`. |
| **Empty State** | (a) No reservations for the selected date/instrument shows `"No bookings scheduled for this window — all valid slots are open"`; (b) Empty approval queue shows `"All equipment requests have been reviewed."` |
| **Validation / Error** | (a) Zod range/purpose errors (`endsAt <= startsAt`, `duration > 72 hours`, `purpose < 10 chars`) attach inline via `aria-invalid` + `aria-describedby`; (b) **GiST Concurrency Conflict (`SQLSTATE 23P01` / `SLOT_CONFLICT`):** Renders a prominent `role="alert"` conflict banner above the booking form (`"This time slot was just reserved by another member. Adjust your start or end time below."`) while **preserving all typed form fields** (`instrument`, `startsAt`, `endsAt`, `purpose`); (c) Forged/unauthorized status mutations (`42501`) or missing safety certification display clear gate-block notices. |
| **Populated / Success** | Equipment cards with risk tier & `Maintenance` badges, interactive booking schedule, `My Bookings` list with `Pending` (for Undergrads / restricted gear) or `Approved` (for eligible Fellow auto-bookings), PI/Fellow approval actions (`Approve` / `Reject`), and immediate `updateTag('equipment-bookings')` refresh with `aria-live="polite"` confirmation. |

#### `/dashboard/admin/members` (PI Member Governance)
| State | Visual & Interactive Specification |
| :--- | :--- |
| **Loading / Skeleton** | Toolbar + dense governance table skeleton (member identity, role dropdown, active status switch, cert expiry, action buttons). |
| **Empty State** | Search/filter returning 0 members displays `"No members match the selected filter"` with `"Reset filters"`; initial lab setup displays only the signed-in PI row with an `"Invite Lab Member"` prompt. |
| **Validation / Error** | (a) **Non-PI Route Guard (`AC-007-01`):** Any non-PI user (`fellow`, `undergrad`) renders a dedicated **403 Forbidden** boundary view (`"Principal Investigator authorization required"`) with a `"Return to Dashboard"` link—no governance table or controls are mounted; (b) Invalid email/role mutations or last-PI self-deactivation attempts return `role="alert"` error banners and revert optimistic toggle state cleanly. |
| **Populated / Success** | Full member table with inline role assignment (`pi \| fellow \| undergrad`), `is_active` offboarding toggle (with confirmation dialog detailing credential revocation & future booking cancellation), safety certification indicators, and immediate `updateTag('profiles')` sync to `/people` with `aria-live="polite"` confirmation. |
