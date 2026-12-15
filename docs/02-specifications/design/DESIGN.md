# DESIGN.md — NexusLab Interface Architecture & UX Specification

## 1. Visual Identity & Design Philosophy
* **Aesthetic Archetype:** *Editorial Academic Authority* (inspired by MIT CSAIL, ACM Digital Library, and Nature Portfolios).
* **Core Principles:**
  1. **Information Density over Decorative Fluff:** Academic visitors (reviewers, grant officers, prospective PhD students) scan for verifiable facts: DOIs, publication venues, ORCID iDs, grant codes, and hardware availability. Avoid marketing carousels, floating blobs, or decorative stock photos.
  2. **Tabular Precision:** All numerical and structured identifiers—grant budgets (`LKR 4,500,000.00`), publication years (`2026`), DOIs (`10.1145/...`), ORCID iDs (`0000-0001-...`), and booking time slots—MUST enforce `font-variant-numeric: tabular-nums` (`tabular-nums`) and monospace labels where appropriate.
  3. **Clear Public vs. Internal Boundary:** The Public Portal uses a warm, high-contrast editorial canvas optimized for reading long abstracts. The Authenticated Internal Portal (`/dashboard/**`) uses a dense, functional workspace shell with a persistent sidebar and status system.

---

## 2. Navigation Topology & Layout Shells

NexusLab uses three Next.js App Router layout shells:

```mermaid
graph TD
    Root[src/app/layout.tsx — Root Providers & Skip-Link]
    Root --> PublicShell["(public) Layout: Institutional Header + Main + Academic Footer"]
    Root --> AuthShell["(auth) Layout: Centered Minimal Card Shell"]
    Root --> DashShell["(dashboard) Layout: Persistent Left Sidebar + Role Topbar + Workspace"]

    PublicShell --> P1["/ (Lab Overview & Highlights)"]
    PublicShell --> P2["/projects (Research Grants Catalog)"]
    PublicShell --> P3["/publications (Published Papers & BibTeX)"]
    PublicShell --> P4["/people (Active Researchers Directory)"]

    AuthShell --> A1["/login (Institutional Sign-In)"]

    DashShell --> D1["/dashboard (Role Overview & Quick Actions)"]
    DashShell --> D2["/dashboard/publications (Manuscript & Co-Author CRUD)"]
    DashShell --> D3["/dashboard/equipment (Hardware Inventory & GiST Booking)"]
    DashShell --> D4["/dashboard/settings (Self-Service Bio & ORCID)"]
    DashShell --> D5["/dashboard/admin/members (PI-Only Role Governance)"]
```

### 2.1 Public Institutional Shell
* **Skip Link:** Hidden until focused (`sr-only focus:not-sr-only`), positioned at top-left, jumping directly to `#main-content`.
* **Header:** Sticky top bar (`h-16`), maximum container width `max-w-7xl` (`1280px`), horizontal padding `px-4 sm:px-6 lg:px-8`.
  * *Left:* NexusLab Institutional Crest + Lab Name (`font-serif font-bold tracking-tight`).
  * *Center:* Primary navigation links (`Projects`, `Publications`, `People`). Active route indicated by `border-b-2 border-primary` and `aria-current="page"`.
  * *Right:* Theme toggle (`Light / Dark`) + `"Researcher Portal →"` CTA button (or `"Go to Dashboard"` if session cookie is active).

### 2.2 Internal Workspace Shell (`/dashboard/**`)
* **Left Sidebar (`w-64` on desktop, slide-over `<Sheet>` drawer on `< 1024px`):**
  * Displays authenticated user's full name, email, and an explicit **Role Label** (`Principal Investigator`, `Research Fellow`, or `Undergraduate Assistant`).
  * Navigation links dynamically render based on role: `/dashboard/admin/members` is rendered *only* when `user.role === 'pi'`.
* **Main Workspace Canvas:** Fluid container (`max-w-6xl`) with breadcrumb trail, page title, primary action slot (e.g., `"+ New Manuscript"`), and content grid.

---

