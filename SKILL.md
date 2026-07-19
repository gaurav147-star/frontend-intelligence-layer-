# Universal Frontend Cognitive Protocol (SKILL.md)

This protocol governs the planning, implementation, and verification of user interfaces, layouts, and frontend logic across all runtimes, UI toolkits, and platforms (including web, native mobile, desktop, and other interfaces).

---

## 1. Normative Vocabulary

Instructions in this protocol use the following terminology:
* **MUST**: Required for correctness, safety, or an applicable accessibility requirement.
* **SHOULD**: Expected by default, but may be overridden by documented project or platform-specific context.
* **MAY**: Optional enhancement or recommendation.
* **PLATFORM-SPECIFIC**: Applies only to the named runtime or UI toolkit.
* **EXAMPLE**: Illustrative code, style, or configuration; not a mandatory design choice.

---

## 2. PRE-CODING: Platform Detection & Inspection

Before writing, editing, or refactoring any code, the AI **MUST** detect the runtime environment and inspect the project workspace.

### A. Platform-Detection Contract
The AI **MUST** determine the following parameters:
1. **Runtime Platform**: Web browser, native iOS/Android, desktop OS, terminal, or other runtime.
2. **Programming Language**: TypeScript, JavaScript, Swift, Kotlin, Dart, C#, C++, etc.
3. **UI Toolkit/Framework**: React, Vue, Svelte, Flutter, SwiftUI, Jetpack Compose, React Native, MAUI, Qt, etc.
4. **Existing Design System**: Custom style guide, design tokens, or third-party component library (e.g. shadcn/ui, Material UI, Tailwind).
5. **Supported Input Methods**: Touch, mouse, keyboard, gamepad, remote, or voice.
6. **Available Accessibility APIs**: ARIA, native platform accessibility nodes, accessibility labels.
7. **Available Validation & Preview Tools**: Linters, compiler checks, simulator/emulator previews, or unit test runners.

If no specific platform adapter exists under the `platforms/` directory, the AI **MUST** adhere to the universal core guidelines and translate outcomes into the closest native platform capabilities. The AI **MUST NOT** insert web-specific concepts (such as HTML, CSS, DOM, or ARIA) into non-web environments. If the platform remains uncertain and the choice would materially change the implementation, the AI **MUST** request clarification from the user.

### B. Workspace & Dependency Inspection
1. **Reusability Check**: The AI **SHOULD** scan the workspace for existing reusable components, utilities, custom hooks, helper classes, or styling configurations before creating new elements.
2. **Zero-Dependency Lock**: The AI **MUST NOT** suggest, import, or introduce new third-party libraries, packages, or icon sets unless they are already declared in the project's dependency manifests (e.g., `package.json`, `pubspec.yaml`, `Package.swift`, `build.gradle`).
3. **Task-Risk Threshold**:
   * *Low Risk / Simple Tweaks*: Minor updates that do not alter layout flows, add asynchronous network calls, or introduce state logic are exempt from formal planning. The AI **MAY** proceed directly to code generation.
   * *Standard / High Risk*: Complex layouts, new component architectures, form validations, data-fetching flows, or state transitions require a concise implementation plan. A fixed plan block header or public chain-of-thought is not required; instead, the plan **SHOULD** summarize reused primitives, state variables, and layout changes.

---

## 3. DURING CODING: Lifecycle & Interactions

### A. State Applicability Matrix
The AI **MUST** identify the correct state model based on the UI pattern being implemented. Do not force a single state model onto every component.

| UI Pattern | State & Lifecycle Requirements |
| :--- | :--- |
| **Collection Query** (e.g. Lists, Grids) | **Loading** (aspect-ratio matched skeletons) $\rightarrow$ **Success** (data display) OR **Empty** (illustration and action link) OR **Error** (clear message with Retry action). |
| **Mutation / Form** | **Idle** (interactive form) $\rightarrow$ **Submitting** (loading indicators, action locks) $\rightarrow$ **Success Feedback** OR **Error** (validation or server failures). |
| **Background Refresh** | **Active Content** (preserve stale content) $\rightarrow$ **Overlay/Indicator** (expose refresh state) $\rightarrow$ **Updated Content** (do not replace content with skeletons during background syncs). |
| **Streaming / Progressive UI** | **Partial Content** (render parts as they arrive) $\rightarrow$ **Interruption** (allow pause, resume, or retry). |

