# AI Toolchain Setup & Portfolio Initialization

I’m using this repository as a personal log of how I set up an AI-assisted development environment and initialized a portfolio-ready Git workflow. I prepared it for a **100Hires** technical assessment so I could show how I work with modern AI tooling, version control, and how I troubleshoot when written instructions don’t quite match what I see in the product.

---

## Tools I installed

These are the tools I chose to demonstrate in my toolchain:

| Tool | How I’m using it |
|------|------------------|
| **Cursor IDE** | My main editor and AI-assisted dev environment—codebase context, chat, and composer/agent-style workflows. |
| **Claude** | I access Claude **inside Cursor’s core** (I configured it under **Settings → Models**), not as a bolt-on I had to hunt for separately. I use it for reasoning, refactoring, and writing or tightening documentation. |
| **Codex** | I explored Codex as part of Cursor’s **model configuration**—another option alongside other providers for code generation and pair-programming style help. |

---

## Steps I completed

1. **I installed Cursor IDE** from the official source. I wanted a legitimate build with normal updates and a clear trust path for the binary I’m running daily.
2. **I configured AI models in Cursor’s settings**—picking providers/models and preferences so my environment matched what the assessment asked me to demonstrate.
3. **I initialized a local Git repository** and **connected it to GitHub** so I had remote backup, a clean link to submit, and a place I could iterate without losing work on one machine.
4. **I explored how Claude and Codex actually show up in Cursor**—through the built-in model routing, chat, and composer-style flows—rather than assuming everything had to arrive as a classic marketplace extension.

---

## Challenges & solutions

### What I ran into

The instructions I received pointed me toward the **Extensions** marketplace and suggested I search for things like **“Claude Code”** and **“Codex”** as if they were standard, installable VS Code–style extensions.

### What I did about it

When I searched for **“Claude Code”** in the extensions marketplace, I noticed it **wasn’t appearing** the way I expected—no obvious, plug-and-play listing that matched the wording in the brief. I hit a similar mismatch when I went looking for **“Codex”** as a discrete extension with a neat one-click install story.

After some research, I realized **Claude is now integrated natively into Cursor** (for me, that surfaced most clearly under **Settings → Cursor Settings → Models**). That explained the gap: I could still use Claude heavily inside the IDE even though my marketplace search wasn’t handing me a tidy “Claude” extension package.

For **“Claude Code”** specifically, I read around and connected the dots: a lot of what people label “Claude Code” maps to **CLI workflows or agent-style coding** (terminal tools, or Cursor’s **Composer / Agent** experiences) rather than a single marketplace SKU. So I stopped treating “find the extension” as the only success path and instead **validated the outcome I cared about**—reliable AI pair programming—through the surfaces Cursor actually supports: model selection, in-editor chat, and composer/agent features.

For **Codex**, I landed on the same mental model: I treat it as a **capability inside Cursor’s model ecosystem**, wired through settings and availability rules, not necessarily something I install like a traditional extension with a fixed store title. Once I reframed it that way, configuration felt predictable again.

**My takeaway:** when documentation lags the shipping product, I get the fastest progress by checking **where the vendor exposes the feature today** (models panel, agents, CLI) instead of treating older extension names as the source of truth.

### Reflection

I’m finding that **self-led research** matters more every month in this space. Release cadences are fast, names change, and “extension vs. native” packaging shifts. When I hit a mismatch, I default to current UI paths, release notes, and official docs—then I write down what I learned, which is exactly what I’m doing here. I’d rather own the discrepancy transparently than pretend the playbook was perfect; that’s how I stay productive when the toolchain keeps evolving.

---

## Cloning this repo

I connected this project to GitHub; below is the exact clone sequence I used (and what I’d use again on a fresh machine):

```bash
git clone https://github.com/ibrahimsyafiq15/100Hires-Test.git
cd 100Hires-Test
```

---

## About this log

I prepared this README for the **100Hires** technical assessment: it’s my record of toolchain setup, Git/GitHub initialization, and how I proactively worked through the extension-vs-native integration mismatch I hit along the way.
