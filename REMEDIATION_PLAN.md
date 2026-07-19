# Frontend Intelligence Layer Remediation Plan

## Objective

Bring this repository materially in line with its original vision: a simple, framework-agnostic, high-value intelligence layer that measurably improves AI-generated frontend work across current and future coding agents.

The intelligence must remain concentrated in `SKILL.md` and `DESIGN.md`. Supporting files may explain, activate, validate, or govern those two documents, but must not duplicate their guidance.

## Release Status

**Current decision:** Not Ready

Public release is blocked until all P0 and P1 work below passes the release gates.

## Principles

1. Existing project requirements, components, dependencies, and design tokens take precedence unless they create a clear accessibility or correctness failure.
2. Instructions must state when they apply. Avoid universal rules for context-dependent behavior.
3. Agent guidance must request observable verification, not unsupported self-attestation.
4. Every rule must prevent a known failure or improve accessibility, usability, responsiveness, performance, or adoption.
5. Keep the repository small. Do not add frameworks, build tooling, generators, or package dependencies.
6. Maintain one source of truth: workflow guidance in `SKILL.md`, visual and interaction guidance in `DESIGN.md`.

## Findings and Work Plan

### F-01 — Repair installation and agent activation

**Priority:** P0  
**Files:** `README.md`, `.cursorrules`, optional minimal `AGENTS.md`

- Replace all `your-username/your-repo` placeholders with the actual repository path.
- Remove `npx degit ... ./`; it copies unrelated repository files and risks collisions in an existing project.
- Provide non-destructive commands that download only `SKILL.md` and `DESIGN.md`.
- Warn before replacing existing files with the same names.
- Add OpenAI Codex to the compatibility instructions.
- Document current activation paths accurately:
  - Codex: root `AGENTS.md`, or package the protocol as `.agents/skills/<name>/SKILL.md` with required metadata.
  - Claude Code: reference the files from `CLAUDE.md`.
  - Cursor: use `.cursor/rules/`; treat `.cursorrules` as legacy.
  - Gemini CLI: reference the files from `GEMINI.md`.
  - Cline: use `AGENTS.md` or `.clinerules/`.
  - Roo Code: use `AGENTS.md` or `.roo/rules/`.
  - Continue: use `.continue/rules/`.
  - Windsurf: use `AGENTS.md` or `.windsurf/rules/`.
  - GitHub Copilot: use `.github/copilot-instructions.md`.
  - Aider: use `--read` or `.aider.conf.yml`.
- Delete the deprecated Cursor-only `.cursorrules` file.
- Consider one tiny `AGENTS.md` adapter that tells compatible agents to read the two core files for frontend tasks. It must contain no duplicated frontend rules.
- Describe explicit-prompt activation as the universal fallback for future agents.

**Acceptance criteria:** Every named agent has a correct, current activation path; installation copies only the core files; no placeholder commands remain.

### F-02 — Rewrite `SKILL.md` as contextual decision guidance

**Priority:** P0  
**File:** `SKILL.md`

- Add a short applicability and precedence section.
- Replace the arbitrary `<15 lines` threshold with task-risk guidance.
- Require inspection of existing components, tokens, dependencies, patterns, requirements, and available validation commands.
- Do not require public chain-of-thought, a fixed `PLAN:` response, or an ASCII tree for every substantial task.
- Request a concise implementation plan only when the task is structurally complex.
- Use an ASCII layout tree only when it clarifies a genuinely complex layout.
- Replace the universal five-state mandate with a state applicability matrix:
  - Collection query: initial loading, success, empty, recoverable error.
  - Mutation/form: idle, submitting, success feedback, validation/server error.
  - Background refresh: preserve stale content and expose refresh state without replacing it with a skeleton.
  - Streaming/progressive UI: partial content, interruption, resume or retry where supported.
- Require skeletons only when they improve perceived continuity and can match the final geometry.
- Choose inline, page-level, or retryable error presentation based on error scope and recoverability.
- Debounce only work that is expensive or request-producing; do not debounce ordinary controlled input state.
- Prevent duplicate submissions without universally disabling every field.
- Make validation timing responsive and non-disruptive rather than blur-only.
- Use live regions only for meaningful updates and select politeness by urgency.
- Keep TypeScript advice conditional on TypeScript projects.
- Replace CSS-class “Verification Proof” with commands and behaviors actually verified.
- Add visual and interaction verification when browser tooling exists:
  - Narrow and wide viewports
  - Keyboard-only operation
  - Focus order and restoration
  - Loading, empty, error, and long-content states when applicable
  - Zoom/reflow and reduced-motion behavior
- Distinguish pre-existing failures from failures introduced by the change.

**Acceptance criteria:** No context-dependent behavior is presented as universally mandatory; verification is observable and proportional to risk.

### F-03 — Correct and strengthen `DESIGN.md`

**Priority:** P0  
**File:** `DESIGN.md`

- State that an existing project design system wins by default.
- Treat supplied values as fallback examples, not a mandatory visual identity.
- Remove the inaccessible default palette or replace it with contrast-verified role pairs.
- Do not assign one color token to both decorative surfaces and readable text without separate contrast-safe roles.
- Clarify that literal colors belong in token definitions; repeated component styles should consume semantic tokens.
- Correct the “8px grid” language to a 4px base scale with 8px rhythm where appropriate.
- Remove universal card rounding, shadow, dashboard width, table pagination, date alignment, and toast timing rules.
- Replace the fixed SaaS dashboard recipe with content-driven layout invariants.
- Avoid body scroll locking as a default page-shell strategy.
- Cover dynamic viewport units, safe areas, virtual keyboards, RTL drawer direction, overflow, and content-driven breakpoints.
- Add concise accessibility invariants for:
  - Landmarks, headings, skip navigation, and accessible names
  - Labels, descriptions, error summaries, fieldsets, autocomplete, and input modes
  - Dialog semantics, background inertness, initial focus, focus trapping, Escape behavior when safe, and focus restoration
  - Tables, captions, header associations, and responsive alternatives
  - Reduced motion, forced colors, 200–400% zoom/reflow, and text-spacing overrides
  - Status communication that does not depend on color alone
