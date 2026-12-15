# ACCESSIBILITY.md — NexusLab WCAG 2.1 Level AA Contract

## 1. Landmarks & Keyboard Traversal
- Every route renders a single `<main id="main-content">` preceded by an accessible skip-to-content link.
- Interactive controls display visible 2px focus rings (`focus-visible:ring-2 focus-visible:ring-ring`).
- Mobile navigation and touch targets enforce >= 44px x 44px (`min-h-11`).

## 2. Color Independence & Contrast
- Body text contrast >= 4.5:1 across light and dark `oklch()` tokens.
- Status badges (`published`, `under_review`, `draft`, `embargoed`, `pending`, `approved`) MUST pair an explicit Lucide icon + text label (never color alone).

## 3. Forms & Live Announcements
- Every `<Input>`, `<Select>`, and `<Textarea>` binds a programmatic `<Label htmlFor>`.
- Field errors attach `aria-invalid="true"` and link descriptions via `aria-describedby`.
- Async feedback (`Copy BibTeX`, GiST conflict banners) uses `aria-live="polite"` or `role="alert"`.

## 4. Automated Verification Gate
- Every public and dashboard route must pass `@axe-core/playwright` (`wcag2a`, `wcag2aa`, `wcag21aa`) with zero critical or serious violations.
