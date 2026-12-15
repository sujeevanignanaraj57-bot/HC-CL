# FUNCTIONAL_SPEC.md — NexusLab Complete Specification

## 1. AUTH-001 — Authentication & Session Guard (FR-001, NFR-002)
- **Sign-In Flow:** POST Server Action validates email + password via Zod; delegates to `supabase.auth.signInWithPassword`.
- **Session Refresh & Boundary:** `src/proxy.ts` refreshes `@supabase/ssr` HTTP-only cookies and redirects unauthenticated `/dashboard/**` requests to `/login`.
- **Server Verification:** `getCurrentProfile()` calls `await supabase.auth.getUser()` (never `getSession()`), loads `public.profiles`, and denies `is_active = false` accounts with typed error `INACTIVE_ACCOUNT`.

## 2. FEAT-001 — Public Projects & Member Directory (FR-002, FR-003)
- **Public Projects (`/projects`):** Cached Server Component (`'use cache'`, `cacheTag('projects')`) projects strictly `id, code, title, abstract, status, grant_agency` where `is_public = true`; `grant_amount_lkr` is omitted from public payloads.
- **Member Directory (`/people`):** Queries `is_active = true` profiles grouped by `pi | fellow | undergrad`, validates `orcid_id` (`^\d{4}-\d{4}-\d{4}-\d{3}[0-9X]$`), and renders accessible empty state if filter returns 0 matches.

## 3. FEAT-002 — Publications, BibTeX & Co-Author CRUD (FR-004, FR-005)
- **Public Catalog (`/publications`):** Awaits Next.js 16 `searchParams` (`?year=&venue=&q=`), fetches `status = 'published'` papers sorted by `publication_year DESC`, renders clickable `doi.org` links and accessible `Copy BibTeX` button.
- **Manuscripts & Private Storage (`/dashboard/publications`):**
  - Zod validates `title`, `doi` (`^10\.\d{4,9}/...`), `publication_year` (`1990..2100`), and non-empty `bibtex`.
  - Pre-print PDFs validate MIME `application/pdf` and size <= 25 MB, saving into private bucket `manuscript-pdfs` (`public = false`) and minting 60s signed URLs uncached per request.
  - Co-authors in `publication_authors` can edit shared drafts; only `pi` sees unrelated `embargoed` papers or transitions `status` to `published`. Publishing calls `updateTag('publications')`.

## 4. FEAT-003 — Internal Layout & PI Member Governance (FR-001, FR-007)
- **Admin Route (`/dashboard/admin/members`):** Guarded by `requireRole(['pi'])`; non-PIs render a 403 unauthorized view and direct Server Action calls return `{ success: false, code: 'FORBIDDEN', error: '...' }`.
- **Mutations:** Updating `role` or `is_active` succeeds only for PI, verified at DB kernel by `trg_guard_profile_escalation`, and triggers `updateTag('profiles')`.

## 5. FEAT-004 — Lab Equipment Inventory & GiST Bookings (FR-006, NFR-003)
- **Validation Schema:** Rejects `endsAt <= startsAt`, duration > 72 hours, or `purpose.trim().length < 10`.
- **Auto-Approval Matrix:** `undergrad` inserts `status = 'pending'`; `fellow` inserts `status = 'approved'` when `requires_pi_approval = false`, otherwise `pending`; `pi` approves or rejects `pending` requests.
- **Concurrency Conflict:** PostgreSQL `EXCLUDE USING gist` raises `SQLSTATE 23P01`; Server Action catches `23P01`, returns `{ success: false, code: 'SLOT_CONFLICT' }`, preserves typed form fields, and triggers `updateTag('equipment-bookings')` on success.
