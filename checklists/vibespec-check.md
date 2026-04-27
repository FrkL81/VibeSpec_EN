# VibeSpec Check — Master Verification Checklist

Apply the corresponding block after each Human↔AI cycle.

---

## Code Generation (Lite + Pro)

| # | Criterion | How to verify | Acceptance threshold | If it fails… |
| - | -------- | ---------------- | -------------------- | --------- |
| C1 | Readability and standards | Linter + visual review | No style errors | Reformat |
| C2 | Functional correctness | Run tests or test manually | Does what was requested | Correct with more context |
| C3 | Error handling | Review error paths | No empty catch blocks | Add error handling |
| C4 | Basic security | Visual inspection for secrets/vulns | No passwords, fake URLs, injections | Fix vulnerability |
| C5 | Secure dependencies | Verify against allowlist | No unknown or obsolete libraries | Substitute dependency |
| C6 | No hallucinations | Run and review APIs | No non-existent functions | Replace hallucinated parts |

---

## Planning / Architecture (Pro)

| # | Criterion | How to verify | Acceptance threshold | If it fails… |
| - | -------- | ---------------- | -------------------- | --------- |
| P1 | Documented intent | Inspect spec/prompt | Spec linked to proposal | Rebuild documentation |
| P2 | Alternatives considered | Review history | Comparative analysis recorded | Request alternatives |
| P3 | Alignment with constitution | Compare with CONSTITUTION.md | No unjustified violations | Reject proposal |
| P4 | Context feasibility | Verify prompt/files | All relevant systems mentioned | Enrich context |
| P5 | No over-engineering | Peer review | Simplest solution approved | Simplify specification |

---

## Feature Implementation (Pro)

| # | Criterion | How to verify | Acceptance threshold | If it fails… |
| - | -------- | ---------------- | -------------------- | --------- |
| F1 | Acceptance criteria covered | Criteria‑test mapping | All criteria have tests | Implement missing |
| F2 | Complete trace | Verify reference in commit | Link to issue/spec | Add trace |
| F3 | No regressions | Full suite | Zero failures | Fix or document change |
| F4 | Documentation updated | Docs diff | Reflects new functionality | Update docs |
| F5 | Technical debt evaluated | Maintainability review | Approved or debt recorded | Refactor or plan |

---

## Refactoring / Optimization (Pro)

| # | Criterion | How to verify | Acceptance threshold | If it fails… |
| - | -------- | ---------------- | -------------------- | --------- |
| R1 | Behavior preserved | Test suite | Zero regressions | Revert or adjust |
| R2 | Objective improvement | Compare metrics (complexity, duplication) | Metrics improve or stay same | Reconsider change |
| R3 | No new debt | SAST + review | Zero new warnings | Fix before merge |
| R4 | Impact review | Notify affected parties | Review received | Expand review |

---

## Debugging / Testing & Validation (Pro)

| # | Criterion | How to verify | Acceptance threshold | If it fails… |
| - | -------- | ---------------- | -------------------- | --------- |
| D1 | Validated diagnosis | Reproduction + evidence | Root cause explains symptoms | Iterate diagnosis |
| D2 | Adequate test coverage | Test review + mutation | Edge cases covered | Expand tests |
| D3 | No masking | Review diff | No empty catch blocks | Handle error properly |
| D4 | Regression prevented | Include specific test in commit | Test fails before, passes after | Add regression test |

---

## Deployment / Production Integration (Pro)

| # | Criterion | How to verify | Acceptance threshold | If it fails… |
| - | -------- | ---------------- | -------------------- | --------- |
| DP1 | Idempotency and atomicity | Run twice in staging | Second execution without errors | Fix script |
| DP2 | Secrets management | Automatic scanning | Zero exposed secrets | Remove and rotate |
| DP3 | Rollback plan defined | Simulation or document | Procedure tested | Design rollback |
| DP4 | Post‑deploy monitoring | Review alert configuration | Alerts for new KPIs | Configure before deploy |
| DP5 | Production change approval | Record in deployment tool | Approval recorded | Obtain authorization |

---

## How to use this list

1. Copy the table corresponding to your phase and paste it into the PR, issue, or task description.
2. Mark each item as passed (✅) or failed (❌).
3. For each ❌, add a comment with the corrective action taken.
4. If you decide to omit an item, document the deviation using the template `templates/deviation-template.md`.

---

*Master checklist. Last updated: 2026‑04‑24.*
