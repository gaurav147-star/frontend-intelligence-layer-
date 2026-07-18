# World-Class Frontend Design Standards (DESIGN.md)

This document defines the universal visual and interaction standards for styling, layouts, accessibility, and user experience. Apply these principles across all frameworks, templates, and styling engines (Tailwind, CSS Modules, Styled Components, SCSS, or Vanilla CSS).

---

## 1. Typography & Font Stack
*   **System Font Stack**: Standardize on a modern, high-contrast system font family stack to ensure pages look premium without external network font payloads:
    ```css
    font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
    ```
*   **Standard Typographic Scale**: Use this mathematical scale to maintain proportional hierarchy across components:
    - **12px / 0.75rem** (line-height: `1rem` / Tailwind `text-xs leading-4` / CSS `var(--text-xs)`) - Captions, helper texts, metadata.
    - **14px / 0.875rem** (line-height: `1.25rem` / Tailwind `text-sm leading-5` / CSS `var(--text-sm)`) - Buttons, form labels, secondary body copy.
    - **16px / 1rem** (line-height: `1.5rem` / Tailwind `text-base leading-6` / CSS `var(--text-base)`) - Default body copy.
    - **18px / 1.125rem** (line-height: `1.75rem` / Tailwind `text-lg leading-7` / CSS `var(--text-lg)`) - Small headers, card titles.
    - **20px / 1.25rem** (line-height: `1.75rem` / Tailwind `text-xl leading-7` / CSS `var(--text-xl)`) - Medium headers, section headers.
    - **24px / 1.5rem** (line-height: `2rem` / Tailwind `text-2xl leading-8` / CSS `var(--text-2xl)`) - Large headers, modal titles.
    - **30px / 1.875rem** (line-height: `2.25rem` / Tailwind `text-3xl leading-9` / CSS `var(--text-3xl)`) - Hero and page title displays.
*   **Reading Length**: Limit reading paragraph block width to a maximum of `65ch` (characters per line) for optimal reading density.

---

## 2. Spacing, Rhythm & Layout Stability
*   **Consistent Spacing Scale**: All padding, margins, borders, and gaps must align to the 8px spatial grid:
    - **4px** = `0.25rem` (Tailwind `1` / CSS variable `var(--space-1)`)
    - **8px** = `0.5rem` (Tailwind `2` / CSS variable `var(--space-2)`)
    - **12px** = `0.75rem` (Tailwind `3` / CSS variable `var(--space-3)`)
    - **16px** = `1rem` (Tailwind `4` / CSS variable `var(--space-4)`)
    - **24px** = `1.5rem` (Tailwind `6` / CSS variable `var(--space-6)`)
    - **32px** = `2rem` (Tailwind `8` / CSS variable `var(--space-8)`)
    - **48px** = `3rem` (Tailwind `12` / CSS variable `var(--space-12)`)
    - **64px** = `4rem` (Tailwind `16` / CSS variable `var(--space-16)`)
*   **Spacing Adaptability**: When building layouts with internationalization support (RTL/LTR), prefer logical properties (`padding-inline-start`, `margin-block-end` or Tailwind `ps-`, `pe-`, `pb-`) over physical counterparts (`padding-left`, `margin-right`).
*   **Cumulative Layout Shift (CLS) Prevention**:
    - Media, images, and embeds **must** have explicit width, height, or aspect ratio attributes.
    - Skeletons and loading containers **must** match the physical aspect-ratio and heights of the success-state components to prevent jumpy renderings.
*   **Page Container Width**: Center main page content using responsive max-widths (e.g., Tailwind `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8` or `max-width: 1280px`).

---

