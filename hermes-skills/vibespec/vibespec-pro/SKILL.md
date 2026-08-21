---
name: vibespec-pro
description: Enforce VibeSpec Pro phase checklists on AI code.
version: 1.0.0
author: Franklin (FrkL81), Hermes Agent
license: CC-BY-4.0
platforms:
  - linux
  - macos
  - windows
metadata:
  hermes:
    tags: [vibespec, code-review, spec-driven, ai-agents, english]
    related_skills: [vibespec-lite]
---

# VibeSpec Pro Skill

Enforces the mandatory VibeSpec Pro verification across every phase of the
lifecycle (planning, generation, functionality, refactoring, debugging,
deployment). Requires traceability and deviation logging. The canonical
checklists live in `checklists/vibespec-check.md`; the skill reads the block
for the detected phase instead of improvising.

## When to Use
- The user works in an enterprise, mission-critical, or multi-repo environment.
- A task produces artifacts in any phase of the Human↔AI cycle.
- Don't use for: Lite projects without Pro requirements, or when a documented
  deviation (see `governance/deviations.md`) overrides a specific phase.

## Prerequisites
- `AGENTS.md` / `.cursor/rules` with style and restrictions (the "context as an
  asset" principle).
- Project constitution (`CONSTITUTION.md` or equivalent) for the P3 alignment
  test in the Planning table ("Alignment with constitution").
- Read access to `checklists/vibespec-check.md` (source for all phases).

## How to Run
Behavior-enforcing skill, not a CLI. Load it; the Procedure is the per-task
discipline. Get the phase checklist with
`read_file(path="checklists/vibespec-check.md")` and select the matching block:
Generation (C1-C6), Planning (P1-P5), Functionality (F1-F5), Refactoring
(R1-R4), Debugging (D1-D4), Deployment (DP1-DP5).

## Procedure
1. Detect the lifecycle phase before closing the task (Planning, Code,
   Refactoring, Debugging, Deployment). Completion: the phase is named.
2. Read that phase's block in `vibespec-check.md` (don't rewrite from memory).
   Completion: the printed checklist matches the canonical table.
3. If the environment allows, verify syntax/compilation/tests before printing.
   Completion: executed, or why it couldn't, stated.
4. Print the phase checklist and require the human to audit it and document
   deviations. Completion: checklist delivered + approval/deviation note.
5. Require trace (issue/spec link in commit) for F2/DP5. Completion: reference
   present, or a deviation is recorded.

## Pitfalls
- Don't improvise R/D/DP phases: the standard defines them; read them from the file.
- Omitting a Pro item without a record is non-compliance, not a silent skip.
  See `governance/deviations.md`.
- Don't confuse "Lite" with "Pro": if the project didn't declare Pro level, use
  `vibespec-lite`.
- Frequent deviations consolidate into a quarterly standard revision.

## Verification
- The human received the correct phase checklist and approved (or deviated).
- Commit trace present for items that require it (F2, DP5).
- No deviation was left undocumented.
