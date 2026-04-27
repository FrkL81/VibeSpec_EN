# Adoption Path and Maturity Metrics

## Adoption Levels

| Level | Name | Team Profile | Active Checklist Phases | Expected Compliance Metric |
| ----- | ---- | ------------ | ----------------------- | -------------------------- |
| 1 | **VibeSpec Lite** | Beginner, small project | C1‑C6 | ≥ 90% of PRs |
| 2 | **VibeSpec Structured** | Medium team, growing project | Lite + P, F | ≥ 85% of PRs |
| 3 | **VibeSpec Pro** | Enterprise, mission-critical | All | ≥ 80% of PRs (due to complexity) |

## How to level up

1. Master the current level for at least two sprints.
2. Incorporate the new checklist phase and measure impact (defects, review time).
3. Automate everything possible before adding more manual controls.
4. Review and approve the advancement in the team retrospective.

## Success Metrics

| Metric | Lite Level | Pro Level |
| ------- | ---------- | --------- |
| **% PRs with completed checklist** | > 90% | > 80% |
| **Escaped defect rate** (generated code) | Measure for baseline | Reduce relative to baseline |
| **Average review time (min/PR)** | Should not double | Keep < 150% of value without AI |
| **Recorded vs. resolved technical debt** | Build awareness | Ratio < 1.5 (resolve at least 40% per sprint) |

## Early warning indicators

- More than 20% of PRs without checklist → return to fundamentals.
- Increase in production defects coinciding with AI adoption → reinforce verification.
- Review fatigue → automate repetitive checks (linters, scanners, tests).

---

*Adoption guide. Last updated: 2026‑04‑24.*
