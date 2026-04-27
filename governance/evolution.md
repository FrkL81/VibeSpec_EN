# Evolution and Versioning of the VibeSpec Standard

## Philosophy

VibeSpec is a living standard. Technology, tools, and industry practices change; the standard must adapt without losing stability. Evolution follows principle **P7 – Continuous improvement of the process itself**.

## Review cycle

- **Minor review (quarterly)**: the team evaluates accumulated deviations, adoption metrics, and lessons learned. Proposes adjustments to criteria, thresholds, or checklists.
- **Major review (annual)**: the main version of the standard is updated, new phases are incorporated if the industry has consolidated them, and it is published to the community.

## Change process

1. **Proposal**: any team member opens an issue in the repository explaining the suggested change, its motivation, and evidence (data, incidents, references).
2. **Discussion**: comment period of at least two weeks for minor changes, one month for major changes.
3. **Adoption**: if consensus is reached, the corresponding document is updated (`vibespec-lite.md`, `vibespec-pro.md`, or `vibespec-check.md`), the version is incremented, and the team is notified.
4. **Record**: the change is documented in a `CHANGELOG.md` at the repository root.

## Versioning

A **MAJOR.MINOR** scheme is followed:

- **MAJOR**: structural change (new checklist phase, new principle, role redefinition).
- **MINOR**: criteria adjustments, wording, thresholds, examples.
"Skills" must also be versioned alongside the standard, since a change in the Markdown checklist must be reflected in the agent's prompt.

**Current version:** `1.0` (April 2026).

## Compatibility

A MAJOR version may require re-qualification of the team's maturity level. MINOR versions are backward compatible (existing checklists remain valid, with added or refined criteria).

---
*Evolution guide. Last updated: 2026‑04‑24.*
