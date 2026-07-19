# Frontend Intelligence Layer Remediation & Portability Plan

## Objective

Bring this repository materially in line with its original vision: a framework-agnostic, high-value intelligence layer that measurably improves AI-generated frontend work across browser, native mobile, desktop, and other UI platforms.

Core guidance remains concentrated in [SKILL.md](SKILL.md) and [DESIGN.md](DESIGN.md). Platform-specific mappings are isolated within the `platforms/` directory.

---

## Status: Complete & Ready for Release

The work plan below (incorporating the initial remediation findings F-01 through F-06, and the subsequent universal portability expansion) has been fully implemented, verified, and checked into the repository.

---

## Completed Work Plan

### F-01 — Repair Installation and Agent Activation
- Deleted legacy `.cursorrules` rules.
- Created [AGENTS.md](AGENTS.md) as a minimal activation adapter without duplicated rules.
- Documented explicit-prompt activation as the universal manual fallback.
- Replaced all placeholders with the actual repository path (`gaurav147-star/frontend-intelligence-layer-`).
- Provided non-destructive, file-specific `curl`/`wget` download commands in `README.md` with file-override warnings.

### F-02 — Rewrite `SKILL.md` as Contextual Decision Guidance
- Restructured `SKILL.md` as a platform-neutral cognitive workflow.
- Established a **Platform-Detection Contract** requiring agents to identify target runtime, language, and toolkits before coding.
- Replaced web-specific terminology with general UI lifecycle concepts.
- Created a **State Applicability Matrix** distinguishing collection queries, mutations/forms, background refreshes, and progressive UIs.
- Added an **Auditable Completion Contract** (verification report) to be outputted upon task completion.

### F-03 — Correct and Strengthen `DESIGN.md`
- Restructured `DESIGN.md` around universal layout, visual hierarchy, and accessibility outcomes.
- Defined formal WCAG 2.2 AA contrast conformance thresholds for normal text, large text, and interactive controls.
- Replaced the hardcoded, color-blind palette with contrast-verified CSS role pairs (detailed in the Web platform adapter).
- Mapped spacing to a base 4px grid / 8px spatial rhythm.
- Added platform-neutral guidelines for safe areas, text scaling reflow, modal focus trapping, and prefers-reduced-motion animation locks.

### F-04 — Simplify and Make Contributions Measurable
- Restricted [README.md](README.md) to essential context, setup, usage, compatibility, and licensing.
- Removed all unsubstantiated claims and corrected rule-of-three, z-index, and state-count contradictions.
- Created a 5-step contribution acceptance protocol in [CONTRIBUTING.md](CONTRIBUTING.md) to guard against guidance regressions.

### F-05 — Correct Legal Attribution
- Updated `LICENSE` to assign copyright ownership to "Frontend Intelligence Layer contributors".

### F-06 — Establish Regression Evaluation Baseline
- Defined representative prompt categories (new responsive page, form with validations, async collection, modal drawer, dense data grid) across multiple platforms.
- Documented a scoring rubric in [CONTRIBUTING.md](CONTRIBUTING.md) to evaluate functional correctness, platform fit, accessibility, adaptive layout, lifecycle, restraint, consistency, and output quality.

---

## Universal Portability Refactoring (Evolved Phase)

Reconciling with `UNIVERSAL_FRONTEND_PLAN.md`, all browser-specific, HTML, CSS, Tailwind, and ARIA rules have been extracted from core guidelines into dedicated platform adapters under the `platforms/` directory:

1. **[ADAPTER-TEMPLATE.md](platforms/ADAPTER-TEMPLATE.md)**: Standard template for extending the intelligence layer to new UI platforms.
2. **[WEB.md](platforms/WEB.md)**: Mappings for HTML5 semantic tags, CSS variables/Tailwind tokens, ARIA attributes, blur validations, and web-specific compile checks.
3. **[NATIVE-MOBILE.md](platforms/NATIVE-MOBILE.md)**: SwiftUI, Jetpack Compose, Flutter, and React Native touch targets, safe area safe-drawing, virtual keyboard layouts, accessibility labels, and native progress indicators.
4. **[DESKTOP.md](platforms/DESKTOP.md)**: Mouse-hover/scrollwheel inputs, keyboard mnemonics, window resizings, DPI scaling, and modal window overlays.
