# VibeSpec Check — Human/AI Collaborative Verification Checklists

This folder contains the official VibeSpec checklists. They are designed to be applied after **every AI interaction** that produces an artifact (code, configuration, plan, documentation).

## Structure

- **`vibespec-check.md`** → Master list with all phases.
- **`templates/`** → Reusable Markdown templates to integrate into your issues, PRs, or management tools.
- **`templates/deviation-template.md`** → How to document that you have deliberately omitted a verification.
- **`templates/deviation-example.md`** → A real case of a well-documented deviation.

## Levels

| Phase | Lite | Pro |
| ----- | ---- | --- |
| Code Generation (C1‑C6) | ✅ Mandatory | ✅ |
| Planning (P1‑P5) | Optional | ✅ Mandatory |
| Implementation (F1‑F5) | Optional (recommended if project grows) | ✅ |
| Refactoring (R1‑R4) | Optional | ✅ |
| Debugging (D1‑D4) | Optional | ✅ |
| Deployment (DP1‑DP5) | — | ✅ |

The "Lite" column shows the minimum core to get started.
The "Pro" column adds the phases required in enterprise environments.

---
*Checklist guide. Last updated: 2026‑04‑24.*
