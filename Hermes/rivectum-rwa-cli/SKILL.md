---
name: rivectum-rwa-cli
description: >
  Use when operating the RivectumRWA autonomous RWA allocation protocol from the command line -
  running agent rebalance cycles, checking vault health, using LLM-assisted analysis and recommendations,
  or managing deposits and withdrawals with the published rivectum-cli package.
version: "1.0.0"
author: project
license: MIT
platforms:
  - node
  - bun
required_environment_variables:
  - RPC_URL
  - VAULT_ADDRESS
  - USDC_ADDRESS
metadata:
  hermes:
    category: blockchain
    tags:
      - rwa
      - defi
      - vault
      - base-sepolia
      - on-chain
      - ethereum
      - autonomous-agent
    related_skills:
      - autonomous-ai-agent
    requires_toolsets:
      - bash
---

# RivectumRWA CLI

> Autonomous RWA allocation on Base Sepolia - operated from the command line with agent and user namespaces.

## Overview

The RivectumRWA CLI is the published `rivectum-cli` package (v0.1.2). It exposes two namespaces:

- **`agent`** - Operator commands for running the autonomous rebalance loop, inspecting decisions, and using LLM-assisted vault analysis.
- **`user`** - Vault participant commands for approving USDC, depositing, withdrawing, and checking balances.

Two execution modes are supported:

1. **Direct RPC mode** (default) - Signs and submits transactions directly to Base Sepolia via viem. Requires full `.env` configuration with private keys.
2. **Thin-client API mode** (`--api-key`) - Routes through the RivectumRWA web API at `https://app.rivectum.xyz`. Only needs an API key; no local private keys required.

## Install

### Primary install

```bash
npm install -g rivectum-cli
rivectum --help
```

### From source

```bash
cd rivectum-cli
bun install
cp .env.example .env   # Edit with your values
```

## When to Use

- Running or inspecting agent rebalance cycles (`agent tick`, `agent status`, `agent decisions`)
- Generating vault health reports (`agent analyze`)
- Explaining a specific decision (`agent explain --id <n>`)
- Getting operator recommendations (`agent suggest`)
- Managing vault user operations: deposit, withdraw, approve, balance, preview
- Querying vault state, decision history, share prices, and underlying allocations
- Integrating RivectumRWA into automation pipelines or Hermes operator workflows
- Debugging on-chain vault behavior via dry-run simulation

### Avoid When

- The user needs dashboard walkthroughs or onboarding → use `rivectum-web`
- The user asks "What is RivectumRWA?" or wants a protocol overview → use `rivectum-protocol`
- The user reports a stuck transaction or UI bug → use `rivectum-faq`
- You need smart contract development → use `forge` in `contracts/`
- You need to modify agent strategy logic → edit `agent/src/strategy.ts`

---

## Prerequisites

