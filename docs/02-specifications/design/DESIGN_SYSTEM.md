# DESIGN_SYSTEM.md — Tailwind CSS v4 Tokens, Typography & Component Specifications

## 1. Tailwind CSS v4 Architecture Rule
NexusLab strictly uses **Tailwind CSS v4** CSS-first configuration.
* **FORBIDDEN:** Do NOT create `tailwind.config.js` or `tailwind.config.ts`. Do NOT use `@tailwind base; @tailwind components; @tailwind utilities;`.
* **MANDATORY:** Use `@import "tailwindcss";` and `@theme inline { ... }` inside `src/app/globals.css`.

---

## 2. Color System & Semantic Tokens (`oklch`)

Our palette pairs **Academic Oxford Navy** (primary institutional authority) with **Slate Neutral** surfaces and semantic **Status Tokens** for publications, projects, and equipment bookings. All pairings meet or exceed **WCAG 2.1 Level AA** contrast ratios (4.5:1 for normal text, 3:1 for large text and UI boundaries).

### Canonical `src/app/globals.css` (Copy-Paste Ready for `TASK-002`)

```css
@import "tailwindcss";

@custom-variant dark (&:is(.dark *));

:root {
  /* Base Surfaces & Typography — Editorial Warm Ivory & Deep Slate */
  --background: oklch(0.99 0.003 250);
  --foreground: oklch(0.18 0.02 255);

  --card: oklch(1 0 0);
  --card-foreground: oklch(0.18 0.02 255);

  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.18 0.02 255);

  /* Institutional Primary — Deep Academic Navy (#1E3A8A equivalent) */
  --primary: oklch(0.35 0.12 260);
  --primary-foreground: oklch(0.99 0 0);

  /* Secondary & Muted Surfaces */
  --secondary: oklch(0.95 0.01 250);
  --secondary-foreground: oklch(0.25 0.03 255);

  --muted: oklch(0.95 0.008 250);
  --muted-foreground: oklch(0.45 0.02 255);

  --accent: oklch(0.93 0.02 255);
  --accent-foreground: oklch(0.25 0.04 260);

  /* Semantic Status Colors (WCAG AA Verified) */
  --destructive: oklch(0.52 0.20 25);
  --destructive-foreground: oklch(0.99 0 0);

  --success: oklch(0.48 0.15 150);
  --success-foreground: oklch(0.99 0 0);

  --warning: oklch(0.58 0.16 75);
  --warning-foreground: oklch(0.15 0.02 75);

  /* Borders, Inputs & Focus Rings */
  --border: oklch(0.88 0.01 250);
  --input: oklch(0.88 0.01 250);
  --ring: oklch(0.42 0.14 260);

  --radius: 0.5rem;
}

.dark {
  --background: oklch(0.15 0.015 255);
  --foreground: oklch(0.95 0.005 250);

  --card: oklch(0.19 0.02 255);
  --card-foreground: oklch(0.95 0.005 250);

  --popover: oklch(0.19 0.02 255);
  --popover-foreground: oklch(0.95 0.005 250);

  --primary: oklch(0.68 0.14 255);
  --primary-foreground: oklch(0.14 0.02 255);

  --secondary: oklch(0.24 0.02 255);
  --secondary-foreground: oklch(0.92 0.01 250);

  --muted: oklch(0.23 0.015 255);
  --muted-foreground: oklch(0.70 0.015 250);

  --accent: oklch(0.26 0.03 255);
  --accent-foreground: oklch(0.95 0.01 250);

  --destructive: oklch(0.62 0.19 25);
  --destructive-foreground: oklch(0.99 0 0);

  --success: oklch(0.65 0.16 150);
  --success-foreground: oklch(0.14 0.02 150);

  --warning: oklch(0.75 0.15 80);
  --warning-foreground: oklch(0.15 0.02 80);

  --border: oklch(0.28 0.02 255);
  --input: oklch(0.28 0.02 255);
  --ring: oklch(0.68 0.14 255);
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-success: var(--success);
  --color-success-foreground: var(--success-foreground);
  --color-warning: var(--warning);
  --color-warning-foreground: var(--warning-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);

  --font-sans: var(--font-inter), ui-sans-serif, system-ui, sans-serif;
  --font-serif: var(--font-newsreader), Georgia, Cambria, "Times New Roman", serif;
  --font-mono: var(--font-jetbrains-mono), ui-monospace, SFMono-Regular, monospace;

  --radius-sm: calc(var(--radius) - 2px);
  --radius-md: var(--radius);
  --radius-lg: calc(var(--radius) + 2px);
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground font-sans antialiased;
  }
}
```

---

## 3. Typography & Hierarchy Scale

Configure `next/font/google` in `src/app/layout.tsx` using **Inter** (`--font-inter`), **Newsreader** or **Source Serif 4** (`--font-newsreader`) for academic headings, and **JetBrains Mono** (`--font-jetbrains-mono`) for BibTeX, DOIs, and project codes.

