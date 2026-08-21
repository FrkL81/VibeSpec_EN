---
name: vibespec-lite
description: Enforce VibeSpec Lite C1-C6 review gate on AI code.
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
    related_skills: [vibespec-pro]
---

# VibeSpec Lite Skill

Enforces the VibeSpec Lite gate (C1-C6) on any code the agent produces, and
requires explicit human verification before anything is committed. It does not
write code for you and does not replace actually running tests — it makes the
review step non-skippable. The canonical checklists live in
`checklists/vibespec-check.md` and `standard/vibespec-lite.md`; prefer reading
those over improvising.

## When to Use
- The user is generating, modifying, or reviewing code with AI assistance.
- A task ends with proposed code that could be committed or pasted into a repo.
- Don't use for: pure prose/docs tasks with no code artifact, or when a
  documented deviation (see `governance/deviations.md`) overrides these gates
  for the specific case.

## Prerequisites
- Project context file present: `AGENTS.md` (or `.cursor/rules`) carrying style
  and restrictions — the "context as an asset" principle of VibeSpec. If absent,
  suggest creating one before coding.
- Read access to `checklists/vibespec-check.md` for the authoritative C1-C6 text.

## How to Run
This is a behavior-enforcing skill, not a CLI. Load it; the Procedure below is
the discipline the agent follows on every code task. Pull the live checklist with
`read_file(path="checklists/vibespec-check.md")` rather than quoting from memory.

## Procedure
1. Before generating: confirm the intent is explicit (the "explicit intent
   before execution" principle) — result expected, constraints, relevant context
   stated. Completion: the request names an acceptance criterion, not just
   "fix it".
2. After producing code: if the environment allows, compile/run tests or
   execute the snippet to validate (C2). Completion: code ran, or the agent
   states it could not and why.
3. Print the C1-C6 gate (read the canonical block; do not paraphrase) and
   require the human to check each box before commit. Completion: gate printed
   with all six items, plus the "I propose, you decide" note.
4. Block commit of any code the human has not understood. Completion: no commit
   happens until the human signals the gate passed (or a documented deviation
   exists).

## Pitfalls
- Printing the checklist from memory instead of reading the file → drift when
  the standard updates. Always `read_file` the canonical source.
- Skipping C6 (no hallucinations): never accept calls to functions/APIs/URLs
  that were not executed or verified to exist.
- Treating the gate as optional for "small" changes — it applies to every
  generated fragment (function, class, script, config).
- A deviation (omitting an item) must be documented, not silent. See
  `governance/deviations.md`.

## Verification
- The human received the C1-C6 gate and signed off (or a deviation is recorded).
- `AGENTS.md` exists and carries the project's style/restrictions.
- No code was committed/accepted without the gate passing.