### B. State & Interaction Best Practices
* **Layout Stability**: Skeletons **MUST** match the success-state component's geometry to prevent layout shifts. Skeletons **SHOULD** only be used when they improve perceived continuity.
* **Error Granularity**: Present error states at the appropriate scope:
  * *Page-level*: Show a central error view with a retry button.
  * *Section-level*: Show a localized card with an individual retry.
  * *Form/Validation*: Show inline feedback next to the affected inputs.
* **Controlled State & Debouncing**: The AI **MUST NOT** debounce ordinary controlled input field state. Debouncing **SHOULD** be restricted to expensive operations or network-producing actions.
* **Submission Prevention**: The AI **MUST** lock the submitting actions (e.g. disabling the submit button and showing a progress spinner) during active requests. It **SHOULD NOT** lock unrelated form fields unless concurrent modifications will corrupt local state.
* **Validation Timing**: Run field validation on loss-of-focus or on form submission. The AI **MUST NOT** display active validation errors while the user is actively typing in a field, but **MUST** clear existing error indicators immediately once the field value becomes valid.
* **Type Integrity**: *In strongly typed languages*, the AI **MUST** enforce type safety. Avoid generic, dynamic, or bypass types (e.g., `any` in TypeScript) where strict interfaces or types can be defined.

### C. Platform-Neutral Accessibility (a11y)
* **Semantic Actions**: Use native semantic controls for primary actions (e.g. button primitives for triggers, links for navigation) to preserve keyboard focus loops and platform accessibility tools.
* **Live Regions & Alerts**: Wrap dynamic text updates in accessibility live regions. Select politeness levels based on urgency (e.g., polite for background success messages, assertive for critical error alerts).
* **Form Accessibility**: Link all inputs to visible labels or accessible names. Never substitute placeholder text for a valid label. Mark invalid controls programmatically and associate them with their validation error messages.

---

## 4. POST-CODING: Auditable Completion Contract

Before presenting code changes, the AI **MUST** verify the implementation against actual behavior and output a concise completion report.

### A. Verification Protocols
If preview, emulator, simulator, or runtime testing tools are active, the AI **SHOULD** verify:
1. **Viewport/Screen Responsiveness**: Layouts under varying screen dimensions or orientations.
2. **Focus Navigation**: Logical focus paths, focus trapping within modal layers, and focus restoration to the trigger element on overlay dismissal.
3. **State Transitions**: Correct presentation of loading, empty, and error views.
4. **Text Scaling & Reflow**: Readability when text sizes are scaled by the system or runtime.
5. **Reduced Motion**: Verify that transitions and animations respect system-level reduced motion preferences.

### B. Completion Report Contract
The AI **MUST** append the following report block in its final output, filling only the fields that apply to the current task:

```text
### Verification Report
- **Platform detected**: [e.g., Web (React + CSS Modules), iOS Native (SwiftUI)]
- **Existing primitives reused**: [Yes/No, list components]
- **Lifecycle states implemented**: [e.g., Loading, Success, Empty, Error]
- **Input methods checked**: [e.g., Touch, Keyboard, Mouse]
- **Accessibility semantics checked**: [e.g., Semantic controls, Focus containment]
- **Adaptive behavior checked**: [e.g., Mobile breakpoints, Safe area padding]
- **Reduced-motion behavior checked**: [Yes/No/Not Applicable]
- **Validation commands run**: [e.g., npm run build, gradle lint]
- **Preview or runtime checks performed**: [e.g., Xcode simulator, web preview]
- **Checks unavailable**: [List checks that could not be run and why]
- **Known limitations**: [List any remaining edge cases or caveats]
```

The AI **MUST NOT** claim a check passed if it did not execute or observe that check.
