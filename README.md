# Build vs Buy Decision Model - AI Agent Skill

This repository contains an advanced **Agent Skill** designed to empower AI Coding Agents with a rigorous, multicriteria decision model for technology governance. It helps systematically evaluate whether to **Build, Buy, Rent, or Partner** for a specific technology initiative.

By installing this skill, your agent will natively adopt a strategic framework measuring:
- Strategic Value (SVS)
- Internal Capability (ICS)
- Technology Maturity (TMAS)
- Economic Attractiveness (EAS)
- Control, Compliance & Sovereignty (CCSS)
- Risk Exposure (RES)
- Flexibility & Reversibility (FRS)

Crucially, the skill embeds strict behavioral rules, structurally mandating the AI agent to query real-time external economic data, benchmark industry realities, and perform mathematical guardrail checks before formulating a final **Executive Decision Package**.

## Installation

This skill adheres to the [Vercel Labs Agent Skills framework](https://skills.sh), making it seamlessly, universally compatible with over 40+ leading AI Agent interfaces and IDEs.

To install this skill globally across all auto-detected agents on your machine, simply run:

```bash
npx skills add yannickhuchard/build_vs_buy
```

*(Note: If you are testing this locally on your hard drive before pushing to GitHub, you can use `npx skills add D:\development\build_vs_buy`)*

### Targeting Specific Agentic IDEs

If you want to inject the skill specifically into your preferred daily driver rather than across all tools, you can use the `-a` (agent) target flag.

Here are the installation commands for the primary ecosystems:

- **Antigravity:** `npx skills add yannickhuchard/build_vs_buy -a antigravity`
- **Claude Code:** `npx skills add yannickhuchard/build_vs_buy -a claude-code`
- **Codex:** `npx skills add yannickhuchard/build_vs_buy -a codex`
- **Cursor:** `npx skills add yannickhuchard/build_vs_buy -a cursor`
- **Gemini CLI:** `npx skills add yannickhuchard/build_vs_buy -a gemini-cli`
- **Mistral Vibe:** `npx skills add yannickhuchard/build_vs_buy -a mistral-vibe`
- **OpenCode:** `npx skills add yannickhuchard/build_vs_buy -a opencode`

## Usage

Once installed, simply prompt your Agent:
> *"Run the Build vs Buy decision model for our proposed new Cloud CRM platform. We are a medium-sized enterprise in France."*

The agent will seamlessly inject the skill into its context window, browse the web for real-time market/labor statistics, calculate the multidimensional utility score, cross-check mandatory regulatory/sovereignty rules, and deliver a comprehensive **Executive Summary**.
