# Frontend Intelligence Layer Activation (AGENTS.md)

This project uses the Frontend Intelligence Layer for all user interface, layout, and styling development.

## 1. Activation Instruction

Before implementing or refactoring any frontend code:
1. **Detect Platform**: Identify the target programming language, UI toolkit, and platform runtime.
2. **Read Core Protocols**: Read [SKILL.md](SKILL.md) for cognitive workflows and [DESIGN.md](DESIGN.md) for design outcomes.
3. **Apply Platform Adapter**: Read the corresponding file in `platforms/` (e.g. `WEB.md`, `NATIVE-MOBILE.md`, or `DESKTOP.md`). If no adapter matches, follow the core documents and translate outcomes to native toolkit equivalents.
4. **Completion Contract**: Output the auditable verification report upon completion of the task.

Do not introduce new third-party dependencies, layout shifts, or inaccessible elements.

---

## 2. Agent Integration Fallback
Please note that `AGENTS.md` is supported as an auto-read instruction file by some agents but is not a universal AI standard. If your agent does not automatically load this file, use the explicit manual prompt fallback below:

> Read `SKILL.md` and `DESIGN.md`, detect the target UI platform, then read the matching file under `platforms/`. Follow universal outcomes first and platform-specific mappings second. Report which checks you actually performed using the completion contract format.
