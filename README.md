# Frontend Intelligence Layer

[![AI-Agent Compatible](https://img.shields.io/badge/AI--Agent-Compatible-success.svg)](#3-ide--ai-agent-integration-guide)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Framework Agnostic](https://img.shields.io/badge/Framework-Agnostic-orange.svg)](#5-compatibility--tech-stack-support)

A minimalist rules engine and guidance system designed to steer AI coding agents to generate accessible, structured, and consistent user interfaces.

This repository provides a two-file cognitive and design standard (`SKILL.md` and `DESIGN.md`) that you copy into your project root. Once added, compatible AI coding agents refer to these rules to improve planning, state management, accessibility, and visual presentation.

---

## 1. Problem & Context

When AI coding agents generate frontend code, they often produce monolithic files, omit loading or error states, ignore keyboard navigation, or introduce layout shifts.

The Frontend Intelligence Layer resolves these patterns by establishing:
1. **[SKILL.md](SKILL.md) (Cognitive Protocol)**: Governs the AI's step-by-step reasoning, state lifecycles (such as collection queries vs. form mutations), dependency constraints, and verification protocols.
2. **[DESIGN.md](DESIGN.md) (Design Standards)**: Restricts styling choices to semantic tokens, a structured typography scale, spatial grids, mobile-safe interactions, and accessibility invariants.

---

## 2. Installation & Setup

To download the core intelligence files into your project root, run one of the commands below.

> [!WARNING]
> Running these commands will overwrite any existing `SKILL.md` or `DESIGN.md` files in your project root. Back up your existing files before running them.

### Using curl:
```bash
curl -o SKILL.md https://raw.githubusercontent.com/gaurav147-star/frontend-intelligence-layer-/main/SKILL.md
curl -o DESIGN.md https://raw.githubusercontent.com/gaurav147-star/frontend-intelligence-layer-/main/DESIGN.md
```

### Using wget:
```bash
wget -O SKILL.md https://raw.githubusercontent.com/gaurav147-star/frontend-intelligence-layer-/main/SKILL.md
wget -O DESIGN.md https://raw.githubusercontent.com/gaurav147-star/frontend-intelligence-layer-/main/DESIGN.md
```

---

## 3. IDE & AI Agent Integration Guide

Configure your agent of choice to read the two core files. Below are the standard integration paths:

| Agent / IDE | Configuration & Activation |
| :--- | :--- |
| **Cursor** | Create rules files in `.cursor/rules/` referencing the guidelines in `SKILL.md` and `DESIGN.md`. Treat the root `.cursorrules` file as legacy. |
| **Claude Code** | Reference the files from `CLAUDE.md` in your project root. The agent will read them automatically during task execution. |
| **OpenAI Codex / Compatible** | Create a root-level `AGENTS.md` file, or package the rules as `.agents/skills/frontend/SKILL.md` with required metadata. |
| **Cline / Roo Code** | Reference `SKILL.md` and `DESIGN.md` in your `.clinerules` or `.roo/rules/` file, instructing the agent to read and follow them. |
| **Aider** | Launch Aider by passing the files: `aider --read SKILL.md --read DESIGN.md`, or declare them in your `.aider.conf.yml` under the `read` array. |
| **Continue** | Open your `.continue/config.json` and reference the files as context or append instructions to the `systemPrompt` field. |
| **Windsurf** | Reference the files in `AGENTS.md` or `.windsurf/rules/` to ensure they are indexed and followed. |
| **GitHub Copilot** | Create a `.github/copilot-instructions.md` file and instruct the agent to adhere to `SKILL.md` and `DESIGN.md`. |
| **Gemini CLI / Console** | Provide `SKILL.md` and `DESIGN.md` contents as system instructions or upload them directly as project context files. |
| **Other / Future Agents** | **Explicit Prompt Fallback**: Explicitly instruct the agent to read and adhere to `SKILL.md` and `DESIGN.md` in your prompts (e.g. *"Review and implement this component according to the rules in SKILL.md and DESIGN.md"*). |

---

## 4. Usage Example

### Developer Prompt:
> Create a responsive search filter component. Adhere strictly to the design principles in DESIGN.md and follow the pre-coding checklist in SKILL.md.

### Expected AI Cognitive Plan Output (Before Code):
```text
1. [Reuse Check] Reusing the primary Button component and semantic CSS variables.
2. [State & Async Logic] Implemented as a Collection Query (Idle -> Loading -> Success/Empty/Error).
3. [Layout] Main panel is a flex wrap layout to support mobile viewports.
```

---

## 5. Compatibility & Tech Stack Support

The Frontend Intelligence Layer supports various styling frameworks and libraries:
* **Frameworks**: React, Vue, Svelte, Angular, SolidJS, Astro, Next.js, Nuxt, or Vanilla HTML.
* **Styling**: Tailwind CSS, CSS Modules, SCSS, Styled Components, vanilla CSS, or any custom design system.
* **UI Libraries**: Can be layered on top of shadcn/ui, Radix, TailwindUI, Vuetify, or Material UI to guide their configuration.

---

## 6. Contribution & License

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) to learn about our submission requirements and regression evaluation baseline.

This project is licensed under the [MIT License](LICENSE).