## 3. Color, Contrast & Dark Mode
*   **Semantic Color Tokens**: Do not hardcode static Hex values. Map all styles to CSS custom properties (variables) to enable instant dark mode support and theme consistency:
    ```css
    /* Default Semantic Color Scheme (Light Mode) */
    :root {
      --bg-page: #ffffff;
      --bg-card: #f8fafc;
      --bg-elevated: #f1f5f9;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #94a3b8;
      --border-muted: rgba(0, 0, 0, 0.08);

      --color-primary: #3b82f6;
      --color-primary-hover: #2563eb;
      --color-success: #10b981;
      --color-warning: #f59e0b;
      --color-error: #ef4444;
    }

    /* Dark Mode Theme overrides (when .dark class is active on root) */
    .dark {
      --bg-page: #0f172a;
      --bg-card: #1e293b;
      --bg-elevated: #334155;
      --text-primary: #f8fafc;
      --text-secondary: #cbd5e1;
      --text-muted: #64748b;
      --border-muted: rgba(255, 255, 255, 0.08);

      --color-primary: #60a5fa;
      --color-primary-hover: #3b82f6;
      --color-success: #34d399;
      --color-warning: #fbbf24;
      --color-error: #f87171;
    }
    ```
*   **Contrast (WCAG 2.2 AA Compliance)**:
    - Normal text must have at least a **4.5:1** contrast ratio; large text (>= 24px) at least **3:1**.
    - Active focus rings must have at least a **3:1** ratio against their adjacent backgrounds. Never set `outline: none` without a high-contrast focus replacement.
*   **Dark Mode Structure**: Enable dark mode styling using the `.dark` class selector or modern CSS media queries (`@media (prefers-color-scheme: dark)`). Never mix custom local theme calculations with global system classes.

---

## 4. UI Shells & Dynamic Blueprints

### A. Responsive SaaS Dashboard Layout
*   **Desktop Shell**: Lock the body scroll to prevent double navigation headers:
    - *Root Container*: `h-screen overflow-hidden flex`.
    - *Sidebar Navigation*: `w-64 h-full flex flex-col flex-shrink-0 overflow-y-auto border-e`.
    - *Content Panel*: `flex-1 h-full flex flex-col overflow-hidden`.
    - *Content Body*: `flex-1 overflow-y-auto p-6` (the *only* element allowed to scroll main pages).
*   **Mobile Adaptability & Toggle Logic**:
    - Viewports < 768px **must** hide the sidebar using off-canvas positioning (`transform -translate-x-full fixed z-40 transition-transform duration-200`).
    - The main content body header **must** render a visible, accessible hamburger toggle button (`<button aria-expanded="false" aria-label="Toggle Navigation">`) to sliding-toggle the active sidebar class (`translate-x-0`). Clicking outside the drawer sidebar must close it.

---

## 5. Component Styling Specifications

### A. Buttons & Click Targets
*   **Visual Hierarchy**:
    - *Primary*: Solid theme block with high-contrast text. Reserved for primary actions.
    - *Secondary*: Light background or thin border for secondary operations.
    - *Tertiary*: Text-only, shifting backgrounds on hover. Used for auxiliary/cancel utilities.
*   **Tap Targets**: Click targets must be at least **44x44px** on touch viewports, separated by at least **8px** gap from adjacent targets to prevent misclicks.
*   **Button States**: Every button must implement five distinct interactive states:
    1. *Default*: Static design.
    2. *Hover*: 10% dark/light background adjustment with cursor-pointer.
    3. *Focus-Visible*: Clear outline ring offset by 2px from button edge.
    4. *Active*: Subtle scale down (`scale(0.98)`) and slightly deeper background.
    5. *Disabled*: Opacity set to 50%, pointer events disabled, cursor not-allowed.
*   **Mobile Hover Safety**: Hover style transitions must be wrapped inside touch-safe hover media queries (e.g., `@media (hover: hover)` or Tailwind `hover:` variants) to prevent persistent sticky-hover highlights after tapping elements on touch screens.

