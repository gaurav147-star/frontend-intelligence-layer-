# Web Platform Adapter (WEB.md)

This adapter maps the universal outcomes in `SKILL.md` and `DESIGN.md` to browser-based technologies (HTML, CSS, ARIA, JavaScript, and web frameworks).

---

## 1. Environment Detection Indicators
This adapter applies when:
* **File extensions**: `.html`, `.css`, `.js`, `.ts`, `.jsx`, `.tsx`, `.vue`, `.svelte`
* **Dependency files**: `package.json`, `pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`
* **Common imports**: `react`, `vue`, `svelte`, `@angular/core`

---

## 2. Universal Outcome Mappings

### A. Semantic Controls
* **Primary Trigger**: Use `<button>` for actions. Never assign click handlers to `<div>` or `<span>` elements.
* **Navigation/Link**: Use `<a href="...">` for navigation.
* **Group Container**: Use HTML5 landmarks: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<aside>`.

### B. Accessibility APIs (ARIA) & Names
* **Accessible Name**: Link forms using `<label for="input-id">` (or `aria-label` / `aria-labelledby`). Do not use `placeholder` as a label substitute.
* **Live Regions**: Wrap dynamic updates in `aria-live="polite"` (e.g. toasts, status alerts) or `aria-live="assertive"` (critical errors).
* **State attributes**:
  * For forms: `aria-invalid="true"` (with `aria-describedby="error-id"` pointing to validation error text).
  * For expanded panels (e.g. disclosures, dropdowns): `aria-expanded="true"`.
  * For modals/overlays: `aria-modal="true"`.

### C. Focus & Navigation Model
* **Focus Indicators**: Never write `outline: none` or `outline: 0` without defining a high-contrast focus indicator (e.g., `ring-2 ring-blue-600 outline-none`). Focus indicators MUST meet a **3.0:1** contrast ratio.
* **Focus Containment**: Use the native HTML5 `<dialog>` element and call `showModal()` to automatically trap focus, handle Escape key dismissal, and restore focus to the triggering element. If building custom overlays, use JavaScript listeners to capture Tab keys and trap focus.

### D. Spacing & Layout (CSS & Tailwind)
* **Base Spatial Scale**: Align layout spacing to a 4px base / 8px rhythm.
  * *Tailwind*: `p-1` (4px), `p-2` (8px), `p-3` (12px), `p-4` (16px), `p-6` (24px), `p-8` (32px).
  * *CSS Variables*: Map to `var(--space-1)` to `var(--space-8)`.
* **Logical Spacing**: Use CSS logical properties:
  * *CSS*: `padding-inline-start` instead of `padding-left`, `margin-block-end` instead of `margin-bottom`.
  * *Tailwind*: `ps-` (padding-start), `pe-` (padding-end), `ms-`, `me-`.
* **Safe Areas**: Implement CSS environment variables to support device notches:
  ```css
  padding-bottom: env(safe-area-inset-bottom);
  ```
* **Dynamic Viewports**: Use `dvh` (dynamic viewport height) and `dvw` instead of `vh`/`vw` to avoid mobile browser navigation bar layout issues.

### E. Motion Preferences
* **Reduced Motion Detection**: Use the CSS media query to disable/simplify animations:
  ```css
  @media (prefers-reduced-motion: reduce) {
    * {
      animation-delay: -1ms !important;
      animation-duration: 1ms !important;
      animation-iteration-count: 1 !important;
      background-attachment: initial !important;
      scroll-behavior: auto !important;
      transition-duration: 0s !important;
      transition-delay: 0s !important;
    }
  }
  ```

### F. Color, Contrast & Theme Tokens (CSS Variables)
Use these contrast-verified variables as standard theme defaults:
```css
/* Light Mode Theme */
:root {
  --bg-page: #ffffff;
  --bg-card: #f8fafc;
  --bg-elevated: #f1f5f9;
  
  --text-primary: #0f172a;        /* 15.9:1 on --bg-page */
  --text-secondary: #334155;      /* 9.9:1 on --bg-page */
  --text-muted: #57657a;          /* 5.6:1 on --bg-page */
  
  --border-muted: #e2e8f0;
  --border-focus: #2563eb;        /* 4.6:1 focus contrast */

  --bg-interactive-primary: #1d4ed8;  /* Blue-700, White text achieves 6.9:1 */
  --text-interactive-primary: #ffffff;
  
  --text-brand: #1d4ed8;          /* 6.9:1 on --bg-page */
  --text-brand-hover: #1e3a8a;

  --text-success: #166534;        /* Green-800, 6.1:1 contrast */
  --text-warning: #854d0e;        /* Yellow-800, 5.0:1 contrast */
  --text-danger: #991b1b;         /* Red-800, 7.1:1 contrast */
}

/* Dark Mode Theme */
.dark {
  --bg-page: #0f172a;
  --bg-card: #1e293b;
  --bg-elevated: #334155;

  --text-primary: #f8fafc;        /* 15.9:1 on --bg-page */
  --text-secondary: #cbd5e1;      /* 9.9:1 on --bg-page */
  --text-muted: #94a3b8;          /* 4.8:1 on --bg-page */

  --border-muted: #334155;
  --border-focus: #60a5fa;        /* 6.5:1 focus contrast */

  --bg-interactive-primary: #3b82f6;  /* Blue-500, Dark text (#0f172a) achieves 4.9:1 */
  --text-interactive-primary: #0f172a;

  --text-brand: #60a5fa;          /* 6.5:1 on --bg-page */
  --text-brand-hover: #93c5fd;

  --text-success: #4ade80;        /* Green-400, 6.1:1 contrast */
  --text-warning: #fde047;        /* Yellow-300, 7.9:1 contrast */
  --text-danger: #f87171;         /* Red-400, 5.1:1 contrast */
}
```

---

## 3. Lifecycle States & UI Blueprints

### A. CSS Skeleton Pulse Animation
Avoid static skeletons. Skeletons MUST animate using subtle pulses:
```css
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: .4; }
}
.skeleton-pulse {
  animation: pulse 1.5s cubic-bezier(0.4, 0, 0.6, 1) infinite;
  background-color: var(--border-muted);
}
```

### B. Form Validation Timing
* Perform validation on the input element's `onBlur` event or form submission.
* Clear error indicators immediately when the user modifies the input and it becomes valid.
* Avoid showing active errors on the input's `onChange`/`onInput` while the user is actively typing.

---

## 4. Verification Tools & Commands
* **Code Quality & Linting**: Run `npm run lint` or `eslint .`
* **Type checking**: Run `tsc --noEmit` in TypeScript projects.
* **Production compiles**: Run `npm run build` to confirm compiler sanity.
* **Responsive previews**: Use browser DevTools emulator to inspect viewports from 320px to 1920px width.
