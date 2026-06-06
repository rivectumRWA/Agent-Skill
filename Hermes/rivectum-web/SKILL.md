---
name: rivectum-web
description: >
  Use when a user wants to understand or use the RivectumRWA web dashboard,
  navigate its pages, connect a wallet, inspect vault activity, or ask the
  floating Rivectum Copilot questions about the protocol and portfolio.
metadata:
  hermes:
    category: defi
    tags:
      - rwa
      - defi
      - vault
      - dashboard
      - base-sepolia
    related_skills:
      - rivectum-rwa-cli
    requires_toolsets:
      - browser
---

# RivectumRWA Web Dashboard

## overview

RivectumRWA is a user-facing web dashboard for an autonomous RWA allocation protocol.
It shows how your vault position is performing, where capital is allocated, and what
recent agent activity has happened on Base Sepolia.

The dashboard lives at:
https://app.rivectum.xyz

Use this skill when you want to:

- open the live dashboard
- connect a wallet
- deposit or withdraw from the vault
- inspect allocation and yield views
- check activity, risk, registry, or analytics pages
- ask Rivectum Copilot questions from inside the app

This dashboard is a Base Sepolia demo surface.
Treat it as testnet-only unless the product explicitly says otherwise.

## what you will see

The main experience is centered around a vault dashboard.
It combines account action, portfolio visibility, and protocol telemetry.

Common dashboard elements include:

- a KPI strip with TVL, heartbeat, and yield
- deposit and withdraw cards
- an allocation pie chart
- a performance chart
- APY comparison and display
- a recent activity feed
- strategy notes and signal summaries
- contract and network information
- a floating Copilot panel for questions

## getting started

1. Open https://app.rivectum.xyz in your browser.
2. Connect a wallet using Reown AppKit.
3. Make sure the wallet is on Base Sepolia.
4. Approve the network switch if prompted.
5. Wait for the dashboard to finish loading live data.

### wallet connection

The dashboard uses wallet-based access.
You do not need a username or password.
You only need a compatible wallet such as:

- MetaMask
- Coinbase Wallet
- Rainbow
- Rabby
- any wallet supported through Reown AppKit

### network requirement

The dashboard is built for Base Sepolia.
If your wallet is on a different network, switch it before depositing or reading live vault data.

If you stay on the wrong chain, the dashboard may show incomplete data or disabled actions.

### first-time checklist

- wallet connected
- Base Sepolia selected
- test USDC available if you want to deposit
- enough ETH for gas on Base Sepolia
- dashboard data loaded successfully

## navigation map

The sidebar is the fastest way to move through the app.
Each page focuses on one part of the protocol.

Available pages:

- overview `/`
- vault `/vault`
- allocations `/allocations`
- activity `/activity`
- strategy `/strategy`
- risk `/risk`
- registry `/registry`
- settings `/settings`
- analytics `/analytics`
- copilot `floating panel`

## page guide

### overview `/`

The overview page is the main home screen.
It is the best place to get a quick read on the protocol.

What it shows:

- KPI strip
- deposit card
- withdraw card
- allocation card
- performance chart
- APY display
- activity feed
- strategy summary
- contract info
- owner panel when relevant

Use this page when you want a single-screen summary of the vault.
It answers the question: "what is happening right now?"

Typical actions on this page:

- review vault health
- start a deposit
- preview a withdrawal
- scan recent rebalances
- compare APY signals
- confirm the current allocation split

### vault `/vault`

The vault page is the most detailed read surface for the deployed contract.
It focuses on state, composition, and previews.

What it shows:

- vault TVL
- total supply
- share price
- next nonce
- vault state grid
- underlying composition
- preview simulator
- yield leaderboard
- vault reference information
- contract address display

Use this page when you want to understand the vault as a financial container.
It is helpful before making a large deposit or checking how shares behave.

Look here for:

- live vault state
- how the underlyings are split
- how share previews are estimated
- which underlyings are currently strongest

### allocations `/allocations`

The allocations page shows the current split across approved underlyings.

What it shows:

- allocation pie chart
- underlying summary cards
- target weights
- live rebalance outcome
- registry-linked approved assets

