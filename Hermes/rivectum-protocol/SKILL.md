---
name: rivectum-protocol
description: >
  Explain the RivectumRWA protocol in simple user-facing language: what the vault does,
  how the autonomous agent moves funds, how the 60/40 strategy works, and how users stay safe.
version: "1.0.0"
author: project
license: MIT
metadata:
  hermes:
    category: defi
    tags:
      - rwa
      - defi
      - vault
      - base-sepolia
      - autonomous-agent
      - protocol
    related_skills:
      - rivectum-rwa-cli
      - rivectum-web
    requires_toolsets: []
---

# RivectumRWA Protocol Guide

## What is RivectumRWA?

RivectumRWA is a simple vault protocol for tokenized real-world assets.

It is built for Base Sepolia testnet.

It is not mainnet.

It is not for real money.

Think of it like a digital safe for USDC.

You put USDC into the safe.

The safe gives you vault shares in return.

Those shares prove your claim on the assets inside.

The safe is managed by an always-on agent.

The agent is like a 24/7 money manager.

It looks for the better yield between two approved assets.

It then moves the vault into the better split.

The dashboard is the control center.

It shows the vault state, the agent choice, and the recent activity.

RivectumRWA is designed to be easy to understand.

It is also designed to be easy to verify.

You can see what the vault owns.

You can see what the agent decided.

You can withdraw when you want.

## When to Use / When NOT to Use

### ✅ Use this skill when:

- Someone asks **"what is RivectumRWA?"** or **"how does the protocol work?"**
- You need to explain the vault mechanism, yield strategy, or asset flow
- A user asks about security, risks, or network details
- You're writing documentation that requires a conceptual overview
- Someone mentions "rebalancing" or "Real World Asset" and needs education

### ❌ Do NOT use this skill when:

- The user wants to **perform a deposit or withdrawal** → use [`rivectum-web`](../rivectum-web/SKILL.md)
- The user has a **specific error or support issue** → use [`rivectum-faq`](../rivectum-faq/SKILL.md)
- The user wants to **run CLI commands** → use [`rivectum-rwa-cli`](../rivectum-rwa-cli/SKILL.md)
- The user asks about wallet connection or account setup → use [`rivectum-web`](../rivectum-web/SKILL.md)

## How It Works

### Step 1: You deposit USDC

You send USDC into the vault.

The vault accepts your deposit.

The vault gives you ERC-4626 shares.

Those shares are like a receipt.

They show how much of the vault belongs to you.

If the vault grows, your shares can become more valuable.

### Step 2: The agent watches yields

The agent checks the two allowed assets.

Those assets are mTBILL and mCREDIT.

The agent looks at their simulated APY.

APY means the expected yearly yield.

The agent compares the numbers again and again.

It does this on a regular schedule.

The current loop runs every 5 minutes.

### Step 3: The agent picks the best allocation

The agent chooses a simple split.

It uses a 60/40 style allocation.

No single asset can take more than 60%.

That means the vault never goes all-in on one asset.

If one asset looks better, it can get the larger share.

The other asset still keeps a meaningful part.

### Step 4: The agent signs and submits rebalance

The agent prepares an intent.

An intent is a signed instruction.

The vault checks that signature on-chain.

If the signature is valid, the rebalance can happen.

The vault redeems the old positions.

Then it re-deposits according to the new split.

Your funds move automatically inside the vault.

You do not need to click every rebalance by hand.

## The Strategy

The strategy is intentionally simple.

It is built to be understandable.

It is built to be predictable.

It is built to be safe for a demo setting.

The basic idea is 60/40.

One asset can be larger.

The other asset can be smaller.

But neither asset can exceed 60%.

That cap matters.

It prevents one asset from taking over everything.

It reduces concentration risk.

It gives the vault some diversification.

Diversification means not putting all eggs in one basket.

If one asset has a bad period, the other may help balance it.

If one asset has better yield, the vault can lean into it.

The strategy does not try to be clever.

It tries to be clear.

It tries to be stable.

It tries to be easy to inspect.

## The Assets

### mTBILL

mTBILL represents a treasury-bill style asset.

It is the more conservative choice.

It is meant to feel lower risk.

It is still a testnet asset.

It is not a real treasury instrument.

It is a mock representation for the demo.

### mCREDIT

mCREDIT represents a private-credit style asset.

It is the more aggressive choice.

It is meant to feel higher risk and higher reward.

It is still a testnet asset.

It is not a real credit fund.

It is a mock representation for the demo.

### Simple risk view

mTBILL is the calmer option.

mCREDIT is the riskier option.

The vault may shift between them.

The goal is to follow the better expected yield.

The 60% cap keeps the allocation balanced.

