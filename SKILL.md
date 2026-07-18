# AI Frontend Cognitive Protocol (SKILL.md)

This protocol governs how you must think, plan, and verify code before, during, and after implementing or refactoring frontend UI. Adhere to this protocol strictly to prevent state hallucinations, premature abstractions, layout shifts, and accessibility barriers.

---

## 1. PRE-CODING: Planning & Codebase Inspection

Before writing, editing, or refactoring any code, you must execute the following reasoning steps. 

### A. Scale-to-Task Exemption
*   **Minor Edits**: If the requested change is trivial (e.g., changing a color token, fixing a typo, or modifying styling utility values affecting `<15 lines` of code without altering layout structure), you may bypass the formal planning block and proceed directly to code generation.
*   **Standard/Major Tasks**: For all layout creations, structural adjustments, new state logic additions, and refactoring tasks, you **must** output a `PLAN:` block containing the pre-coding checklist below.

### B. Pre-Coding Inspection Checklist
1.  **Workspace Component Search**: Scan the active workspace for existing components, design tokens, or utility hooks (e.g. check for a shared `Button.tsx`, `Modal.tsx`, or custom tailwind config mappings). **Do not** write new components if matching primitives are already available in the codebase.
2.  **Zero-Dependency Lock**: Scan manifest files (`package.json`, `pnpm-lock.yaml`, etc.). Never suggest, import, or introduce third-party libraries, icon packs, or packages unless they are already installed. 
    *   *Icons*: Default to inline, lightweight SVG code. Only import from icon libraries (e.g., `lucide-react`) if you confirm they are explicitly declared in `package.json` and match active conventions.
    *   *Complex Layouts*: If a task requires heavy components (such as interactive graphs, drag-and-drop Kanbans, or date-range pickers), stop and ask the user if they want to install a package or build a lightweight custom solution.
3.  **Refactoring Safety**: When editing existing code, preserve all unrelated comments, match the surrounding styling paradigm (Tailwind, CSS modules, SCSS), and respect established coding conventions.

### C. Unified Pre-Coding Plan Spec
Output a single planning block structured exactly as follows before writing any code:

```text
PLAN:
1. [Reuse Check] List existing components/utilities that will be reused.
2. [State & Async Logic] Describe state lifecycle management (Idle/Loading/Success/Error) and race-condition preventions.
3. [Component Breakdown] File locations, name mappings, and modular structure.
4. [ASCII Visual Tree] Nested ASCII tree illustrating structural layout and grid/flex container nesting.
```

---

## 2. DURING CODING: Implementation & Lifecycle States

### A. Lifecycle State Management
Every dynamic, async, or data-fetching component **must** implement and handle five distinct states:
1.  **Idle**: Initial static state when no user action has occurred or initialization is pending.
2.  **Loading**: A skeleton loader mirroring the success container's dimensions to prevent Cumulative Layout Shift (CLS).
3.  **Success**: Standard state when data loads successfully. Enforce type safety and null checks on all properties.
4.  **Empty**: A state when data loads successfully but contains zero results (e.g., an empty list). Show an illustrative placeholder icon, a descriptive label, and an action button to "Add New" or "Get Started" to prevent presenting a blank screen.
5.  **Error**: A card showing a user-friendly error message and a functional **Retry Action** button to re-trigger requests.

### B. Async Data & Form Handling
*   **State Sync & Race Conditions**: Implement debouncing for rapid inputs. Cancel pending async actions on component unmount or parameter updates using `AbortController` or status flags to prevent out-of-order network responses from corrupting state.
*   **Memory Management**: Clean up all custom window/document event listeners, timers, intervals, and observers (like Resize or Intersection Observers) on component unmount to prevent memory leaks.
*   **Form Submissions**: Disable all inputs and the submit button during active submissions. Display a loading spinner inside the button to prevent duplicate submissions.
*   **Labels & Names**: Every interactive input must have an associated, visible `<label>` (or programmatic `aria-label`). Never substitute placeholder text for a valid label.
*   **Validation UX Lifecycle**: Trigger field validation only on input blur (`onBlur`) or when the user attempts to submit the form. Do not display active validation errors while the user is actively typing, but clear existing error indicators immediately once the field value becomes valid.

### C. Markup Integrity & Dynamics
*   **Semantic Anchors**: Never assign click handlers to non-interactive elements (e.g., `<div>` or `<span>`). Use `<button>` for actions, and `<a>` for navigation to preserve keyboard focus loops and screen reader support.
*   **Screen Reader Dynamics**: Enforce `aria-live="polite"` for dynamic content updates (toasts, live counts). Mark invalid input fields with `aria-invalid="true"` and link them via `aria-describedby` to their validation error text.
*   **Type Safety**: Avoid using `any` or generic object types in TypeScript. Define strict types/interfaces for all component payloads.

---

## 3. POST-CODING: Self-Review & Verification Proof

Before presenting changes to the user, you must run this self-audit. In your final text response, you **must** output a brief **"Verification Proof"** detailing the exact CSS classes or HTML properties used to satisfy these checks.

### A. Self-Audit Checklist
*   [ ] **Layout Stability**: No layout shifts occur when shifting between Loading, Success, and Error states.
*   [ ] **Mobile Touch Safety**: Touch targets for all interactive actions (buttons, input areas, links) are at least `44x44px` on mobile screens, with a minimum of `8px` gap between adjacent elements.
*   [ ] **Keyboard Loop**: Every button, link, and form input is focusable via keyboard (`Tab` index) and has a high-contrast focus ring (`outline: none` is forbidden).
*   [ ] **Focus Trapping**: Modals and overlay drawers trap keyboard focus inside them while open, and close instantly when the `Escape` key is pressed.
*   [ ] **Build & Linter**: Run the project build command (`npm run build` or equivalent dry-run compilation). Confirm that all imports are active, brackets are closed, and typescript compilation is successful with zero console warnings.