## 3. Page & Component Inventory Matrix

Every route in NexusLab must be composed strictly from this approved inventory before implementation begins:

| Route Path | Access Tier | Layout Shell | Required Feature & UI Components | URL State / Search Params |
| :--- | :--- | :--- | :--- | :--- |
| **`/`** | Public (`anon`) | Public Shell | `HeroInstitutionalBanner`, `StatsMetricRibbon`, `FeaturedProjectsGrid`, `RecentPublicationsList` | None |
| **`/projects`** | Public + Internal | Public Shell | `ProjectStatusFilterBar`, `ProjectGrantCard` (with `InternalLockBadge` when `is_public=false`), `EmptyStateCard` | `?status=active\|completed` |
| **`/publications`** | Public (`anon`) | Public Shell | `PublicationSearchAndFilterBar`, `PublicationCitationCard`, `BibtexCopyModal`, `DoiExternalLink`, `EmptyStateCard` | `?year=2026&venue=...` |
| **`/people`** | Public (`anon`) | Public Shell | `RoleFilterTabs`, `ResearcherProfileCard`, `OrcidVerifiedBadge`, `EmptyStateCard` | `?role=pi\|fellow\|undergrad` |
| **`/login`** | Public (`anon`) | Auth Shell | `InstitutionalLoginForm`, `FormFieldError`, `ArchivedAccountAlert` | `?next=/dashboard/...` |
| **`/dashboard`** | Authenticated | Workspace Shell | `RoleWelcomeBanner`, `MyActiveBookingsCard`, `MyManuscriptsSummaryCard`, `PiPendingApprovalsWidget` (PI only) | None |
| **`/dashboard/publications`** | Authenticated | Workspace Shell | `ManuscriptDataTable`, `PublicationStatusBadge`, `ManuscriptFormDrawer` (Create/Edit + Co-Author Order Selector) | `?status=draft\|embargoed` |
| **`/dashboard/equipment`** | Authenticated | Workspace Shell | `EquipmentInventoryGrid`, `EquipmentSpecCard`, `BookingTimeSlotForm`, `ConflictAlertBanner` (`SQLSTATE 23P01`), `PiApprovalQueueTable` | `?category=compute_cluster` |
| **`/dashboard/settings`** | Authenticated | Workspace Shell | `ProfileSelfServiceForm` (Name, ORCID with live format mask, Bio, Readonly Role Label) | None |
| **`/dashboard/admin/members`** | `pi` Only | Workspace Shell | `MemberGovernanceTable`, `RoleSelectDropdown`, `AccountActiveSwitch`, `SelfDemotionGuardTooltip` | `?filter=active\|inactive` |

---

## 4. Mandatory Component State Matrix (No Partial UI Rule)

Every data-driven view and interactive form must explicitly implement all four states:

| UI State | Trigger Condition | Required Visual & Behavioral Treatment |
| :--- | :--- | :--- |
| **1. Loading / Pending** | Route transition (`loading.tsx`) or Server Action submission (`useActionState` `isPending === true`). | Skeleton placeholders matching exact card heights (preventing Cumulative Layout Shift) and disabled submit button with inline `<Loader2 className="animate-spin" />` + `aria-busy="true"`. |
| **2. Empty State** | Database query or active URL filter returns `0` rows (`data.length === 0`). | Centered bordered container (`border-dashed`) with icon, clear explanation (*"No publications match the 2025 filter"*), and a primary `"Reset Filters"` action button. |
| **3. Validation / Conflict Error** | Zod field failure, GiST overlap (`23P01`), or unauthorized mutation attempt. | Field errors rendered immediately below the input in `text-destructive` linked via `aria-describedby` and `aria-invalid="true"`. Conflict/Server errors rendered in an `Alert` banner (`role="alert"`). |
| **4. Populated / Success** | Valid data returned or mutation succeeded. | Render semantic HTML (`<article>`, `<table>`, `<dl>`) and trigger an accessible toast notification (`sonner`) confirming mutations (e.g., *"BibTeX copied to clipboard"*). |
