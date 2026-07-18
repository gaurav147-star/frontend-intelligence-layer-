# Frontend Intelligence Layer (AI Frontend Engine)

[![AI-Agent Compatible](https://img.shields.io/badge/AI--Agent-Compatible-success.svg)](#compatibility)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Framework Agnostic](https://img.shields.io/badge/Framework-Agnostic-orange.svg)](#philosophy)

A minimalist, framework-agnostic rules engine and guidance system designed to steer AI coding agents to generate world-class, accessible, and performant user interfaces.

Instead of introducing yet another design system or framework lock-in, this repository provides a **two-file cognitive and design standard** (`SKILL.md` and `DESIGN.md`) that you copy directly into your project root. Once added, any compatible AI coding agent immediately upgrades its planning, edge-case safety, component lifecycle management, and visual polish to a senior, production-ready standard.

---

## 1. The 10-Second Pitch
Copy `SKILL.md` and `DESIGN.md` into your codebase. Tell your AI: *"Follow the protocols in SKILL.md and DESIGN.md."* Watch your AI immediately generate accessible, responsive, state-safe, and visually consistent UI without framework lock-in or design system overhead.

---

## 2. What This Solves & Why It Exists

When AI coding agents (like Claude Code, Cursor, Cline, Roo Code, or Aider) generate frontend code, they default to "working" but unpolished code. This results in the **AI Frontend Gap**:

### Before vs. After Conceptual Comparison

```markdown
<!-- BEFORE (Vanilla AI Output) -->
- Monolithic files with 500+ lines of mixed concerns.
- Assumptions that network requests are instant (no loading/error UI).
- Hardcoded hex colors and physical spacing (left/right margins).
- Interactive elements hidden from keyboards (divs with onclick handlers).
- Clipped modals, overlapping headers, and layout shifts on load.
```

```markdown
<!-- AFTER (Intelligence Layer Output) -->
+ Small, self-contained components split cleanly by the "Rule of Three".
+ Explicit handling of Idle, Loading, Success, and Error states with Retries.
+ Semantic color tokens, relative styles, and a mathematical typography scale.
+ High-contrast focus rings and full keyboard tab-loop accessibility.
+ Layout-stable skeletons, rigid z-index stacking, and responsive page width shells.
```

---

## 3. Installation & Quick Setup

To inject this intelligence layer into your codebase immediately, run one of the following commands in your project's root directory:

### Using cURL:
```bash
# Replace 'your-username/your-repo' with your actual repository path
curl -o SKILL.md https://raw.githubusercontent.com/your-username/your-repo/main/SKILL.md
curl -o DESIGN.md https://raw.githubusercontent.com/your-username/your-repo/main/DESIGN.md
```

### Using Wget:
```bash
# Replace 'your-username/your-repo' with your actual repository path
wget -O SKILL.md https://raw.githubusercontent.com/your-username/your-repo/main/SKILL.md
wget -O DESIGN.md https://raw.githubusercontent.com/your-username/your-repo/main/DESIGN.md
```

### Using NPX (Recommended Quick Initializer):
```bash
# Replace 'your-username/your-repo' with your actual repository path
npx degit your-username/your-repo#main ./
```

---

## 4. IDE & AI Agent Integration Guide

Place the files in your project root, then configure your preferred agent as follows:

| Agent / IDE | Configuration & Activation |
| :--- | :--- |
| **Cursor** | Copy files to root. Go to **Settings > Features > Rules for AI** and paste: `Adhere to the planning and layout standards in SKILL.md and DESIGN.md.` Cursor will also respect the `.cursorrules` file automatically if it exists in your root. |
| **Claude Code** | Copied files in the root directory are automatically read. You can also define global instructions via Claude's config or prompt: `claude "create a component; refer to SKILL.md and DESIGN.md"` |
| **Cline / Roo Code** | Place both files in the root. They are automatically indexed by the agent's semantic search. To enforce their reading on every prompt, add reference commands inside your `.clinerules` or `.roocoderules` (e.g. `Always read and adhere to SKILL.md and DESIGN.md`). |
| **Aider** | Run Aider by passing the files: `aider --read SKILL.md --read DESIGN.md` or declare them in your `.aider.conf.yml` under `read: [SKILL.md, DESIGN.md]`. |
| **Continue** | Open your `config.json` and reference the files as context, or append: *"Always adhere to the protocols in SKILL.md and DESIGN.md during frontend development."* under the `systemPrompt` field. |
| **Windsurf** | Copy files to root. Windsurf will automatically index them. You can reference them explicitly in `.windsurfrules`. |
| **GitHub Copilot** | Create a `.github/copilot-instructions.md` file in your repository and add: *"Always adhere to the protocols in SKILL.md and DESIGN.md during frontend development."* |
| **Gemini CLI / Console** | Supply the contents of `SKILL.md` and `DESIGN.md` as system instructions or upload them directly as project context files. |

---

## 5. Example Prompts

Here are minimal, optimized prompts you can use to load these guidelines:

### For Greenfield Components
> Create a responsive Analytics Dashboard component. Adhere strictly to the design principles in DESIGN.md and follow the pre-coding checklist in SKILL.md.

### For Refactoring
> Refactor the login form in `LoginForm.tsx`. Scan the file, run the pre-coding planning spec in SKILL.md, and ensure we map styles to CSS variables following DESIGN.md.

### For Custom Layouts
> Build an accessible Modal dialog drawer for user invitations. Follow the focus-trapping rules in DESIGN.md and validation rules in SKILL.md.

---

## 6. How It Works: The Two-File Architecture

This repository uses a dual-engine approach to constrain and guide the AI:

```mermaid
graph TD
    User([User Prompt]) --> Agent[AI Coding Agent]
    Agent -->|Processes Logic & Lifecycle| Skill[SKILL.md: Cognitive Engine]
    Agent -->|Processes Styles & UX Specs| Design[DESIGN.md: Visual Constraint Engine]
    Skill --> Code[Production-Ready UI Code]
    Design --> Code
```

*   **[SKILL.md](SKILL.md) (Cognitive Engine)**: Governs the AI's step-by-step thinking process. It forces the AI to output an ASCII layout tree before coding, mandates state lifecycle validation (Idle/Loading/Success/Error), enforces anti-hallucination package locks, and guides post-coding self-reviews.
*   **[DESIGN.md](DESIGN.md) (Visual Constraint Engine)**: Restricts the AI's styling choices. It defines exact typography scales, sets WCAG contrast benchmarks, establishes responsive touch-target metrics (44x44px minimum), details relative theme-color formulas, and provides layouts for complex shells.

---

## 7. Example Workflow

### Developer Prompt:
```text
Build a responsive Analytics Dashboard component. Adhere strictly to the design principles in DESIGN.md and follow the pre-coding checklist in SKILL.md.
```

### Expected AI Cognitive Plan Output (Before Code):
```text
PLAN:
1. [State & Logic] Fetch metrics dynamically using local state; show an aspect-matched skeleton during load, and an inline retry button for fetch failures.
2. [Component Structure] Create `Dashboard.tsx` containing the Page Shell and grid panels.
3. [Visual & Styling Tokens] Use Tailwind utility classes. Map primary text to CSS var `text-primary` and grids to the 8px spacing scale.
4. [ASCII Tree Layout]
   Dashboard (flex, h-screen)
   ├── Sidebar (w-64, h-full, fixed)
   └── MainContent (flex-1, h-full, overflow-y-auto)
```

---

## 8. Compatibility & Tech Stack Support

This intelligence layer is **100% technology-agnostic**:
*   **Frameworks**: React, Vue, Svelte, Angular, SolidJS, Astro, Next.js, Nuxt, or Vanilla HTML.
*   **Styling**: Tailwind CSS, CSS Modules, SCSS, Styled Components, vanilla CSS, Tailwind-in-JS, or any custom design system.
*   **UI Libraries**: Can be layered on top of shadcn/ui, Radix, TailwindUI, Vuetify, or Material UI to guarantee their configurations remain clean and accessible.

---

## 9. FAQ

### Can I use this with a custom design system?
Yes! Add your design system's variables (CSS custom properties, Tailwind tokens, etc.) directly into `DESIGN.md` under Section 2 (Token-Based Styling) so the AI respects your exact theme colors and spacers.

### Will this increase my API token costs?
The two files are dense but highly compressed. Together, they represent fewer than 3,000 tokens. The savings from avoiding code regeneration and bug-fixing iterations far outweigh the minimal token overhead.

### What if the AI ignores the instructions?
Ensure the files are in the active context window. For Cursor, reference them via `@SKILL.md` and `@DESIGN.md` in the chat. For Cline/Roo Code, add an instructions command to `.clinerules`/`.roocoderules`.

---

## 10. Philosophy

1.  **Aesthetics Over Artifacts**: Design systems go out of style. Clean, structural logic does not.
2.  **No Framework Lock-in**: Never tie AI instructions to a specific library version.
3.  **Brutal Simplicity**: If a rule does not directly produce cleaner code or better visuals, it is deleted.

---

## 11. Contribution & License

Contributions are welcome! Please read our [CONTRIBUTING.md](CONTRIBUTING.md) outline if you would like to submit improvements or add agent setup guidelines. 

This repository is licensed under the [MIT License](LICENSE).