### B. Forms & Inputs
*   **Vertical Rhythm**: Use single-column layouts for input fields to support natural vertical eye movement.
*   **Labels & Validation Errors**:
    - Input fields must have visible, programmatically linked labels. Do not substitute placeholder text for labels.
    - Contextual errors must render immediately below input bounds, formatted in red/destructive text, linked via `aria-describedby` to the field.
*   **Input States**: Focus must trigger high-contrast borders (e.g. `ring-2 ring-primary`). Inputs must clear hover states on touch viewports.

### C. Modals, Popovers & Drawers
*   **z-Index & Stacking Contexts**: Avoid high hardcoded z-index values. Manage overlay stacking contexts cleanly. Use framework portal patterns (rendering overlays outside the main DOM tree) or logical layering order rather than escalating z-index competition.
*   **Accessibility (Focus Trapping)**: Modals **must** trap focus. When active, hitting `Tab` must cycle focus solely within the modal's inputs. Modals **must** close when clicking the overlay or pressing the `Escape` key, resetting focus to the original button that launched the modal.

### D. Tables & Data Grids
*   **Alignment & Wrap**:
    - Left-align text columns.
    - Right-align currency and numeric headers/fields.
    - Center short tags, dates, and menu dots.
    - Always wrap tables in scrollable panels (`overflow-x-auto`) to prevent layout clipping on mobile screens.
*   **Breadcrumbs & Pagination**:
    - Breadcrumbs must use standard separator chars (e.g., `/` or `>`) wrapped in `aria-hidden="true"`, with the current page marked with `aria-current="page"`.
    - Data tables must provide a bottom pagination bar with clickable previous/next buttons and active status tags (e.g., "Showing 1 to 10 of 100").

### E. Cards & Containers
*   **Margins & Curves**: Apply consistent padding (16px to 24px) inside cards. Use smooth rounded corners (`rounded-lg` / `8px` or `rounded-xl` / `12px`) and soft diffuse shadows (`shadow-sm`) instead of harsh dark shadows or heavy borders.


---

## 6. Skeletons, Placeholders & Micro-Animations
*   **Skeletons**: Match skeleton layouts exactly to target success states. Skeletons must animate using subtle pulse effects (opacity shifting between `0.4` and `1.0` every 1.5s).
*   **Inline SVG Placeholders**: Do not use third-party image URLs for user avatars or empty states. Use inline SVGs with grey backgrounds and default geometric icons to ensure layout stability:
    ```xml
    <svg width="40" height="40" viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg">
       <rect width="40" height="40" fill="#E2E8F0"/>
       <!-- default geometric placeholder details -->
    </svg>
    ```
*   **Micro-Animations**: All interactive transitions (e.g., button color hover, dropdown slide) must hover between `100ms` and `200ms` with `ease-out` transition curves. Avoid long, distracting decorative animations.
*   **Toasts**: Stack up to 3 active cards at a time. Positions: top-right on desktop, bottom-center on mobile. Auto-dismiss after 4000ms, provide a close button, and announce using `aria-live="polite"`.
*   **Media & Image Performance**: Prevent layout shifts by specifying explicit width/height dimensions or `aspect-ratio` rules for all media assets. Apply `loading="lazy"` on all off-screen images, and use modern formats (WebP, AVIF) or responsive `srcset` lists to optimize performance.

---

## 7. Developer Extension & Customization Hooks
*   **Custom Design Tokens**: Override or extend these guidelines to match your project's custom design systems. Define your variables, CSS custom properties, or Tailwind theme configs here so the AI respects your exact spacing, typography, and color tokens:
    ```css
    /* Add active project token configuration below */
    :root {
      /* Theme Color Tokens */
      --bg-page: #ffffff;
      --bg-card: #f8fafc;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --border-muted: rgba(0,0,0,0.08);

      /* Typography Scale Overrides */
      --font-sans: system-ui, sans-serif;

      /* Spacing Scale Overrides (8px Grid Alignment) */
      --space-1: 4px;
      --space-2: 8px;
      --space-3: 12px;
      --space-4: 16px;
    }
    ```
