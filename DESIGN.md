# Frontend Design & Interaction Standards (DESIGN.md)

This document defines visual, layout, and interaction standards for styling, responsive layouts, accessibility, and user experience. Apply these principles across all platforms and styling engines (Tailwind CSS, CSS Modules, Styled Components, SCSS, or Vanilla CSS).

## 1. Precedence & Adaptability

* **Precedence**: An existing project design system, component library, or style guide always takes precedence over this document.
* **Fallback Role**: The styles, tokens, and layouts defined here serve as baseline requirements and examples when no project-specific system exists. Do not overwrite or deviate from active project tokens.

---

## 2. Typography & Typography Scales

* **System Font Stack**: Prioritize modern, high-contrast system fonts to prevent layout shifts and eliminate external network font dependencies:
  ```css
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
  ```
* **Standard Typography Scale**: Align fonts to a proportional scale to maintain clear hierarchy:
  - **12px / 0.75rem** (line-height: `1rem` / Tailwind `text-xs leading-4` / CSS `var(--text-xs)`) - Captions, helper texts, secondary labels.
  - **14px / 0.875rem** (line-height: `1.25rem` / Tailwind `text-sm leading-5` / CSS `var(--text-sm)`) - Buttons, form input labels, secondary body copy.
  - **16px / 1rem** (line-height: `1.5rem` / Tailwind `text-base leading-6` / CSS `var(--text-base)`) - Default body copy.
  - **18px / 1.125rem** (line-height: `1.75rem` / Tailwind `text-lg leading-7` / CSS `var(--text-lg)`) - Small headings, card titles.
  - **20px / 1.25rem** (line-height: `1.75rem` / Tailwind `text-xl leading-7` / CSS `var(--text-xl)`) - Medium headings, section titles.
  - **24px / 1.5rem** (line-height: `2rem` / Tailwind `text-2xl leading-8` / CSS `var(--text-2xl)`) - Large headings, dialog/modal titles.
  - **30px / 1.875rem** (line-height: `2.25rem` / Tailwind `text-3xl leading-9` / CSS `var(--text-3xl)`) - Hero page displays.
* **Line Width**: Restrict paragraph block width to a maximum of `65ch` (characters per line) for optimal reading comfort.

---

## 3. Spacing, Rhythm & Layout

* **Base Spatial Scale**: Align all layout dimensions, gaps, margins, and padding to a 4px base scale to establish consistent spatial rhythm:
  - **4px** = `0.25rem` (Tailwind `1` / CSS variable `var(--space-1)`)
  - **8px** = `0.5rem` (Tailwind `2` / CSS variable `var(--space-2)`)
  - **12px** = `0.75rem` (Tailwind `3` / CSS variable `var(--space-3)`)
  - **16px** = `1rem` (Tailwind `4` / CSS variable `var(--space-4)`)
  - **24px** = `1.5rem` (Tailwind `6` / CSS variable `var(--space-6)`)
  - **32px** = `2rem` (Tailwind `8` / CSS variable `var(--space-8)`)
  - **48px** = `3rem` (Tailwind `12` / CSS variable `var(--space-12)`)
  - **64px** = `4rem` (Tailwind `16` / CSS variable `var(--space-16)`)
* **Spacing Adaptability**: Use logical properties (e.g. `padding-inline-start`, `margin-block-end` or Tailwind `ps-`, `pe-`, `pb-`) instead of physical directions (`padding-left`, `margin-right`) to support internationalization and RTL layout flow.
* **Layout Invariants**: Build responsive structures using flex wrap or content-driven grid configurations (e.g., `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`). Avoid hardcoding fixed heights or absolute coordinate systems that clip contents on narrow viewports or varying text lengths.

---

## 4. Color, Contrast & Theme Tokens

Literal colors (such as specific Hex or HSL codes) must remain confined to token definitions. Component styles must consume semantic tokens rather than static colors to guarantee support for light/dark mode overrides.

### A. Contrast-Verified Role Pairs (WCAG 2.2 AA Conformance)
Ensure contrast thresholds are met:
* Normal text (under 24px) requires at least **4.5:1** contrast.
* Large text (24px and above) or graphical/interactive elements require at least **3.0:1** contrast.
* Never use the same token for a background container and adjacent readable text without verifying contrast roles.

```css
/* Semantic Theme Configuration */
:root {
  /* Surface & Page Backgrounds */
  --bg-page: #ffffff;
  --bg-card: #f8fafc;
  --bg-elevated: #f1f5f9;

  /* Text (On Light Surfaces) */
  --text-primary: #0f172a;        /* 15.9:1 on --bg-page */
  --text-secondary: #334155;      /* 9.9:1 on --bg-page */
  --text-muted: #57657a;          /* 5.6:1 on --bg-page */

  /* Borders */
  --border-muted: #e2e8f0;
  --border-focus: #2563eb;        /* 4.6:1 focus contrast */

  /* Interactive Elements */
  --bg-interactive-primary: #1d4ed8;  /* Blue-700, White text achieves 6.9:1 */
  --text-interactive-primary: #ffffff;

  /* Links & Brand Accent Text */
  --text-brand: #1d4ed8;          /* 6.9:1 on --bg-page */
  --text-brand-hover: #1e3a8a;    /* Deeper contrast on hover */

  /* Status Tokens (Contrast Verified on White/Light Grey) */
  --text-success: #166534;        /* Green-800, 6.1:1 contrast */
  --text-warning: #854d0e;        /* Yellow-800, 5.0:1 contrast */
  --text-danger: #991b1b;         /* Red-800, 7.1:1 contrast */
}

/* Dark Mode Theme */
.dark {
  /* Surface & Page Backgrounds */
  --bg-page: #0f172a;
  --bg-card: #1e293b;
  --bg-elevated: #334155;

  /* Text (On Dark Surfaces) */
  --text-primary: #f8fafc;        /* 15.9:1 on --bg-page */
  --text-secondary: #cbd5e1;      /* 9.9:1 on --bg-page */
  --text-muted: #94a3b8;          /* 4.8:1 on --bg-page */

  /* Borders */
  --border-muted: #334155;
  --border-focus: #60a5fa;        /* 6.5:1 focus contrast */

  /* Interactive Elements */
  --bg-interactive-primary: #3b82f6;  /* Blue-500, Dark text (#0f172a) achieves 4.9:1 */
  --text-interactive-primary: #0f172a;

  /* Links & Brand Accent Text */
  --text-brand: #60a5fa;          /* 6.5:1 on --bg-page */
  --text-brand-hover: #93c5fd;    /* High contrast on hover */

  /* Status Tokens (Contrast Verified on Dark Page Background) */
  --text-success: #4ade80;        /* Green-400, 6.1:1 contrast */
  --text-warning: #fde047;        /* Yellow-300, 7.9:1 contrast */
  --text-danger: #f87171;         /* Red-400, 5.1:1 contrast */
}
```

