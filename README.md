# Agent-Skill — RivectumRWA Hermes Skills

Hermes skills for the [RivectumRWA](https://github.com/rivectumRWA/rivectumRWA) protocol. These skills power AI agent interactions across the ecosystem — protocol explainers, dashboard guides, CLI operations, and troubleshooting.

## Who is this for?

| Audience | Skills to Use | Use Case |
|----------|--------------|----------|
| **End Users** | `rivectum-web`, `rivectum-faq` | Wallet connection, deposits, withdrawals, Copilot help |
| **Investors / Due Diligence** | `rivectum-protocol`, `rivectum-web` | Understand the protocol mechanics, strategy, risk model |
| **Developers / Operators** | `rivectum-rwa-cli`, `rivectum-protocol` | CLI operations, rebalance monitoring, contract interaction |
| **Integrators / Partners** | `rivectum-protocol`, `rivectum-rwa-cli` | API integration, white-label deployment, vault querying |

## Skill Structure

Each skill lives in `Hermes/<skill-name>/SKILL.md` and follows the standard Hermes format:

```yaml
---
name: skill-name
description: What the skill does
version: "1.0.0"
author: project
license: MIT
metadata:
  hermes:
    category: defi
    tags: [...]
    related_skills: [...]
    requires_toolsets: [...]
---
```

## Available Skills

### 📘 `rivectum-protocol` — Protocol Guide

**Plain-language explainer of how RivectumRWA works.** Covers the vault architecture, 60/40 allocation strategy, autonomous agent loop, supported assets (USDC + ERC-4626 wrappers), security model, and network configuration.

- **When to use**: Explaining the protocol to new users, investors, or partners. Understanding how funds flow between vault, agent, and dashboard.
- **When NOT to use**: For wallet connection issues → `rivectum-web`. For CLI commands → `rivectum-rwa-cli`. For stuck transactions → `rivectum-faq`.

### 🖥️ `rivectum-web` — Dashboard User Guide

**Complete walkthrough of the RivectumRWA dashboard at [app.rivectum.xyz](https://app.rivectum.xyz).** Covers wallet connection (Reown AppKit), deposit/withdraw flows, portfolio monitoring, Copilot interaction, API key management, and all dashboard pages.

- **When to use**: Onboarding new dashboard users, navigating specific pages, understanding Copilot features, setting up API keys for CLI.
- **When NOT to use**: For protocol mechanics → `rivectum-protocol`. For CLI commands → `rivectum-rwa-cli`. For troubleshooting → `rivectum-faq`.

### 🔧 `rivectum-faq` — Troubleshooting Guide

**On-the-spot triage for when something goes wrong.** Covers wallet disconnects, stuck deposits, withdrawal delays, Copilot not responding, wrong balances, CLI API key errors, and network issues.

- **When to use**: When a user reports "it's not working." Before escalating to developers. As first-line support reference.
- **When NOT to use**: For feature exploration → `rivectum-web`. For learning how the protocol works → `rivectum-protocol`. For CLI operation → `rivectum-rwa-cli`.

### ⚙️ `rivectum-rwa-cli` — CLI Operator Guide

**Command-line interface for vault interaction and agent control.** Covers installation (`npm install -g rivectum-cli`), all commands (balance, deposit, withdraw, rebalance, status), safety model (read-only vs write), LLM provider setup (OpenAI, Anthropic, Ollama), error codes, and verification checklist.

- **When to use**: Operating the vault from terminal, scripting rebalance cycles, monitoring agent status, using AI-assisted CLI commands.
- **When NOT to use**: For dashboard operations → `rivectum-web`. For protocol explanations → `rivectum-protocol`. For troubleshooting → `rivectum-faq`.

## Cross-Skill Routing

```
User asks → Route to:
  "What is RivectumRWA?"              → rivectum-protocol
  "How do I deposit?"                 → rivectum-web
  "My transaction is stuck"           → rivectum-faq
  "How do I run the agent CLI?"       → rivectum-rwa-cli
  "What's the allocation strategy?"   → rivectum-protocol
  "Copilot isn't working"             → rivectum-faq
  "Show me the vault balance"         → rivectum-rwa-cli
  "How do I withdraw?"                → rivectum-web
  "Is my money safe?"                 → rivectum-protocol
```

## Repository Structure

```
Agent-Skill/
├── README.md              ← This file
└── Hermes/
    ├── rivectum-protocol/
    │   └── SKILL.md       ← Protocol explainer
    ├── rivectum-web/
    │   └── SKILL.md       ← Dashboard guide
    ├── rivectum-faq/
    │   └── SKILL.md       ← Troubleshooting
    └── rivectum-rwa-cli/
        └── SKILL.md       ← CLI operator guide
```

## Related Repositories

- **Main Protocol**: [github.com/rivectumRWA/rivectumRWA](https://github.com/rivectumRWA/rivectumRWA) — contracts, agent, web dashboard, CLI source
- **Live App**: [app.rivectum.xyz](https://app.rivectum.xyz) — Base Sepolia dashboard
- **CLI Package**: `npm install -g rivectum-cli`

## Version

All skills: `v1.0.0`

---

Built for the RivectumRWA ecosystem. MIT License.