Use this page when you want to see where capital is actually deployed.
It is a quick answer to the question: "how is the vault divided right now?"

This page is especially useful after a rebalance.
You can compare the live split against the intended strategy.

### activity `/activity`

The activity page is the protocol timeline.
It lists signed intent decisions and their outcomes.

What it shows:

- rebalance history
- transaction status
- timestamps
- nonce history
- allocation changes
- revert reasons when something fails
- BaseScan links for on-chain verification

Use this page when you want to audit what the agent did.
It is the best place to verify that a rebalance was submitted and confirmed.

Filters help you narrow the feed.
You can focus on:

- all entries
- successful entries
- failed entries
- pending entries

### strategy `/strategy`

The strategy page explains how the agent is deciding.
It focuses on current signals and the logic behind allocation shifts.

What it shows:

- APY history
- execution cadence
- strategy card
- performance chart
- current signal summary
- next nonce context

The current strategy is centered on a 60/40 style allocation.
The agent may prefer one underlying over another when the signal changes.

Use this page when you want to understand:

- why the vault is leaning toward a specific underlying
- what the signal stack looks like
- whether the agent is in a stable or changing regime

### risk `/risk`

The risk page shows how the protocol judges exposure.
It is the clearest place to check concentration and compliance posture.

What it shows:

- overall risk score
- per-asset risk level
- exposure limits
- success rate
- compliance issues
- last decision timestamp
- explanatory risk notes

Use this page when you want to answer:

- which assets are low risk or high risk
- whether any exposure limit is being stressed
- whether any compliance issue needs attention

If an asset exceeds its intended limit, that should stand out here.

### registry `/registry`

The registry page describes the approved RWA assets.
It is the protocol’s asset catalog.

What it shows:

- RWA asset cards
- asset category
- risk level
- description
- contract address
- BaseScan link
- live on-chain lookup from the vault

Use this page when you want to understand what each underlying actually represents.
It helps you compare asset class, risk profile, and token identity.

This is the right page for questions like:

- what asset is this?
- why is it in the vault?
- what risk tier does it belong to?

### settings `/settings`

The settings page is the control plane.
It stays intentionally narrow and focused.

What it shows:

- vault identity
- network context
- owner-only controls
- contract info
- API key management for CLI thin-client mode

This page is where you manage API keys if you want to use the CLI in thin-client mode.
That is the route from the web experience into terminal-based operations.

If you need terminal workflows, use the RivectumRWA CLI skill for the exact command flow.

### analytics `/analytics`

The analytics page is about Copilot usage.
It does not show vault yield.
It shows how the AI assistant is being used.

What it shows:

- total Copilot queries
- model call counts
- guarded queries
- error counts
- rate limit status
- estimated token usage
- estimated cost
- server uptime
- query breakdown

Use this page when you want to understand how the assistant is performing.
It is helpful for usage monitoring and operational visibility.

## copilot

Rivectum Copilot is the floating AI chat panel in the bottom-right corner.
It opens with the sparkles button.

### how to open it

- look for the sparkles button at the bottom-right
- click it to open the chat panel
- click it again or close the panel to hide it
- you can also use the sidebar Copilot entry

### what it can answer

Copilot is RWA-focused.
It is most useful for questions about:

- real-world asset tokenization
- vault strategy
- allocation logic
- APY and yield concepts
- activity and execution context
- vault mechanics

When a wallet is connected, Copilot becomes portfolio-aware.
That means it can answer questions using your connected position context.

Examples of portfolio-aware help:

- how much do I have deposited?
- how much can I withdraw?
- what is my current exposure?
- what is my current APY?

### example questions

- what is an RWA vault?
- how does Rivectum rebalance capital?
- what does the 60/40 strategy mean?
- why did the allocation change?
- what is my vault balance?
- how much can I withdraw right now?
- what assets are in the registry?
- is the vault on Base Sepolia?
- what does the risk score mean?
- what does this activity entry represent?

### what to expect

Copilot is designed to be helpful, but it is not a replacement for verifying on-chain data.
Use the activity, vault, allocations, and registry pages when you want to confirm facts.

## common workflows

### deposit flow

