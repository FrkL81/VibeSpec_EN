# 🤖 VibeSpec — Native Skills for Hermes Agent

This folder holds VibeSpec's native [Hermes Agent](https://github.com/NousResearch/hermes-agent)
skills: `SKILL.md` with frontmatter + structured body. The mechanics are the
same across all disciplines; what changes is the *content* of the verification
gate.

## Layout

```text
hermes-skills/vibespec/
├── README.md                  (this design note)
├── vibespec-lite/SKILL.md     (Lite level, universal)
├── vibespec-pro/SKILL.md      (Pro level, phase-based)
└── checklists/                (one per discipline — future phase)
    └── software-development.md
```

The category is `vibespec/` (not `software-development/`) on purpose: the
standard is not just for code. VibeSpec can also apply to literature,
translation, data analysis, legal documents, and more.

## Design principle: one parameterized skill, not N skills

The standard has two layers that should not be confused:

- **Principles P1‑P7** (explicit intent, mandatory human verification, context
  as an asset, traceability, security by design, human governance, continuous
  improvement): discipline‑agnostic. Written once.
- **Gate checklists** (Lite: C1‑C6; Pro: by phase): specific to each
  discipline. The skill mechanics are identical; only the table it reads
  changes.

That is why **we do not create one skill per discipline** (copy drift) nor a
vague "general" skill (a router is forbidden in Hermes and adds no concrete
gate). The way to scale is to **add one checklist file per discipline** under
`checklists/`, not to multiply skills. Today only `software-development.md`
exists; others are added when needed.

### Why the phase model diverges in Pro

- **Lite is universal**: the C1‑C6 gate (readability, correctness, errors,
  security, dependencies, no hallucinations) rephrases cleanly into any field.
- **Pro is where each discipline earns its own phase definition**, because the
  lifecycle is not software's. Equivalent phase examples:
  - **Literature:** Draft → Editing → Peer review → Publication.
  - **Legal:** Intake → Research → Draft → Review → Archive.
  - **Software (current):** Planning → Code → Refactoring → Debugging →
    Deployment.

  That is phase 2 of the design: when VibeSpec is adopted in a non‑software
  field, define its phase checklist in `checklists/<discipline>.md` and the
  Pro skill reads it. Not solved today, to avoid over‑engineering.

## How to use

From a Hermes session: `skill_view(name="vibespec-lite")` or
`skill_view(name="vibespec-pro")`. The agent reads the canonical checklist
instead of hardcoding it, so the skill never drifts when you update the
standard.

To install in your profile:

```bash
cp -r hermes-skills/vibespec/vibespec-lite ~/.hermes/profiles/<profile>/skills/vibespec/
cp -r hermes-skills/vibespec/vibespec-pro  ~/.hermes/profiles/<profile>/skills/vibespec/
```
