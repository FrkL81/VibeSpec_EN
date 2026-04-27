# VibeSpec Deviation Policy

Deviations are documented omissions of one or more verification criteria. They are legitimate and necessary; the standard does not seek rigidity but **conscious risk control**.

## 1. Guiding principle

> *An undocumented deviation is non-compliance.*
> *A documented deviation with technical justification is a professional decision.*

## 2. Deviation workflow

1. **Identify** the criterion that will not be met.
2. **Assess** the risk and existing safeguards.
3. **Document** using the template [`../checklists/templates/deviation-template.md`](../checklists/templates/deviation-template.md).
4. **Obtain approval** if the deviation is Pro-level. For Lite, self-approval with team notification is allowed.
5. **Attach** the deviation document to the corresponding PR or issue.
6. **Record** the link in the project's deviation log.

## 3. Approval levels

| Level of omitted criterion | Who approves? |
| -------------------------- | ------------- |
| Lite (C1‑C6) | Self-approval + notify team channel |
| Pro (all other phases) | Technical lead, architect, or designated reviewer |

## 4. Expiration and re-evaluation

- If the deviation is **temporary**, it must have an expiration date and a re-evaluation condition.
- **Permanent** deviations must be reviewed quarterly during the standard review to decide whether to incorporate them as a rule, adjust the standard, or eliminate the conditions that forced the deviation.

## 5. Audit

Accumulated deviations are a process health indicator. A high rate of deviations without standard improvement indicates friction. The team should review the complete collection quarterly and act accordingly.

---

*Deviation policy. Last updated: 2026‑04‑24.*