- **npm** 9+ for global installation, or **Bun** runtime (v1.0+) / **Node.js** 18+ if running from source
- `.env` file in the `rivectum-cli/` directory with required variables (see [Environment](#environment-variables))

## Command Reference

### Agent Namespace (Operator)

| Command | Description | Side Effects |
|---|---|---|
| `agent status` | Vault snapshot: totalAssets, totalSupply, whitelisted underlyings | **Read-only** |
| `agent decisions --limit <n> --status <status>` | Recent agent decisions from local SQLite DB, filterable by limit and status | **Read-only** |
| `agent analyze` | Generate a vault health report | **Read-only** |
| `agent explain --id <n>` | Explain a specific decision by ID | **Read-only** |
| `agent suggest` | Suggest operator actions based on the current vault state | **Read-only** |
| `agent tick` | Probe -> pick -> sign -> submit rebalance (dry-run by default) | **Dry-run** |
| `agent tick --broadcast --yes` | Execute actual on-chain rebalance transaction | **Write** |

### User Namespace (Vault Participant)

| Command | Description | Side Effects |
|---|---|---|
| `user preview --deposit <amt>` | Estimate shares receivable for a deposit | **Read-only** |
| `user preview --redeem <amt>` | Estimate assets receivable for a redemption | **Read-only** |
| `user balance` | Show USDC balance, vault shares, redeemable amount | **Read-only** |
| `user balance --address <addr>` | Check any address (no private key needed) | **Read-only** |
| `user approve --amount <amt> --yes` | Approve a specific USDC amount for the vault | **Write** |
| `user deposit --amount <amt> --auto-approve --yes` | Deposit USDC into the vault and approve first if needed | **Write** |
| `user withdraw --assets <amt> --yes` | Withdraw by asset amount | **Write** |
| `user withdraw --shares <amt> --yes` | Withdraw by share amount | **Write** |

### Global Flags

| Flag | Effect |
|---|---|
| `--json` | Output single JSON object on stdout; human messages to stderr |
| `--yes` | Skip confirmation prompts (required for write operations) |
| `--help` | Show command-specific help |
| `--broadcast` | Enable actual transaction broadcast (agent tick only) |
| `--api-key <key>` | Use thin-client mode via RivectumRWA web API |
| `--api-url <url>` | Override API base URL (default: `https://app.rivectum.xyz`) |

## Output Format

- **Default**: Colored ANSI tables and boxes for human reading.
- **JSON mode** (`--json`): Single JSON object on stdout, human messages on stderr. Use for pipeline integration.

```bash
# Human-friendly output
rivectum agent status

# Machine-readable output (pipe to jq)
rivectum agent status --json | jq '.totalAssets'
```

## Key Safety Model

- Read-only commands (`status`, `decisions`, `analyze`, `explain`, `suggest`, `preview`, `balance --address`) **never load private keys**
- Agent commands only access `AGENT_PRIVATE_KEY`, never `USER_PRIVATE_KEY`
- User commands only access `USER_PRIVATE_KEY`, never `AGENT_PRIVATE_KEY`
- `agent tick` defaults to **dry-run** - broadcasting requires explicit `--broadcast --yes`
- User write operations (`approve`, `deposit`, `withdraw`) require explicit `--yes` flag
- `user deposit --auto-approve` can reduce steps, but confirmation is still required for writes

## Common Workflows

### Check vault health

```bash
rivectum agent status --json
rivectum agent analyze --json
```

### Review decisions

```bash
rivectum agent decisions --limit 10
rivectum agent decisions --status approved --limit 5
rivectum agent explain --id 12
rivectum agent suggest
```

### Run agent rebalance (dry-run first)

```bash
rivectum agent tick                    # Dry-run: see what would happen
rivectum agent tick --broadcast --yes  # Execute on-chain for real
```

### Deposit into vault

```bash
rivectum user approve --amount 100 --yes
rivectum user deposit --amount 100 --auto-approve --yes
rivectum user balance
```

### Withdraw from vault

```bash
rivectum user withdraw --assets 50 --yes
```

### Check share price

```bash
rivectum user preview --deposit 100 --json
```

## LLM Command Setup

The `agent analyze`, `agent explain`, and `agent suggest` commands use a large language model (LLM) to interpret vault state and decisions. You must configure at least one LLM provider.

### Provider Options

| Provider | Environment Variable | Setup |
|----------|---------------------|-------|
| OpenAI | `OPENAI_API_KEY` | Get key from [platform.openai.com/api-keys](https://platform.openai.com/api-keys). Default model: `gpt-4o-mini`. |
| Anthropic | `ANTHROPIC_API_KEY` | Get key from [console.anthropic.com](https://console.anthropic.com). Default model: `claude-3-5-haiku-latest`. |
| Ollama (local) | `OLLAMA_HOST` | Install [Ollama](https://ollama.com), pull a model (`ollama pull llama3.2`), set `OLLAMA_HOST=http://localhost:11434`. |

The CLI auto-detects which providers are configured and selects the best available one. If multiple are configured, priority is: Anthropic > OpenAI > Ollama.

### Verification

```bash
# After setting up, verify LLM commands work:
rivectum agent analyze
# Expected: Returns vault health report with scores, not an error about missing keys
```

### No LLM Available

If no LLM provider is configured, `agent analyze`, `agent explain`, and `agent suggest` will exit with a helpful error message listing which variables to set. All other commands (status, balance, decisions, tick) work without LLM access.

---

## Error Codes

| Exit Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Generic error |
| 2 | User aborted / confirmation declined |
| 3 | Missing or invalid environment variable |
| 4 | RPC error |
| 5 | Transaction reverted |

## Environment Variables

| Variable | Required For | Description |
|---|---|---|
| `RPC_URL` | all commands | Base Sepolia RPC endpoint |
| `VAULT_ADDRESS` | all commands | RivectumRWA vault contract address |
| `USDC_ADDRESS` | user commands | USDC token address on Base Sepolia |
| `AGENT_PRIVATE_KEY` | `agent tick` | Agent signer private key (hex) |
| `USER_PRIVATE_KEY` | user write ops | User signer private key (hex) |
| `UNDERLYING_1` | `agent tick` | First whitelisted underlying token address |
| `UNDERLYING_2` | `agent tick` | Second whitelisted underlying token address |
| `DB_PATH` | `agent decisions` | Path to agent.db SQLite file |
| `OPENAI_API_KEY` | LLM commands | OpenAI key for `agent analyze`, `agent explain`, and `agent suggest` |
| `ANTHROPIC_API_KEY` | LLM commands | Anthropic key for `agent analyze`, `agent explain`, and `agent suggest` |
| `OLLAMA_HOST` | LLM commands | Local Ollama endpoint for on-device or self-hosted LLM use |

## Hermes Operator Integration

The agent namespace maps directly to a Hermes operator loop:

1. **Probe** - `agent status` reads current vault state
2. **Decide + Explain** - `agent analyze`, `agent explain`, and `agent suggest` help interpret the vault and decision history
3. **Execute** - `agent tick` runs the strategy and optionally broadcasts
4. **Audit** - `agent decisions` reads the decision log for learning

For autonomous operation, wrap in a cron-like schedule:

```bash
# Hourly status probe
rivectum agent status --json >> vault_history.jsonl

# Daily rebalance with dry-run first
rivectum agent tick && rivectum agent tick --broadcast --yes
```

---

## Common Pitfalls

1. **Forgetting `--yes` on write operations** - The CLI will prompt for confirmation and exit with code 2 unless `--yes` is provided. Write operations always require it; read operations ignore it.
2. **Using the wrong API base URL** - The thin-client API defaults to `https://app.rivectum.xyz`. Override only when you intentionally target another environment.
3. **Direct RPC vs thin-client confusion** - Direct RPC mode requires full `.env` with private keys. Thin-client mode (`--api-key`) only needs an API key and routes through the web backend. Mixing them produces confusing errors.
4. **Broadcasting without dry-run** - Always run `agent tick` without `--broadcast` first to review the proposed rebalance before committing on-chain.
5. **Wrong USDC address for Base Sepolia** - The CLI targets Base Sepolia testnet. Mainnet USDC addresses will fail or interact with the wrong contracts.
6. **RPC endpoint reliability** - Public Base Sepolia RPCs can be unreliable. Use a dedicated RPC provider for production agent loops.
7. **Private key exposure in shell history** - Never pass private keys as CLI arguments. Always use the `.env` file and ensure it is in `.gitignore`.

## Verification Checklist

- [ ] `.env` file exists in `rivectum-cli/` with all required variables populated
- [ ] `npm install -g rivectum-cli` succeeds and `rivectum --help` works
- [ ] `rivectum agent status` returns valid vault data
- [ ] `rivectum agent analyze` returns a health report
- [ ] `rivectum agent decisions --limit 5` returns filtered results
- [ ] `rivectum agent explain --id <n>` returns an explanation for a known decision
- [ ] `rivectum agent suggest` returns operator recommendations
- [ ] `rivectum user balance` returns non-error output
- [ ] Dry-run `agent tick` completes without RPC errors
- [ ] `--json` flag produces valid, parseable JSON
- [ ] Write operations always use `--yes` flag explicitly
- [ ] Private key files and `.env` are excluded from version control
