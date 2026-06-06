---
name: rivectum-faq
description: >
  User-facing FAQ and troubleshooting guide for RivectumRWA covering wallet setup,
  deposits, withdrawals, agent rebalancing, Copilot, the CLI, and common dashboard issues.
version: "1.0.0"
author: project
license: MIT
platforms:
  - web
  - cli
metadata:
  hermes:
    category: defi
    tags:
      - rwa
      - defi
      - vault
      - faq
      - troubleshooting
    related_skills:
      - rivectum-rwa-cli
      - rivectum-web
      - rivectum-protocol
    requires_toolsets: []
---

# RivectumRWA FAQ / Troubleshooting

> User-facing help for the RivectumRWA demo on Base Sepolia.
>
> This guide is for the dashboard, CLI, wallet connection, and protocol behavior.

## When to Use This Skill

**Use `rivectum-faq` when:**

- Something is not working — a transaction failed, a balance is wrong, the page won't load
- The wallet won't connect or keeps disconnecting
- A deposit or withdrawal is stuck or reverted
- Copilot is giving unexpected answers or not responding
- You need to verify something on-chain matches what the app shows
- You want a quick pre-check list before diving deeper

**Do NOT use this skill when:**

- You need step-by-step onboarding guidance (→ use `rivectum-web`)
- The question is "What does RivectumRWA do?" (→ use `rivectum-protocol`)
- You need CLI command syntax or environment setup (→ use `rivectum-rwa-cli`)
- You're reading smart contracts, writing new strategies, or deploying code (→ read the source)

This guide is organized as quick triage. Check the category that matches the symptom, then follow the resolution steps.

## Before you start

- This project runs on **Base Sepolia testnet only**.
- Real funds should never be used here.
- Most issues are caused by the wrong network, missing testnet USDC, or a slow RPC.
- If something looks stale, refresh the dashboard after checking the transaction on BaseScan.

---

## Wallet

### Wallet won't connect / 'Connect Wallet' button not working

**Short answer:** Check that your wallet is on Base Sepolia, try another browser, and make sure the extension is enabled.

**Detail:**
If the button does nothing, the wallet may be blocked by the browser or a wallet extension issue.
Base Sepolia must be selected before the app can read account and chain state.
If one browser fails, try a second browser or open the wallet extension directly.

### I connected but dashboard shows nothing

**Short answer:** You may need testnet USDC and a deposit first; the vault may also be empty.

**Detail:**
The dashboard only shows meaningful balances after the wallet has funds in the vault.
If your wallet has no testnet USDC, there may be nothing to deposit yet.
An empty vault can also make the activity and allocation sections look blank.

### Wrong network — how to switch to Base Sepolia?

**Short answer:** Add Base Sepolia in your wallet using chain ID 84532 and RPC https://sepolia.base.org.

**Detail:**
Some wallets do not auto-detect Base Sepolia.
Manually add the network, then switch to it before reconnecting the dashboard.
Once the wallet is on the right chain, the app should read the vault and token data normally.

### Wallet asks for the wrong token permissions

**Short answer:** You may be approving the wrong token or the wrong network.

**Detail:**
The demo uses testnet USDC on Base Sepolia.
If the token address or chain is mismatched, approval prompts may look unusual or fail.
Confirm you are not approving a mainnet asset by accident.

### Wallet connects, then disconnects immediately

**Short answer:** The session may be stale, or the wallet may be rejecting the site connection.

**Detail:**
Clear the site connection inside your wallet and reconnect.
Then hard refresh the dashboard and try again.
This often happens after chain switching or a browser privacy reset.

---

## Deposits & Withdrawals

### How do I get testnet USDC?

**Short answer:** Use the Circle Faucet at faucet.circle.com and select Base Sepolia.

**Detail:**
You need testnet USDC before you can deposit into the vault.
Choose Base Sepolia in the faucet flow and request tokens to your wallet address.
If the faucet is busy, try again later or use a different funded test wallet.

### Transaction failed / reverted

**Short answer:** Check that you have ETH for gas, enough USDC allowance, and a working RPC.

**Detail:**
A revert usually means one of three things: no gas, no approval, or a bad network call.
Make sure your wallet has a small amount of Base Sepolia ETH.
If the RPC is slow or failing, the wallet may time out before the transaction lands.

### Deposit pending for a long time

**Short answer:** Check BaseScan for the transaction status and make sure you still have gas.

**Detail:**
A pending deposit usually means the transaction has not been confirmed yet.
Paste the hash into BaseScan and verify whether it is still waiting or already mined.
If it is stuck, the wallet may need a replacement transaction or more gas.

### How long until my deposit shows in the vault?

**Short answer:** After confirmation, it should show in about 15-30 seconds on Base Sepolia.

