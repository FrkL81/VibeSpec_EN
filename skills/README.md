# 🧠 VibeSpec Skills — Integration Guide for AI Agents

VibeSpec "Skills" are instructions (system prompts) that transform your IDE or CLI into an active participant in the standard. Instead of you having to remember to run the checklist, the AI will require you to do it.

## ⚙️ How to install base Skills

Depending on your development environment, copy the content of `vibespec-lite.md` or `vibespec-pro.md` into the corresponding configuration file for your project:

- **Cursor IDE:** Paste it into a file named `.cursorrules` in the root.
- **Windsurf (Cascade):** Add it to your "Memories" or project rules.
- **Claude Code (CLI):** Save it in a `CLAUDE.md` file.
- **GitHub Copilot:** Save it in `.github/copilot-instructions.md`.
- **Modular systems (e.g., Antigravity):** Save it in your `.agent/skills/` folder.
- **Hermes Agent:** use the native Skills in [`../hermes-skills/vibespec/`](../hermes-skills/vibespec/). Copy `vibespec-lite/` and `vibespec-pro/` into your profile (`~/.hermes/profiles/<profile>/skills/vibespec/`) or load them with `skill_view`. Unlike the system prompts above, these skills read the master checklist from `../checklists/vibespec-check.md`, so they never drift when you update the standard.

---

## 🛠️ Tutorial: How to create custom Skills (Deviations)

Sometimes, a project requires temporarily or permanently "deviating" from the standard (for example, skipping test validation in a rapid prototype, as VibeSpec allows). To prevent the AI from demanding unnecessary steps and generating friction, you must create a **Deviation Skill**.

### Steps to create a Deviation Skill

1. **Document the human deviation:** Create your file in `checklists/templates/desviacion-template.md` (e.g., omitting step F1 - Tests).
2. **Duplicate the base Skill:** Copy your `vibespec-lite.md` or `vibespec-pro.md` file.
3. **Inject the deviation context:** Add an "ACTIVE EXCEPTIONS" section in the prompt instructions.

### Example of adapted Skill for a rapid prototype

```markdown
# VibeSpec Pro - Project: Dashboard Prototype
... [Base instructions from VibeSpec Pro] ...
ACTIVE EXCEPTIONS (APPROVED DEVIATIONS):
- **Omit F1 and D2 (Test Coverage):** We are in rapid prototyping phase until 2026-05-01. Do NOT generate unit tests unless explicitly requested, and do NOT include points F1 or D2 in the final verification checklist.
- **Omit P5 (No Over-engineering):** Extra abstraction layers are allowed to accelerate scaffolding.
[Rest of execution rules...]
```

By teaching the AI the approved deviations, you maintain architectural control without losing the speed of vibe coding.

---

## 🤖 Native Skills for Hermes Agent

Besides the system prompts in this folder, there is a version as a
[Hermes Skill](https://github.com/NousResearch/hermes-agent) in
[`../hermes-skills/software-development/`](../hermes-skills/software-development/):
[`vibespec-lite`](../hermes-skills/vibespec/vibespec-lite/SKILL.md)
(Lite level, C1‑C6 gate) and
[`vibespec-pro`](../hermes-skills/vibespec/vibespec-pro/SKILL.md)
(Pro level, phase verification). Both follow the Hermes `SKILL.md` format
(frontmatter + structured body) and are the recommended way to use VibeSpec
with Hermes Agent. The design (one skill parameterized by discipline, not one
per field) is in
[`../hermes-skills/vibespec/README.md`](../hermes-skills/vibespec/README.md).

---
*Integration guide. Last updated: 2026‑04‑24.*
