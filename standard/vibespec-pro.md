# VibeSpec Pro – Human/AI Collaborative Development Standard (Enterprise Level)

**Version 1.0**
**Extension of VibeSpec Lite**

---

## 1. Introduction

VibeSpec Pro extends the essential standard (VibeSpec Lite) to cover the complete lifecycle in enterprise, mission-critical, or multi-repository projects. It adopts all fundamental principles and adds advanced verification phases, quality metrics, and governance of the human-AI process.
This document assumes the team already applies principles P1‑P7 and checklists C1‑C6 defined in VibeSpec Lite. It does not repeat them; it complements them with planning, functionality, refactoring, debugging, and deployment phases, as well as a tiered adoption system and success metrics.

---

## 2. Principles (Reminder)

The seven principles of VibeSpec (P1‑P7) are universal and govern this level. They are detailed in `vibespec-lite.md` and summarized here:

- **P1** Explicit intent before execution
- **P2** Closed Human‑AI loop with mandatory verification
- **P3** Context as a project asset
- **P4** Traceability and change control
- **P5** Security by design (Secure‑by‑Design)
- **P6** Human governance of design decisions
- **P7** Continuous improvement of the process itself

---

## 3. The New Role of the Programmer (Enterprise Vision)

At the Pro level, the programmer consolidates as **context architect, security and stability auditor, quality curator, and final decision-maker**. In addition to the competencies described in Lite, they assume expanded responsibilities:

- **Enterprise AI governance**: regulatory compliance, deployment authorization, risk management.
- **Agent ecosystem design**: configuration of MCP, Skills, and custom agents.
- **Metrics and SLI supervision**: definition of indicators to evaluate the effectiveness of the human‑AI pairing.

---

## 4. Complementary Checklists (Pro Only)

Checklists marked with an asterisk (*) are exclusive to the Pro level and apply **without exception** after each AI interaction that generates artifacts in the phases they cover.

### 4.1 Planning / Architecture

(Checklist P1‑P5 from the complete standard)

| # | Criterion | Method | Threshold | Corrective Action |
| - | -------- | ------ | ------ | ----------------- |
| P1* | Documented intent | Inspect spec/prompt | Spec linked to proposal | Rebuild documentation |
| P2* | Alternatives considered | Review history | Comparative analysis recorded | Request alternatives |
| P3* | Alignment with constitution | Compare with CONSTITUTION.md | No unjustified violations | Reject proposal |
| P4* | Context feasibility | Verify prompt/files | All relevant systems mentioned | Enrich context |
| P5* | No over-engineering | Peer review | Simplest solution approved | Simplify specification |

### 4.2 Code Generation

(Identical to the C1‑C6 checklist from Lite; not repeated here.)

### 4.3 Feature Implementation

(Checklist F1‑F5 from the complete standard)

| # | Criterion | Method | Threshold | Corrective Action |
| - | -------- | ------ | ------ | ----------------- |
| F1* | Acceptance criteria covered | Criteria‑test mapping | All criteria have tests | Implement missing |
| F2* | Trace integrity | Verify reference in commit | Link to issue/spec | Add trace |
| F3* | Regression tests | Full suite | Zero failures | Fix or document change |
| F4* | Documentation updated | Docs diff | Reflects new functionality | Update docs |
| F5* | Technical debt review | Maintainability review | Approved or debt recorded | Refactor or plan |

### 4.4 Refactoring / Optimization

(Checklist R1‑R4)

| # | Criterion | Method | Threshold | Corrective Action |
| - | --------- | ------ | --------- | ----------------- |
| R1* | Behavior preserved | Test suite | Zero regressions | Revert or adjust |
| R2* | Objective improvement | Compare metrics | Metrics improve or stay same | Reconsider change |
| R3* | No new debt | SAST + review | Zero new warnings | Fix before merge |
| R4* | Impact review | Notify affected parties | Review received | Expand review |

### 4.5 Debugging / Testing & Validation

(Checklist D1‑D4)

| # | Criterion | Method | Threshold | Corrective Action |
| - | --------- | ------ | --------- | ----------------- |
| D1* | Validated diagnosis | Reproduction + evidence | Root cause explains symptoms | Iterate diagnosis |
| D2* | Adequate test coverage | Test review + mutation | Edge cases covered | Expand tests |
| D3* | No masking | Review diff | No empty catch blocks | Handle error properly |
| D4* | Regression prevented | Regression test in commit | Test fails before, passes after | Add regression test |

### 4.6 Deployment / Production Integration

(Checklist DP1‑DP5)

| # | Criterion | Method | Threshold | Corrective Action |
| - | -------- | ------ | ------ | ----------------- |
| DP1* | Idempotency and atomicity | Run twice in staging | Second execution without errors | Fix script |
| DP2* | Secrets management | Automatic scanning | Zero exposed secrets | Remove and rotate |
| DP3* | Rollback plan defined | Simulation/documentation | Procedure tested | Design rollback |
| DP4* | Post‑deploy monitoring | Review alert configuration | Alerts for new KPIs | Configure before deploy |
| DP5* | Production change approval | Record in deployment tool | Approval recorded | Obtain authorization |

---

## 5. Implementation Guide (Pro Level)

### 5.1 Progressive Adoption (Reminder)

VibeSpec Pro corresponds to level 3 (Advanced) of the adoption path. The team should have consolidated the Essential (Lite) and Structured levels.

**Maturity path:**

- **Level 1 – Essential**: principles P1‑P2, checklist C1‑C6, basic context (`AGENTS.md`).
- **Level 2 – Structured**: includes planning and functionality checklists, lightweight specifications.
- **Level 3 – Advanced (Pro)**: complete checklist catalog, mandatory traceability, metrics, MCP, deviation governance.

### 5.1.1 Specification-Driven Development (SDD) vs. Vibecoding
At the enterprise level, VibeSpec rejects *vibecoding* (informal, rapid delegation without review) in favor of **SDD**. The required cycle is: detailed specification precedes generation; the agent implements based on the spec, and the human validates against it. The *spec* is the core artifact.

### 5.2 Success Metrics

The following metrics are monitored, at minimum, once Pro level is reached:

- **Escaped defect rate** originating from AI-generated code.
- **PR review time** (should not spike).
- **Test coverage** and its evolution.
- **Recorded technical debt** (pending F5/R4 checklist tasks).
- **Standard adherence**: percentage of interactions with documented checklist.

### 5.3 Documented Flexibility and Governance

The standard is a baseline. Any omission of a Pro checklist item must be recorded as a **documented deviation** in the corresponding PR or issue, explaining:

- Which item is omitted.
- Why it is safe in that context.
- Date and responsible party authorizing it.

Frequent additions of new controls are consolidated in a quarterly standard review, which increments the version and communicates it to the team.

---

## 6. Conceptual References

- Secure‑by‑Design principles applied to AI outputs.
- Human‑in‑the‑loop as a requirement for trustworthy AI systems.
- Spec‑Driven Development and spec‑tasks‑code traceability.
- Model Context Protocol (MCP) for agent interoperability.
- GitOps and Infrastructure as Code for secure deployments.

---

*Living document. Last updated: 2026‑04‑24. Consult the repository for later versions.*