**Detail:**
Base Sepolia is fast, so confirmed deposits normally appear quickly.
If the dashboard still looks stale, refresh it after the transaction is confirmed.
A slow RPC or cached page can make a completed deposit look invisible.

### Withdrawal succeeds but balance looks unchanged

**Short answer:** The UI may be behind; refresh after checking the on-chain transaction.

**Detail:**
Withdrawals should update balances after confirmation, but the dashboard can lag.
Verify the tx on BaseScan first, then reload the page.
If the wallet still shows stale data, reconnect it and try again.

### I approved USDC, but the deposit still fails

**Short answer:** The approval may have been for the wrong token, wrong amount, or wrong chain.

**Detail:**
Approval only works if it matches the exact Base Sepolia USDC token.
A deposit can still fail if the chain switched, the allowance is too low, or the token address is wrong.
Recheck the wallet network and retry with a fresh approval.

### My withdrawal amount is smaller than expected

**Short answer:** The vault may have yield changes, rounding, or share conversion effects.

**Detail:**
Withdrawals are based on vault share math, not just the raw deposit number.
Small differences can come from conversions, timing, or simulated yield movement.
Check the preview details and confirm the transaction before submitting again.

---

## Agent & Rebalancing

### Why hasn't the agent rebalanced?

**Short answer:** The agent runs every 5 minutes, needs vault balance above 0, and needs ETH for gas.

**Detail:**
If there is no vault balance, the agent has nothing to rebalance.
If the agent wallet is out of gas, it cannot send the rebalance transaction.
You may also be seeing the app between scheduled runs.

### APY shows 0% or no data

**Short answer:** The underlying vaults may not have updated APY yet, or the RPC may be slow.

**Detail:**
The APY display depends on data from underlying vault sources.
If that data is unavailable, the dashboard can fall back to zero or blank values.
Try refreshing after a few minutes or checking whether the network is healthy.

### What does 'agent offline' badge mean?

**Short answer:** The agent process stopped on the VPS, so no rebalancing will happen until it is restarted.

**Detail:**
The badge means the off-chain agent service is not currently running.
The vault can still exist on-chain, but new rebalances will not be submitted.
Restarting the process usually restores the scheduled loop.

### The allocation changed, but the dashboard did not update

**Short answer:** The rebalance likely succeeded, but the UI has not refreshed yet.

**Detail:**
The dashboard reads on-chain state and local decision logs.
If one source updates later than the other, the screen may briefly show mixed data.
Refresh the page and verify the transaction on BaseScan.

### Why did the agent choose a different allocation?

**Short answer:** The strategy is based on simulated APY and vault caps, not a fixed split.

**Detail:**
The agent compares the available underlyings and applies its allocation rules.
If conditions change, the selected split can change too.
That is expected and does not always mean something is wrong.

### The rebalance happened, but the activity feed is empty

**Short answer:** The feed may be delayed or the local database may not have refreshed.

**Detail:**
The activity feed is built from the agent’s decision log and on-chain links.
If the agent storage or RPC is slow, the list can lag behind the transaction.
Reload the dashboard after confirming the rebalance on BaseScan.

---

## Copilot

### Copilot says 'not configured'

**Short answer:** The server is missing `DEEPSEEK_API_KEY`.

**Detail:**
Copilot depends on server-side configuration.
If the key is missing, the assistant cannot answer requests.
Ask the operator to set the environment variable and restart the service.

### Copilot gives wrong answers

**Short answer:** It is an AI assistant, not financial advice; always verify on-chain.

**Detail:**
Copilot can summarize vault behavior, but it can still misunderstand context.
Use it as a helper, not as a source of truth.
Confirm any important claim by checking the wallet, dashboard, and transaction record.

### Copilot won't answer my question

**Short answer:** It is RWA-only, so ask about vaults, yields, allocations, or strategy.

**Detail:**
The assistant is scoped to RivectumRWA topics.
Questions outside the protocol or dashboard can be ignored or rejected.
Rephrase your question in terms of vault behavior, deposits, withdrawals, or rebalancing.

### Copilot keeps repeating itself

**Short answer:** The request may be too vague or the assistant may be missing context.

**Detail:**
Try asking for one specific thing at a time.
Include the vault, wallet, or transaction you want to discuss.
Short, direct prompts usually produce better answers.

### Copilot is slow to respond

**Short answer:** The server may be busy or the upstream model may be taking longer than usual.

**Detail:**
A slow response does not always mean the app is broken.
Wait a moment and try again if the request is still in progress.
If it keeps timing out, the server operator should inspect logs and API keys.

---

## CLI

### `rivectum: command not found`

**Short answer:** Install the CLI globally with npm, or run it through Bun.

**Detail:**
This usually means the CLI is not installed in your shell path.
You can install the package globally or launch it with the project’s Bun command.
After installing, open a new terminal so the command is picked up.

