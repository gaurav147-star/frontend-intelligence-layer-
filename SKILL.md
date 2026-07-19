# AI Frontend Cognitive Protocol (SKILL.md)

This protocol governs the planning, implementation, and verification of user interfaces, styling, and frontend logic. Adhere to these guidelines to ensure structural stability, accessibility, and high performance without introducing premature abstractions or unnecessary dependencies.

## 1. Applicability & Precedence

* **Scope**: This protocol applies to all frontend styling, component construction, and state lifecycle decisions.
* **Precedence**: Existing project requirements, design tokens, components, and patterns always take precedence unless they create a clear accessibility or correctness failure.

---

## 2. PRE-CODING: Planning & Inspection

Before writing, editing, or refactoring any frontend code, evaluate the task's risk profile and inspect the workspace environment.

### A. Task-Risk Guidance & Planning Thresholds
* **Low Risk / Simple Tweaks**: Trivial changes that do not alter layout structure, introduce new state logic, or add asynchronous tasks (e.g., updating a color class, fixing typos, editing a margin value) are exempt from formal planning. You may proceed directly to code changes.
* **Standard / High Risk**: Complex layouts, component construction, new asynchronous actions, validation flows, and refactoring tasks require a concise implementation plan before writing code.
  * **Planning Format**: Write a brief, private outline of:
    1. Reused components and tokens.
    2. State variables and data lifecycle.
    3. Structural layout changes.
  * **ASCII Trees**: Only include an ASCII layout tree if it clarifies a genuinely complex layout (e.g., multi-column dashboard, complex flex/grid nestings). A fixed `PLAN:` block or public chain-of-thought is not required for simple tasks.

### B. Environment & Dependency Inspection
1. **Existing Patterns & Primitives**: Search the codebase for existing reusable components, utilities, custom hooks, or styles (e.g., button primitives, form handlers, config file tokens). Avoid creating redundant duplicates.
2. **Zero-Dependency Lock**: Never suggest, import, or introduce third-party libraries, icon packs, or packages unless they are already present in project manifests (`package.json`, `pnpm-lock.yaml`, etc.).
   * *Icons*: Use lightweight inline SVGs. Only import from icon libraries (e.g., `lucide-react`) if they are already declared and active in the project.
   * *Complex widgets*: If a task requests complex widgets (e.g., data visualizations, drag-and-drop elements), present the tradeoff between a lightweight custom implementation and installing a library to the user.
3. **Validation & Format Commands**: Check if formatting, linting, or compiler commands (such as TypeScript or ESLint checks) are configured in the workspace. Verify code using these commands rather than relying on self-attestation.

---

## 3. DURING CODING: Implementation & Lifecycle States

### A. State Applicability Matrix
Do not apply a single five-state model to every component. Select states appropriate for the component type:

| UI Pattern | Applicable States & Lifecycle Requirements |
| :--- | :--- |
| **Collection Query** | **Loading** (aspect-ratio matched skeletons) $\rightarrow$ **Success** (data display) OR **Empty** (clear illustration and action link) OR **Error** (clear message with Retry action). |
| **Mutation / Form** | **Idle** (interactive form) $\rightarrow$ **Submitting** (loading indicators, submission state lock) $\rightarrow$ **Success Feedback** OR **Error** (validation or server failures). |
| **Background Refresh** | **Active Content** (preserve stale content) $\rightarrow$ **Overlay/Indicator** (expose refresh state) $\rightarrow$ **Updated Content** (do not replace content with skeletons during background syncs). |
| **Streaming / Progressive UI** | **Partial Content** (render parts as they arrive) $\rightarrow$ **Interruption** (allow pause/resume/retry). |

### B. State & Interaction Best Practices
* **Skeletons**: Only use skeleton loaders when they improve perceived continuity and match the final component's geometry to prevent Cumulative Layout Shift (CLS).
* **Error Scopes**: Present errors at the correct level of granularity:
  * *Page-level failures*: Show a central error screen with a retry button.
  * *Section-level failures*: Show a localized card with individual retries.
  * *Form/Validation failures*: Show inline message blocks next to the affected inputs.
* **Controlled State & Debouncing**: Only debounce expensive operations or remote API requests (e.g., auto-suggest search queries). Do not debounce ordinary controlled form input state.
* **Submission Prevention**: Lock only the submitting actions and disable the submit button during active network requests. Do not disable every form field unless concurrent modifications will corrupt data.
* **Validation Timing**: Run validation on input blur (`onBlur`) or form submission. Do not show active errors while the user is actively typing, but clear validation errors immediately once the input meets criteria.
* **TypeScript Integrity**: *In TypeScript projects*, enforce type safety. Define explicit interfaces or types for all custom payloads and component props. Avoid using `any` or generic object types.

### C. Accessibility (a11y) & Markup
* **Semantic HTML**: Never assign click handlers to generic layouts (e.g., `<div>` or `<span>`). Use `<button>` for actions and `<a>` for navigation.
* **Live Regions**: Wrap dynamic updates (e.g., toasts, status alerts) in live regions (`aria-live`). Select politeness levels based on urgency (e.g., `aria-live="polite"` for background notifications, `aria-live="assertive"` for critical error alerts).
* **Form Accessibility**: Link all inputs to visible `<label>` elements or provide descriptive `aria-label` / `aria-labelledby` properties. Never use placeholder text as a substitute for labels. Mark invalid fields with `aria-invalid="true"` and associate them with their error text using `aria-describedby`.

---

## 4. POST-CODING: Audit & Verification

Before finalizing work, verify changes against actual behavior. Do not claim conformance through static code assertions alone.

### A. Verification Protocols
If browser testing or preview tools are available, test and document:
1. **Viewport Responsiveness**: Verify layouts under narrow (mobile) and wide (desktop) viewports.
2. **Keyboard Operation**: Tab through all interactive elements. Ensure logical focus order, high-contrast focus indicators (`outline` is visible), and that overlay/modal focus is trapped and restored correctly upon close.
3. **State Transitions**: Manually trigger and observe loading, success, empty, and error views.
4. **Zoom & Reflow**: Test content readability at 200% zoom and verify that horizontal scrolls do not break core page shells.
5. **Reduced Motion**: Verify that animations and transitions respect the user's `prefers-reduced-motion` settings.

### B. Defect Isolation
Distinguish pre-existing failures in the codebase from new regressions introduced by your edits. Report pre-existing issues to the user while ensuring your changes do not introduce new violations.
