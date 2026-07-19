# Portable Frontend Intelligence Layer

[![AI-Agent Compatible](https://img.shields.io/badge/AI--Agent-Compatible-success.svg)](#3-ide--ai-agent-integration-guide)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Framework Agnostic](https://img.shields.io/badge/Framework-Agnostic-orange.svg)](#5-compatibility--tech-stack-support)

A minimalist rules engine and guidance system designed to steer AI coding agents to generate accessible, structured, and consistent user interfaces across web, native mobile, and desktop environments.

This repository provides platform-neutral core guidelines (`SKILL.md` and `DESIGN.md`) and platform-specific adapters under the `platforms/` directory.

---

## 1. Problem & Context

When AI coding agents generate frontend UI, they often make assumptions tied to specific platforms or toolkits, leading to:
- Missing loading, empty, and error states.
- Accessibility barriers (ignored keyboard focus, lack of semantic labels).
- Unpolished layouts and dynamic resizing failures.

The Frontend Intelligence Layer resolves these patterns by separating portable outcomes from platform-specific implementations:
1. **[SKILL.md](SKILL.md) (Cognitive Protocol)**: Governs platform detection, workspace reusability analysis, state lifecycles, and a post-coding verification report contract.
2. **[DESIGN.md](DESIGN.md) (Design Standards)**: Estricts visual outcomes to proportional typography, base-grid margins, contrast conformance (WCAG 2.2 AA), and accessibility invariants.
3. **[platforms/](platforms/) (Platform Adapters)**: Contains mapped implementations for targeted environments:
   * **[WEB.md](platforms/WEB.md)**: HTML5 semantic tags, CSS styling/Tailwind tokens, and ARIA accessibility properties.
   * **[NATIVE-MOBILE.md](platforms/NATIVE-MOBILE.md)**: Touch viewports, virtual keyboard resizing, and Swift/Kotlin/Flutter semantic nodes.
   * **[DESKTOP.md](platforms/DESKTOP.md)**: Mnemonic keyboard shortcuts, modal parent overlays, and desktop window resizing behavior.
   * **[ADAPTER-TEMPLATE.md](platforms/ADAPTER-TEMPLATE.md)**: Extension template for custom or unsupported UI toolkits.

---

## 2. Installation & Setup

To download the core guidelines and your target platform adapter into your project root, run the commands below.

> [!WARNING]
> Running these commands will overwrite any existing files with the same names. Back up your files before running them.

### Download Core Protocols:
```bash
curl -o SKILL.md https://raw.githubusercontent.com/gaurav147-star/frontend-intelligence-layer-/main/SKILL.md
curl -o DESIGN.md https://raw.githubusercontent.com/gaurav147-star/frontend-intelligence-layer-/main/DESIGN.md
```

### Download Web Adapter:
```bash
mkdir -p platforms
curl -o platforms/WEB.md https://raw.githubusercontent.com/gaurav147-star/frontend-intelligence-layer-/main/platforms/WEB.md
```

### Download Native Mobile Adapter:
```bash
mkdir -p platforms
curl -o platforms/NATIVE-MOBILE.md https://raw.githubusercontent.com/gaurav147-star/frontend-intelligence-layer-/main/platforms/NATIVE-MOBILE.md
```

---

## 3. IDE & AI Agent Integration Guide

Configure your agent of choice to read the core files and platform adapters. Below are the standard integration paths:

| Agent / IDE | Configuration & Activation |
| :--- | :--- |
| **Cursor** | Create rules files in `.cursor/rules/` referencing `SKILL.md`, `DESIGN.md`, and the active platform adapter. Treat the root `.cursorrules` file as legacy. |
| **Claude Code** | Reference the files from `CLAUDE.md` in your project root. The agent will read them automatically during task execution. |
| **OpenAI Codex / Compatible** | Create a root-level `AGENTS.md` file, or package the rules as `.agents/skills/frontend/SKILL.md` with required metadata. |
| **Cline / Roo Code** | Reference `SKILL.md` and `DESIGN.md` in your `.clinerules` or `.roo/rules/` file, instructing the agent to read and follow them. |
| **Aider** | Launch Aider by passing the files: `aider --read SKILL.md --read DESIGN.md --read platforms/WEB.md` (or your platform equivalent). |
| **Continue** | Open your `.continue/config.json` and reference the files as context or append instructions to the `systemPrompt` field. |
| **Windsurf** | Reference the files in `AGENTS.md` or `.windsurf/rules/` to ensure they are indexed and followed. |
| **GitHub Copilot** | Create a `.github/copilot-instructions.md` file and instruct the agent to adhere to `SKILL.md` and `DESIGN.md`. |
| **Gemini CLI / Console** | Provide the files' contents as system instructions or upload them directly as project context files. |
| **Other / Future Agents** | **Explicit Prompt Fallback**: Explicitly instruct the agent to read and adhere to `SKILL.md` and `DESIGN.md` in your prompts (e.g., *"Read SKILL.md and DESIGN.md, detect the target UI platform, then read the matching file under platforms/. Follow universal outcomes first and platform-specific mappings second. Report which checks you actually performed using the completion contract format."*). |

Please note: Automating rules reading depends heavily on the specific agent integration and IDE configuration. Always check if the files are loaded in active context.

---

## 4. Usage Example

### Developer Prompt:
> Create a responsive search filter component. Adhere strictly to the design principles in DESIGN.md and follow the pre-coding checklist in SKILL.md.

### Expected AI Cognitive Plan Output (Before Code):
```text
1. [Platform detected]: Web (React + CSS Modules)
2. [Reuse Check]: Reusing the primary Button component and semantic CSS variables.
3. [State & Async Logic]: Implemented as a Collection Query (Idle -> Loading -> Success/Empty/Error).
```

---

## 5. Compatibility & Tech Stack Support

The Frontend Intelligence Layer supports various styling frameworks, native toolkits, and libraries:
* **Tested Platforms & Adapters**: Browser Web (HTML/CSS/JS/TS/Tailwind), Native Mobile (SwiftUI, Jetpack Compose, Flutter, React Native), and Desktop (macOS AppKit, WPF/WinForms, Qt, Electron).
* **UI Libraries**: Can be layered on top of shadcn/ui, Radix, TailwindUI, Vuetify, or Material UI to guide their configuration.

---

## 6. Contribution & License

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) to learn about our submission requirements, validation protocols, and regression evaluation baseline.

This project is licensed under the [MIT License](LICENSE).