### API key not working

**Short answer:** Generate a new key in the Rivectum settings page at app.rivectum.xyz/settings.

**Detail:**
Old keys may be revoked, expired, or copied incorrectly.
Create a fresh key and copy it carefully into your CLI or environment file.
If the problem continues, confirm you are using the correct account.

### RPC timeout errors

**Short answer:** Try another RPC provider, such as an Alchemy RPC, or increase the timeout.

**Detail:**
Public RPCs can be slow or rate-limited.
A better RPC endpoint usually fixes timeouts and stale reads.
If the network is healthy but your client is not, increase the timeout and retry.

### The CLI says an address is invalid

**Short answer:** The address may be missing characters, on the wrong chain, or pasted with extra spaces.

**Detail:**
Ethereum addresses must be exact.
Check for copy-paste mistakes, hidden spaces, or a wrong network address.
If needed, copy the address again from the wallet or BaseScan.

### The CLI returns empty balances

**Short answer:** The wallet may have no testnet assets or may be connected to the wrong account.

**Detail:**
Check that the CLI is reading the same wallet you expect.
Also confirm the wallet has Base Sepolia USDC or vault shares to display.
If the account is empty, the result can look like a bug even when it is not.

### The CLI is connected, but writes are rejected

**Short answer:** The wallet may not have enough gas or the transaction may be missing the required approval.

**Detail:**
Write actions need a funded wallet and the correct token permission.
If one step is missing, the transaction can fail even if the CLI connection is fine.
Recheck approval, gas, and chain before trying again.

---

## General

### Is this safe for real money?

**Short answer:** No — this is Base Sepolia testnet only.

**Detail:**
Do not deposit real funds into this demo.
The system is designed for testing and demonstration, not production use.
Treat every asset here as testnet-only.

### Where are my funds stored?

**Short answer:** They are stored in the vault smart contract on Base Sepolia.

**Detail:**
Your wallet controls deposits, approvals, and withdrawals.
The contract holds the vault assets while the protocol manages the allocation logic.
You can verify the contract address and activity on the block explorer.

### How do I verify a transaction?

**Short answer:** Copy the tx hash and paste it into sepolia.basescan.org.

**Detail:**
BaseScan shows whether the transaction succeeded, failed, or is still pending.
It is the fastest way to confirm what really happened on-chain.
Use it whenever the dashboard or wallet looks inconsistent.

### The dashboard looks broken / not loading

**Short answer:** Hard refresh, clear cache, and check whether the VPS is up.

**Detail:**
Stale browser cache can make the UI look stuck or half-loaded.
Try Ctrl+Shift+R first, then clear site data if needed.
If the app still fails, the server may be offline or the RPC may be down.

### My balance changed, but the chart did not

**Short answer:** The chart may be reading cached data or waiting for the next refresh cycle.

**Detail:**
Charts often update more slowly than the raw balance view.
Reload the page and verify the latest data on-chain.
If the mismatch continues, the dashboard may be missing a recent update.

### I see a transaction, but the app says nothing happened

**Short answer:** The front end may not have indexed or refreshed that event yet.

**Detail:**
The blockchain record is the source of truth.
If the UI disagrees, trust the transaction receipt and BaseScan result first.
After that, refresh the page and reconnect the wallet.

### Can I use a hardware wallet?

**Short answer:** Yes, if your wallet software supports Base Sepolia and the site connection.

**Detail:**
Hardware wallets can work as long as the wallet app can connect to the dashboard.
Make sure the device is unlocked and the correct chain is selected.
If signing fails, reconnect and try the transaction again.

---

## Quick checks

- Confirm the wallet is on **Base Sepolia**.
- Confirm the wallet has **testnet ETH** for gas.
- Confirm the wallet has **testnet USDC** before depositing.
- Confirm the transaction on **BaseScan** before assuming the app is wrong.
- Refresh the dashboard after each confirmed on-chain action.

---

## Base Sepolia network info

| Field | Value |
|---|---|
| Network | Base Sepolia |
| Chain ID | 84532 |
| RPC | https://sepolia.base.org |
| Block Explorer | https://sepolia.basescan.org |
| USDC | 0x036CbD53842c5426634e7929541eC2318f3dCF7e |
| Vault | 0xCe101Df4aaF8613198AEd73C7AfC1A43eA5ACCe8 |

---

## Related Skills

- **rivectum-web** — Step-by-step dashboard walkthroughs, onboarding, page-by-page navigation
- **rivectum-protocol** — Plain-language explainer of how the vault allocates between assets
- **rivectum-rwa-cli** — CLI command reference, operator environment setup, Hermes integration

---

<!-- OMO_INTERNAL_INITIATOR -->