---

## 5. UI Shells, Responsiveness & Viewports

* **Flexible Page Shells**: Avoid global body scroll locking as a default page-shell strategy. Let pages scroll naturally unless creating a dedicated single-page app or overlay experience.
* **Mobile & Touch Viewports**:
  - **Dynamic Units**: Use dynamic viewport units (e.g. `dvh`, `dvw`) or fallback padding to accommodate mobile browser navigation bars and virtual keyboards.
  - **Safe Areas**: Apply env variables (`safe-area-inset-top`, `safe-area-inset-bottom`, etc.) to prevent interactive content from being clipped by device notches.
  - **RTL Drawers**: Ensure drawer slides match text flow (slide from right in LTR, slide from left in RTL).
* **Breakpoints**: Establish fluid layout transitions. Rather than forcing device-specific rules, design breakpoints around when layout content breaks readability:
  - Mobile/Small screens: Single column.
  - Medium/Tablet screens: Balanced multi-column.
  - Large/Desktop screens: Multi-column content grids with centered max-widths (e.g., `1280px`).

---

## 6. Component Interaction Invariants

### A. Buttons & Tap Targets
* **Touch Targets**: All touch targets must be at least **44x44px** on touch-enabled viewports, separated by at least **8px** gap from adjacent targets to prevent misclicks.
* **Hover Media Query**: Wrap all interactive hover styles inside hover media queries (`@media (hover: hover)`) to prevent sticky hover states on mobile touch screens.
* **Feedback States**: Define clear transitions for active (`scale(0.98)` or similar subtle click indicator) and disabled states (`opacity: 0.5`, `pointer-events: none`).

### B. Modals, Dialogs & Drawers
* **Portal Rendering**: Render dialog overlays outside the local DOM hierarchy (e.g. using React portals or HTML5 native `<dialog>`) to prevent clipping and z-index issues.
* **Keyboard Navigation**: Focus must be trapped inside the modal when open. It must close instantly when the `Escape` key is pressed, returning focus to the trigger element that launched the dialogue.
* **Aria Attributes**: Include `role="dialog"`, `aria-modal="true"`, and a programmatic link to the modal title using `aria-labelledby`.

### C. Menus, Tabs & Disclosures
* **Tabs**: Associate triggers with panels using `aria-controls` and `aria-selected`. Support keyboard arrow key navigation to switch tabs.
* **Tooltips**: Trigger tooltips only on keyboard focus or mouse hover. Tooltips must be readable by screen readers via `aria-describedby` and never contain actionable interactive elements.
* **Comboboxes**: Ensure that dynamic dropdown suggestions are keyboard-accessible (arrows to select, Enter to confirm) and communicate selection changes via `aria-live` or listbox focus indicators.

### D. Toasts & Notifications
* **Urgency & Dismissal**: Never auto-dismiss critical, high-urgency, or actionable toasts (e.g., network errors, transaction failures). Provide a visible, keyboard-accessible close button for all toasts.
* **Quantity Limits**: Limit stacked toast views to a maximum of 3 concurrent instances to avoid layout clutter.

---

## 7. Accessibility Invariants (a11y)

* **Landmarks & Hierarchy**: Structure documents using semantic HTML elements (`<header>`, `<main>`, `<nav>`, `<footer>`). Ensure only one `<h1>` exists per page, and maintain a strict nested heading hierarchy (`h1` $\rightarrow$ `h2` $\rightarrow$ `h3`).
* **Keyboard Navigation**:
  - Implement a visible "Skip to Main Content" link at the top of the document for keyboard-only users.
  - Interactive controls must have a visible, high-contrast focus indicator (`outline` or focus ring replacement) with at least **3.0:1** contrast.
* **Form Inputs**: Make input labels explicit. If labels must be visually hidden, use a CSS `.sr-only` (screen-reader only) class or `aria-label` attribute. Include `autocomplete` properties and correct `inputmode` values (e.g. `numeric` for codes, `email` for addresses) to simplify interactions.
* **Tables**: Standardize tabular data with `<caption>` elements and explicitly link header rows using `scope="col"` and `scope="row"`. Provide responsive grid lists as alternatives for tables on narrow screen widths.
* **Media & Performance**:
  - Always respect `prefers-reduced-motion` queries by disabling or simplifying complex transitions/animations (including skeleton pulse animations).
  - Explicitly define `aspect-ratio` or `width`/`height` attributes on all image or media items to prevent layout shifts.