| Element / Role | Font Family | Tailwind Utility Classes | Usage Context |
| :--- | :--- | :--- | :--- |
| **Display / Hero Title** | `--font-serif` | `font-serif text-3xl sm:text-4xl lg:text-5xl font-semibold tracking-tight leading-tight` | Public Landing Hero, Major Section Headers |
| **Page Title (`<h1>`)** | `--font-serif` | `font-serif text-2xl sm:text-3xl font-semibold tracking-tight` | `/projects`, `/publications`, `/people`, Dashboard Views |
| **Section / Card Title (`<h2>`/`<h3>`)** | `--font-sans` | `font-sans text-lg font-semibold leading-snug tracking-tight` | Manuscript Titles, Project Titles, Equipment Names |
| **Body / Abstract Copy** | `--font-sans` | `font-sans text-base leading-relaxed text-muted-foreground max-w-prose` | Paper Abstracts, Researcher Biographies (`65ch` max width) |
| **Numeric & Metadata Labels** | `--font-mono` | `font-mono text-xs tabular-nums tracking-wide` | Grant Codes (`NEX-2026-NLP01`), DOIs, ORCID iDs, Booking Timestamps, BibTeX |

---

## 4. Domain-Specific Component Specifications (`src/components/features/`)

### 4.1 Semantic Status Badge Mapping (`StatusBadge.tsx`)
Never rely on color alone to communicate status (WCAG 1.4.1). Every status badge must pair an explicit **Lucide Icon + Text Label + Semantic Border/Background**:

| Domain Entity | Status Value | Icon (`lucide-react`) | Visual Token Classes |
| :--- | :--- | :--- | :--- |
| **Publication** | `published` | `<CheckCircle2 />` | `bg-success/10 text-success border-success/30` |
| **Publication** | `under_review` | `<Clock />` | `bg-warning/15 text-warning-foreground border-warning/40` |
| **Publication** | `draft` | `<FileEdit />` | `bg-muted text-muted-foreground border-border` |
| **Publication** | `embargoed` | `<Lock />` | `bg-destructive/10 text-destructive border-destructive/30` |
| **Booking** | `approved` | `<CalendarCheck />` | `bg-success/10 text-success border-success/30` |
| **Booking** | `pending` | `<Hourglass />` | `bg-warning/15 text-warning-foreground border-warning/40` |
| **Booking** | `rejected` / `cancelled` | `<XCircle />` | `bg-destructive/10 text-destructive border-destructive/30` |

### 4.2 `PublicationCitationCard.tsx`
* **Structure:** Semantic `<article>` element with `aria-labelledby="pub-title-{id}"`.
* **Header:** Publication `venue` label (`font-mono text-xs`) + `publication_year` (`tabular-nums`) + `StatusBadge` (when viewed in `/dashboard`).
* **Body:** Title (`<h3>`), ordered list of linked co-authors (highlighting internal lab members with an underline link to `/people`), and expandable abstract (`<details>` or accessible disclosure).
* **Footer Actions:**
  1. **DOI Link:** If `doi` is present, render external link `https://doi.org/{doi}` with `target="_blank" rel="noopener noreferrer"` and screen-reader suffix `<span className="sr-only">(opens in a new tab)</span>`.
  2. **Copy BibTeX Button:** Button with explicit `aria-label="Copy BibTeX citation for {title}"`. Clicking copies `publication.bibtex` to `navigator.clipboard`, switches icon from `<Copy />` to `<Check />` for 2000ms, and announces via an `aria-live="polite"` region.

### 4.3 `BookingTimeSlotForm.tsx` & Conflict Alert (`FEAT-004`)
* **Inputs:**
  * Equipment Selector (`<Select>` showing `requires_pi_approval` policy label).
  * Start Date/Time & End Date/Time (`<input type="datetime-local" />` with `tabular-nums` and explicit UTC/local timezone helper label).
  * Research Purpose (`<Textarea minLength={10} maxLength={500} />` with live character counter).
* **GiST Conflict Handling (`SQLSTATE 23P01`):**
  * When `createEquipmentBookingAction` returns `{ code: 'SLOT_CONFLICT' }`, render a persistent `<Alert variant="destructive" role="alert">` directly above the submit button displaying the conflicting time window without clearing the user's typed `purpose` field.

---

## 5. Accessibility & Responsive Design Checklist (`design/ACCESSIBILITY.md` Gate)

1. **Keyboard Navigation:** Every interactive control (`Button`, `Select`, `Dialog`, `Tabs`) must display a high-visibility `2px` focus ring (`focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2`).
2. **Touch Target Minimums:** On mobile viewports (`< 640px`), all interactive buttons, filter controls, and navigation links must maintain a minimum hit area of `44px × 44px` (`min-h-11`).
3. **Form Association:** Every `<Input>`, `<Select>`, and `<Textarea>` must have a programmatic `<Label htmlFor="{id}">`. Validation errors must attach `aria-invalid="true"` to the input and reference the error message container ID via `aria-describedby="{id}-error"`.
4. **Automated Gate:** Every route must pass `await new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa']).analyze()` with `violations.length === 0`.