1. Open the dashboard.
2. Connect your wallet.
3. Make sure you are on Base Sepolia.
4. Open the deposit card.
5. Enter the amount of USDC you want to deposit.
6. Review the preview if shown.
7. Approve USDC spending if the wallet asks for it.
8. Confirm the deposit transaction.
9. Wait for the vault and activity views to update.

What to check after deposit:

- your share balance
- updated TVL
- allocation movement after the next rebalance
- a new activity record

### withdraw flow

1. Open the dashboard.
2. Make sure your wallet is connected.
3. Open the withdraw card.
4. Choose the amount to withdraw.
5. Review the preview.
6. Confirm the withdrawal.
7. Check your wallet balance after confirmation.

What to check after withdraw:

- the transaction status
- the returned USDC amount
- any change to the share balance
- the updated vault state

### check APY

1. Open the overview page or the strategy page.
2. Compare the APY display with the underlyings.
3. Visit the vault page for the yield leaderboard.
4. Use allocations and activity to see whether the yield signal changed.
5. Use Copilot if you want a plain-language explanation.

Good APY checks usually answer:

- which underlying looks strongest
- whether the signal is fresh
- whether a rebalance has already reflected the new rate

## settings and API keys

Settings includes API key management for CLI thin-client mode.
This is useful if you want the CLI to work without local private key handling.

Typical web-side flow:

- open settings
- generate a key
- copy it once
- store it safely
- use it from the CLI when needed
- revoke it when you no longer need it

CLI usage belongs in the CLI skill, but the web setting is where the key lifecycle starts.

```bash
rivectum --api-key KEY
rivectum --api-key KEY --json
```

Keep API keys private.
Do not paste them into public chat or shared documents.

## environment and requirements

You only need a wallet and access to Base Sepolia.

Recommended wallets:

- MetaMask
- Coinbase Wallet
- Rainbow
- Rabby
- another Reown AppKit-compatible wallet

Recommended conditions:

- wallet connected
- Base Sepolia selected
- enough test ETH for gas
- test USDC available if you plan to deposit
- browser permissions enabled for wallet popups

## practical tips

- If data looks stale, refresh the page after a few moments.
- If wallet actions are disabled, re-check the connected network.
- If Copilot is not responding, try reopening the panel.
- If the activity feed looks empty, confirm the vault has recent decisions.
- If a page shows demo data, remember it may be seed data, not a live chain read.
- Use BaseScan links for independent verification of transactions.
- Use the registry page to learn what each underlying represents.

## When to Use This Skill

**Use `rivectum-web` when:**

- You're onboarding a new user and need to walk them through the dashboard
- A user asks "How do I deposit?" or "Where can I see my portfolio?"
- You need to explain what each page does (Dashboard, Vault, History, etc.)
- Someone asks about wallet connection, Reown AppKit, or signing transactions
- You're demoing the dapp to investors or partners
- You need to guide API key creation for CLI access
- A user asks how to use the Copilot (what to ask, what it can do)

**Do NOT use this skill when:**

- The question is about how the protocol allocates between assets (→ use `rivectum-protocol`)
- The user has a CLI error or setup problem (→ use `rivectum-rwa-cli`)
- The user reports a stuck transaction, missing balance, or signing failure (→ use `rivectum-faq`)
- You're asked about smart contract internals (→ read `contracts/src/Vault.sol`)
- The question is about agent strategy logic or rebalance schedules (→ read `agent/src/strategy.ts`)

---

## Page Navigation Map

| Page | Route | What It Shows |
|------|-------|---------------|
| Dashboard | `/dashboard` | Portfolio overview, vault stats, Copilot chat |
| Vault | `/vault` | Deposit/withdraw interface, APY display, vault capacity |
| History | `/history` | Transaction log with filter by type (deposit/withdraw/rebalance) |
| Copilot | `/copilot` | Dedicated chat interface with command suggestions |
| Settings | `/settings` | API keys, user preferences, wallet info |
| Referral | `/referral` | Referral code and earnings tracker |
| Leaderboard | `/leaderboard` | Top depositors ranking |

## short reminder

RivectumRWA is a Base Sepolia vault dashboard.
Connect your wallet, review the vault, inspect allocations, and use Copilot when you want a plain-language guide.
