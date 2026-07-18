# Contributing Guidelines

Thank you for contributing to the Frontend Intelligence Layer! Our goal is to maintain a simple, framework-agnostic cognitive and design standard for steering AI coding agents.

To ensure this repository remains the definitive intelligence layer on GitHub, please adhere strictly to these guidelines when submitting issues or pull requests.

---

## 1. Our Core Philosophy

1.  **Framework Agnosticism**: Never add rules or styling templates locked into specific framework versions (like React-only hooks or Vue-only directives). All guidelines must be written in general markdown that is easily understood by AI agents working in *any* framework or vanilla HTML.
2.  **Brutal Simplicity**: Do not introduce unnecessary folders, scripts, or architectural complexity. The core engine must remain a two-file system (`SKILL.md` and `DESIGN.md`).
3.  **Measurable Frontend Value**: Every cognitive instruction or styling rule must result in a measurable improvement in the accessibility, layout stability, or visual polish of AI-generated code. If a rule does not prevent a common bug or improve output quality, it will be rejected.

---

## 2. Code of Conduct & Rules

*   **No Duplication**: Do not repeat rules between `SKILL.md` and `DESIGN.md`. Consolidate logic rules in `SKILL.md` and style/layout rules in `DESIGN.md`.
*   **Compression & Token Density**: Keep guidelines highly compressed. AI context windows are valuable. Write instructions clearly but concisely to minimize API token consumption.
*   **No Placeholders**: Never submit examples containing broken URLs or incomplete structures. Use inline code blocks or standard SVGs.

---

## 3. How to Propose Changes

1.  **Open an Issue**: Explain the specific gap or failure mode you observed in AI-generated frontend output (e.g., "The AI fails to toggle sidebars correctly on mobile touch screens").
2.  **Submit a Pull Request**:
    *   Fork the repository.
    *   Create a clean branch.
    *   Implement your edits directly into `SKILL.md` or `DESIGN.md`.
    *   Explain how the change addresses the observed failure mode.
    *   Submit the PR for review.