- Do not universally auto-dismiss actionable or critical toasts.
- Respect `prefers-reduced-motion` for skeleton and interaction animation.
- Add behavioral invariants for menus, tabs, disclosures, tooltips, comboboxes, and destructive actions without prescribing framework implementations.
- Remove the duplicated token block from the customization section.

**Acceptance criteria:** Every provided color role passes its stated contrast use; guidance adapts to project context; major interaction and accessibility failure modes are covered without framework lock-in.

### F-04 — Simplify and make contributions measurable

**Priority:** P1  
**Files:** `README.md`, `CONTRIBUTING.md`, `.gitignore`

- Restrict README content to the problem, installation, activation, usage, compatibility, contribution entry point, and license.
- Remove unsubstantiated claims such as “world-class,” “senior production-ready,” “100% technology-agnostic,” and guaranteed improvement.
- Fix the undefined “Rule of Three,” state-count mismatch, z-index contradiction, incorrect section references, corrupted tree characters, and broken badge anchors.
- Remove duplicate guidance already present in the two core files.
- Add a contribution acceptance protocol:
  1. Identify a reproducible AI frontend failure.
  2. Provide a stable prompt and minimal fixture.
  3. Compare output before and after the proposed rule.
  4. Score correctness, accessibility, responsive behavior, project consistency, and unnecessary complexity.
  5. Reject changes that improve one narrow example while degrading other representative tasks.
- Require compatibility claims to cite current official agent documentation.
- Require contrast values and accessibility claims to be verified rather than estimated.
- Remove irrelevant `.gitignore` entries, especially ignored paths needed by supported agents such as `.agents/` and `.cursor/rules/`.

**Acceptance criteria:** README contains no false or duplicated claims; contribution rules define a repeatable evidence gate; `.gitignore` does not suppress supported configuration.

### F-05 — Correct legal attribution

**Priority:** P0  
**File:** `LICENSE`

- Replace the unsupported “Google Deepmind Team & Contributors” copyright attribution.
- Use an ownership line the repository owner can truthfully assert, such as “Frontend Intelligence Layer contributors,” unless the owner supplies a specific legal name.
- Preserve the standard MIT license text.

**Acceptance criteria:** The license contains no unsupported ownership claim.

### F-06 — Establish a regression evaluation baseline

**Priority:** P1  
**Files:** Prefer `CONTRIBUTING.md`; add no new evaluation architecture unless real results justify it.

- Define representative prompt categories:
  - New responsive page
  - Existing component refactor
  - Async collection
  - Form with validation and server failure
  - Dialog or drawer
  - Dense data display
  - Existing branded design-system integration
- Test at least one component-based framework and vanilla HTML/CSS.
- Test multiple agents when credentials and environments are available.
- Use a consistent rubric:
  - Functional correctness
  - Accessibility
  - Responsive behavior
  - Visual hierarchy and project consistency
  - State completeness when applicable
  - Dependency and architecture restraint
- Record regressions and revise rules that cause generic, bloated, or context-inappropriate output.

**Acceptance criteria:** A repeatable protocol exists. Public “best” or “industry standard” claims remain prohibited until comparative results exist.

## Implementation Order

1. F-05 — Correct legal attribution.
2. F-01 — Make installation and activation truthful.
3. F-02 — Rewrite cognitive and verification guidance.
4. F-03 — Rewrite design, UX, responsive, and accessibility guidance.
5. F-04 — Remove contradictions and add the contribution evidence gate.
6. F-06 — Run and document external cross-agent evaluation when environments are available.

## Verification Gates

Run all applicable checks after each implementation group:

1. `git diff --check` reports no whitespace errors.
2. Repository file inventory remains intentionally small.
3. No placeholder repository paths remain.
4. No deprecated `.cursorrules` file remains.
5. Agent activation names and paths match current official documentation.
6. Internal Markdown links and heading references resolve.
7. No README statement contradicts `SKILL.md` or `DESIGN.md`.
8. No guidance uses “always,” “never,” or “must” where legitimate exceptions exist.
9. All supplied text-color/background pairs meet their declared contrast threshold.
10. The two core files do not duplicate entire rules or default token blocks.
11. No framework, dependency, build system, or opinionated project structure is introduced.
12. The final diff is reviewed specifically for token density and unnecessary instructions.

## Public Release Gate

The repository may be marked **Ready** only when:

- All P0 and P1 findings are resolved.
- Installation has been tested in a clean project without overwriting unrelated files.
- Every named agent has either a verified activation method or an explicit manual fallback.
- The core guidance passes the internal consistency and contrast checks.
- At least one repeatable before/after evaluation demonstrates improvement without material regressions.
- The license attribution is truthful.
- No release claim exceeds the available evidence.

## Out of Scope

- Framework-specific component implementations
- Runtime libraries or package dependencies
- A design system, component library, CLI installer, or build pipeline
- Tool-specific copies of the intelligence rules
- Cosmetic repository expansion such as unnecessary badges, templates, or generated reports