## Your Funds

When you deposit USDC, it goes into the vault.

The vault holds the assets for you.

Your wallet keeps the share token balance.

The shares represent your ownership.

More shares means a bigger claim on the vault.

Fewer shares means a smaller claim on the vault.

You can check your balance in the dashboard.

You can also see the total assets in the vault.

You can withdraw when you want.

Withdrawal burns your shares.

The vault gives you back the value you can redeem.

This is the standard ERC-4626 model.

It is designed to make deposits and withdrawals simple.

It also makes accounting easier.

Your USDC does not disappear.

It stays inside the vault system.

Only the allocation changes over time.

## The Agent

The agent is the protocol’s active manager.

It does the repetitive work.

It watches the assets.

It compares their yields.

It chooses an allocation.

It signs the rebalance intent.

It submits the rebalance to the vault.

The agent runs at 5 minute intervals.

That means it checks regularly.

It does not act randomly.

It follows the protocol rules.

If the agent stops, the vault stays safe.

Your funds do not vanish.

Your shares still exist.

The vault still holds the assets.

The only thing that stops is new rebalancing.

So the vault may become less active.

But it remains withdrawable.

## Security

The agent has limited permissions.

It can only request rebalance actions.

It cannot take user funds directly.

It cannot withdraw user funds for itself.

It cannot change the vault into a different system.

The vault checks the agent signature before acting.

That helps prevent unauthorized moves.

The owner can pause the vault.

Pausing is an emergency control.

It can stop rebalance activity.

It gives the operator time to respond.

Funds are always designed to remain withdrawable.

That is an important safety idea.

Even in a pause, users should still be able to exit.

The protocol is still a testnet demo.

So it should be treated carefully.

Do not assume production-grade protection.

Do not use real funds.

## Network

RivectumRWA runs on Base Sepolia testnet.

The chain ID is 84532.

This is only for testing and demo use.

It is not mainnet.

It is not a production chain for real deposits.

If you use the wrong network, things will fail.

If you use mainnet by mistake, that is not supported.

Always check the network before depositing.

Always check the dashboard labels.

Always remember this is testnet only.

## Key Terms

### Vault

A vault is the main holding place for funds.

It stores the assets and tracks ownership.

### Share

A share is your claim on the vault.

Shares work like a receipt plus ownership proof.

### Underlying

An underlying is an asset the vault can hold.

In this protocol, the underlyings are mTBILL and mCREDIT.

### APY

APY means Annual Percentage Yield.

It is the expected yearly return rate.

### Rebalance

A rebalance is a move from one split to another.

The vault shifts funds based on the agent choice.

### Intent

An intent is a signed instruction from the agent.

The vault uses it to verify the rebalance request.

### Agent DID

Agent DID is the identity used to authorize the agent.

The vault checks this identity before allowing rebalance.

## Quick Summary

Deposit USDC.

Receive vault shares.

Agent watches yields.

Agent picks a 60/40 split.

Vault verifies the signed intent.

Funds are reallocated automatically.

You can withdraw anytime.

The vault remains safe if the agent stops.

The whole system runs on Base Sepolia testnet.

## What the dashboard shows

The dashboard is your window into the protocol.

It shows the vault balance.

It shows the share supply.

It shows the current asset split.

It shows the latest agent decision.

It shows the recent rebalance history.

It helps users understand what the vault is doing.

It helps operators monitor the system.

It helps reviewers verify the demo flow.

## Why this protocol exists

RivectumRWA is a demo of agentic finance.

It shows how a vault can be managed automatically.

It shows how on-chain rules and off-chain decisions can work together.

It shows a simple RWA allocation loop.

It keeps the logic easy to explain.

It keeps the risk surface small for a demo.

It keeps the user experience clear.

## Related Skills

- [`rivectum-web`](../rivectum-web/SKILL.md) — Dashboard walkthrough, deposit/withdraw how-tos
- [`rivectum-faq`](../rivectum-faq/SKILL.md) — Troubleshooting common issues and errors
- [`rivectum-rwa-cli`](../rivectum-rwa-cli/SKILL.md) — CLI commands and operator automation

### Live App & Resources

- **Dashboard**: [https://app.rivectum.xyz](https://app.rivectum.xyz)
- **Vault**: `0xCe101Df4aaF8613198AEd73C7AfC1A43eA5ACCe8` on Base Sepolia
- **Docs**: `/github-push/docs/`

## User promise

The protocol should feel simple.

The protocol should feel transparent.

The protocol should feel withdrawable.

The protocol should feel testnet-safe.

The protocol should not pretend to be production.

The protocol should always make the network clear.

The protocol should always make the agent role clear.

The protocol should always make the vault role clear.
