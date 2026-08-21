# VibeSpec 🧠

![CodeBlast Header](assets/banner-dark_EN.png)

**The agentic development standard to mitigate cognitive technical debt.**

[![License](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](LICENSE.md)

🌍[Repositorio de VibeSpec en Español](https://github.com/FrkL81/VibeSpec_ES)

---

## 🧭 What is VibeSpec?

**VibeSpec** is the open standard for collaboration between humans and
artificial intelligence systems in software development. Born in 2026,
when programming no longer consists of writing code but of
**directing intent**, and AI agents have become teammates.

It defines **principles, roles, checklists, and metrics** that enable
any team—regardless of size, experience level, or chosen tool—to:

- Translate ideas into executable specifications (**Spec‑Driven Development**)
- Maintain human control over quality and security
- Learn to collaborate with AI agents progressively
- Scale from a rapid prototype to a mission-critical system

---

## 🚀 Why VibeSpec?

| Current Situation | With VibeSpec |
| ----------------- | ------------- |
| Each tool has its own vocabulary and workflow | **[Unified glossary](standard/glossary.md)** that maps common concepts across all platforms |
| "Vibe coding" produces unreviewed code that reaches production | **Mandatory checklists** that prevent risks without stifling creativity |
| The developer's role with AI is unclear | **New programmer role** as architect, auditor, and decision-maker |
| Lack of traceability in AI decisions | **Complete traceability** from intent to deployment |
| Steep and disorganized learning curve | **Lite → Pro adoption path** with maturity metrics |

---

## 📁 Repository Structure

```text
vibespec\
├── checklists\
│   ├── templates\
│   │   ├── example-deviation.md
│   │   ├── template-markdown.md
│   │   └── template-yaml.yaml
│   ├── README.md
│   └── vibespec-check.md
├── governance\
│   ├── adoption.md
│   ├── deviations.md
│   ├── evolution.md
│   └── README.md
├── skills\
│   ├── README.md
│   ├── vibespec-lite.md
│   └── vibespec-pro.md
├── hermes-skills\
│   └── vibespec\
│       ├── README.md
│       ├── vibespec-lite\
│       │   └── SKILL.md
│       ├── vibespec-pro\
│       │   └── SKILL.md
│       └── checklists\
├── standard\
│   ├── glossary.md
│   ├── prompt-templates.md
│   ├── vibespec-lite.md
│   └── vibespec-pro.md
├── LICENSE.md
├── README.md
└── TRADEMARK.md
```

---

## ⚡ Get Started in 2 Minutes

1. **Choose your level**
   - If you're a beginner or working on a small project → [`standard/vibespec-lite.md`](standard/vibespec-lite.md)
   - If you work in an enterprise or high-criticality environment → [`standard/vibespec-pro.md`](standard/vibespec-pro.md)

2. **Download the master checklist**
   [`checklists/vibespec-check.md`](checklists/vibespec-check.md) and paste it into your next PR.

3. **Create your context file**
   Add an `AGENTS.md` or `.cursor/rules` with the instructions the AI must follow.

4. **Install the VibeSpec Skill** in your agent (Cursor, Windsurf, Claude Code) to automate reminders.

5. **Use the Hermes Skills** (see below) if your agent is Hermes Agent, to load the standard as a native skill.

---

## 🤖 Skills for Hermes Agent

In addition to the system prompts for other IDEs, VibeSpec ships native
[Hermes Agent](https://github.com/NousResearch/hermes-agent) in
[`hermes-skills/vibespec/`](hermes-skills/vibespec/):

| Skill | Level | What it does |
| ----- | ----- | ------------ |
| [`vibespec-lite`](hermes-skills/vibespec/vibespec-lite/SKILL.md) | Lite | Applies the C1‑C6 gate and requires human verification before commit. |
| [`vibespec-pro`](hermes-skills/vibespec/vibespec-pro/SKILL.md) | Pro | Applies phase verification (P/R/F/D/DP) by reading the master checklist. |

See [`hermes-skills/vibespec/README.md`](hermes-skills/vibespec/README.md) for
the design (one skill parameterized by discipline, not one per field).

**Install in your Hermes profile (local):**

```bash
# Copy the skill folder into your profile
cp -r hermes-skills/vibespec/vibespec-lite \
     ~/.hermes/profiles/<your-profile>/skills/vibespec/
cp -r hermes-skills/vibespec/vibespec-pro \
     ~/.hermes/profiles/<your-profile>/skills/vibespec/
```

Or, from a Hermes session, ask it to load the skill with
`skill_view(name="vibespec-lite")`. The agent will read the canonical
checklist from `checklists/vibespec-check.md` instead of hardcoding it, so the
skill never drifts when you update the standard.

---

## 🎯 Core Principles

1. **Explicit intent** before execution
2. **Mandatory human verification** in every cycle
3. **Context as a versionable project asset**
4. **Traceability and change control** for all decisions
5. **Security by design** (Secure‑by‑Design)
6. **Human governance** of architectural decisions
7. **Continuous improvement** of the process itself

[View full development →](standard/vibespec-lite.md#2-core-principles)

---

## 🧑‍🚀 The New Role of the Programmer

The developer is no longer a code typist: they are the **context architect**,
the **security and stability auditor**, the **quality curator**, and the
**final decision-maker**. The AI proposes, but the responsibility—technical,
legal, and ethical—remains human.

---

## 📊 Maturity Metrics

| Level | Active Checklist | Expected Compliance |
| ----- | ---------------- | ------------------- |
| **Lite** | C1‑C6 | ≥ 90% of PRs |
| **Structured** | Lite + Planning + Functionality | ≥ 85% of PRs |
| **Pro** | All phases (including deployment) | ≥ 80% of PRs |

[Progressive adoption guide →](governance/adoption.md)

---

## 🤝 Contributing

VibeSpec is a living standard. If you find an area for improvement,
a new risk to cover, or want to share a useful template:

1. Open an *issue* describing your proposal.
2. Comment and discuss for two weeks (minor changes) or one month (major changes).
3. If consensus is reached, it will be integrated in the next revision.
Consult [`governance/evolution.md`](governance/evolution.md) for the
complete process.

---

## 📜 License

The standard content is under **Creative Commons BY 4.0**.
Code snippets are under **MIT**.
The **VibeSpec™** trademark has a usage policy in [`TRADEMARK.md`](TRADEMARK.md).

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## 💖 Support and Donations

VibeSpec is a free and open standard, created to solve a real problem:
bringing order to the chaos of AI-assisted programming.
If this standard saves you hours of review, helps you deploy with confidence,
or gives you a framework to train your team, **consider buying us a coffee**
via the link below:

[![Support on Gumroad](https://img.shields.io/badge/Support_on-Gumroad-ff90e8?style=for-the-badge&logo=gumroad&logoColor=black)](https://frkl81.gumroad.com/l/VibeSpecEN)

Every contribution allows us to maintain, improve, and share VibeSpec with
the community.

---

*Designed with the precision of a standard and a passion for clean code.*

*Created by Franklin A. Lara P. ([@FrkL81](https://github.com/FrkL81))*
