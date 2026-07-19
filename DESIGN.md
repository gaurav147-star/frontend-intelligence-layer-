# Universal Frontend Design & Interaction Standards (DESIGN.md)

This document defines platform-neutral design outcomes for visual hierarchy, interaction states, and accessibility across all user interface platforms (Web, Native Mobile, Desktop, and Embedded UIs).

---

## 1. Precedence & Customization

* **Project Precedence (MUST)**: Existing project-specific design systems, stylesheets, and platform conventions take precedence over this document.
* **Normative Role (SHOULD)**: The guidelines, layout patterns, and values below serve as fallback examples when no project-specific design system exists. Do not override or conflict with active project tokens.

---

## 2. Typography, Hierarchy & Spacing

### A. Readable Hierarchy
* **Scale Consistency (SHOULD)**: UI text **SHOULD** align to a proportional typographic scale. (EXAMPLE: 12px for captions, 14px for labels/secondary body, 16px for body, 18px–30px for headings).
* **Line Width (RECOMMENDATION)**: Multi-line reading blocks **SHOULD** limit line length to approximately 60–70 characters (or platform equivalent) to optimize readability.
* **Heading Hierarchy (FORMAL CONFORMANCE)**: Document structures **MUST** follow a logical, sequential hierarchy (e.g., Level 1 headings precede Level 2, which precede Level 3) to enable assistive technology navigation. Reusable components **MUST NOT** hardcode absolute heading levels that break parent page hierarchies.

### B. Spacing & Spatial Grid
* **Base Spatial Scale (RECOMMENDATION)**: Padding, margins, and gaps **SHOULD** align to a consistent spatial grid base (EXAMPLE: a 4px base scale with 8px rhythm where appropriate) to establish spatial rhythm.
* **Logical Spacing (RECOMMENDATION)**: Layout margins and padding **SHOULD** utilize logical/directional-agnostic properties (e.g. start/end inset rather than left/right margins) to support internationalization and RTL text flows.

---

## 3. Colors, Contrast & Interactive States

### A. Color & Contrast Rules
* **Contrast Compliance (FORMAL CONFORMANCE)**: Text and interactive elements **MUST** meet the following WCAG 2.2 AA contrast requirements against their adjacent backgrounds:
  * *Normal Text* (under 24px/18pt normal weight, or under 18.67px/14pt bold weight): Minimum **4.5:1** contrast ratio.
  * *Large Text* (at least 24px/18pt normal weight, or 18.67px/14pt bold weight): Minimum **3.0:1** contrast ratio.
  * *Graphical Objects & User Interface Components* (such as active borders, icons, focus rings, and selection states): Minimum **3.0:1** contrast ratio.
* **Color Independence (FORMAL CONFORMANCE)**: Color **MUST NOT** be used as the sole visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element. Include supporting labels, text statuses, or distinct icons.
* **High Contrast Modes (PLATFORM-SPECIFIC)**: Interfaces **SHOULD** detect and adapt to system-level forced-contrast or high-contrast theme preferences.

### B. Interactive States
For platforms utilizing pointers or keyboard focus, controls **MUST** support the following interactive states when applicable:
1. **Default**: Standard idle visual style.
2. **Hover (Pointers only)**: Subtle transition when a pointing device hovers. Hover styles **MUST** be wrapped in pointer-aware media queries to prevent persistent highlight stickiness on touch viewports.
3. **Focus**: High-contrast indicator (`>= 3.0:1` contrast) when selected via keyboard/direction keys. Focus indicators **MUST NOT** be disabled without a valid high-contrast replacement.
4. **Pressed/Active**: Temporary click/tap animation (EXAMPLE: a subtle scale down or depth adjustment) to confirm activation.
5. **Disabled**: Visual state (e.g., lower opacity) that indicates inactivity. Controls **MUST** map disabled states to native semantics so screen readers announce them.

---

## 4. Responsive & Adaptive Layouts

* **Fluid Containers (SHOULD)**: Screen layouts **SHOULD** scale dynamically based on screen size, aspect ratio, or viewport boundaries. Avoid fixed width/height bindings that clip text or trigger scroll conflicts on narrow screens.
* **Text Scaling & Reflow (FORMAL CONFORMANCE)**: Layout containers **MUST** allow text size scaling (up to 200% on web and native equivalent platform scaling) without clipping, overlapping, or losing content.
* **Safe Areas (FORMAL CONFORMANCE)**: Layouts **MUST** respect native platform safe-area bounds (such as device notches or virtual keyboards) to prevent overlaying critical interactive controls.

---

## 5. Overlay Interfaces (Modals, Dialogs & Toasts)

### A. Dialogs & Modals
* **Focus Containment (FORMAL CONFORMANCE)**: Modal interfaces **MUST** contain focus. When active, navigation keys **MUST NOT** allow focus to escape to background elements.
* **Dismissal Rules (FORMAL CONFORMANCE)**: Modals **MUST** offer a clear, accessible dismissal action. On platforms with a physical keyboard, pressing the Escape key **MUST** close the modal unless doing so results in data loss. Focus **MUST** be restored to the launcher control upon closing.
* **Overlay Layering (FORMAL CONFORMANCE)**: Overlays **MUST** render on top of all normal page contents. Manage stacking order dynamically using platform-native APIs rather than static competing integers.

### B. Status Messages & Toasts
* **Announcement (FORMAL CONFORMANCE)**: Toast messages **MUST** announce themselves via screen reader status updates without interrupting current focus.
* **Urgency & Persistence (FORMAL CONFORMANCE)**: High-urgency or actionable alerts (such as network failures or data errors) **MUST NOT** auto-dismiss. They **MUST** remain visible until manually dismissed by the user. Non-critical alerts **SHOULD** remain visible for at least 4–5 seconds to allow reading.

---

## 6. Common Widget Behaviors

* **Tabs (SHOULD)**: Tab controls **SHOULD** programmatically link triggers to panel containers. Directional key navigation (arrows) **SHOULD** switch active tabs within a group.
* **Tooltips (SHOULD)**: Tooltips **MUST NOT** contain interactive buttons or links. They **MUST** trigger only on hover or focus and be accessible to screen readers.
* **Disclosures (SHOULD)**: Toggle controls (e.g., accordions, dropdown triggers) **MUST** announce their expanded or collapsed status programmatically.
* **Comboboxes (FORMAL CONFORMANCE)**: Dynamic search-selection fields **MUST** provide keyboard-accessible navigation for suggested options, manage active selection programmatically, and clearly announce selection changes.
* **Actionable Tables (FORMAL CONFORMANCE)**: Tabular data grids **MUST** define column headers. Text columns **SHOULD** align left, numeric columns **SHOULD** align right, and tables on small viewports **MUST** provide a scrollable container or reflow structure.

---

## 7. Performance & Motion

* **Reduced Motion (FORMAL CONFORMANCE)**: All animations, transitions, and pulsing indicator loops **MUST** respect system-level prefers-reduced-motion preferences. Disable or simplify animations when this preference is active.
* **Layout Stability (FORMAL CONFORMANCE)**: Large visual assets (images, videos, dynamic widgets) **MUST** declare width, height, or aspect ratio parameters to prevent Cumulative Layout Shift (CLS) during load.
