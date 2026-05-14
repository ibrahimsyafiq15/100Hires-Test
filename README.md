# AI Toolchain Setup & Portfolio Initialization

This repository documents the setup of an AI-assisted development environment and the initialization of a portfolio-ready Git workflow. It is prepared as part of a technical assessment demonstrating practical familiarity with modern AI tooling, version control, and self-directed problem solving when official instructions diverge from current product behavior.

---

## Tools Installed

| Tool | Role in this workflow |
|------|------------------------|
| **Cursor IDE** | Primary editor and AI-assisted development environment (codebase context, chat, agent/composer workflows). |
| **Claude** | Large language model integrated **natively** into Cursor (configured via **Settings → Models**), used for reasoning, refactoring, and documentation tasks. |
| **Codex** | Model family available within Cursor’s model configuration for code generation and assistance alongside other providers. |

---

## Steps Completed

1. **Installed Cursor IDE** from the official source to ensure authentic builds, updates, and security posture.
2. **Configured AI models within Cursor settings**, including provider/model selection and preferences aligned with the assessment requirements.
3. **Initialized a local Git repository** and **connected it to GitHub** for remote backup, collaboration, and submission of assessment artifacts.
4. **Explored Claude and Codex integration** through Cursor’s built-in model routing, chat, and composer-style workflows rather than legacy extension-only assumptions.

---

## Challenges & Solutions

### Issue

The assessment materials directed searching the **Extensions** marketplace for **“Claude Code”** and **“Codex”** as if they were conventional, installable VS Code–style extensions. In practice, **those entries did not appear** as discrete, plug-and-play marketplace extensions matching those exact names and expectations.

### Research & Solution

- **Claude in Cursor**  
  Current Cursor versions expose Claude **as a first-class model option in the core product** (typically under **Settings → Cursor Settings → Models**), not as a separate “Claude extension” required for basic use. This explains why a marketplace-only search can return no obvious match while Claude remains fully usable inside the IDE.

- **“Claude Code” vs. day-to-day IDE usage**  
  Where documentation or hiring materials refer to “Claude Code,” that naming often maps to **CLI-oriented or agent-style coding workflows** (for example, terminal-based tools or Cursor’s **Composer / Agent** surfaces) rather than a single marketplace SKU. The practical resolution was to **align the assessment goal** (AI pair programming) with **Cursor’s supported integration paths**: model selection in settings, in-editor chat, and composer/agent features.

- **Codex**  
  Similarly, **Codex** is treated as a **model capability inside Cursor’s model ecosystem**, not necessarily a standalone extension with a fixed marketplace title. Configuration and availability follow Cursor’s current provider and subscription model rather than a one-size-fits-all extension install step.

**Takeaway:** When instructions lag the shipping product, the reliable approach is to verify **where the vendor actually surfaces the capability** (models panel, built-in agents, CLI) instead of assuming the documentation’s extension names are canonical.

### Reflection

AI toolchains change quickly: naming, packaging (extension vs. native), and default entry points shift between releases. **Self-led research**—reading current release notes, settings UI, and official docs—reduces friction and produces defensible documentation for stakeholders (including hiring teams) who may be working from slightly outdated playbooks. Treating discrepancies as **expected integration work** rather than blockers is part of operating effectively in this space.

---

## Repository Usage

Clone this repository and open it in Cursor to reproduce the documented environment:

```bash
git clone https://github.com/ibrahimsyafiq15/100Hires-Test.git
cd 100Hires-Test
```

---

## Author

Prepared for the **100Hires** technical assessment: AI toolchain setup, Git/GitHub initialization, and transparent documentation of integration findings.
