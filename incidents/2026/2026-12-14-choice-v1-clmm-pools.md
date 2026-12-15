---
title: Choice confirms exploit of 15 old CLMM pools and urges withdrawal from all v1 CLMM pools
level: 4
date: '2026-12-14'
tags: [Choice Exchange, Injective, DeFi, CLMM]
summary: Choice confirms an exploit drained 15 v1 concentrated-liquidity pools on Injective, taking about $36,800. All v1 CLMM pools share the bug. Withdraw remaining liquidity and stop adding funds; do not send tokens to fix a failed withdrawal. Choice says v2 uses different contracts and has no sign of involvement in v1 standard pools.
splash: Liquidity providers in any Choice v1 CLMM pool on Injective, including pools not yet drained.
wipe: Withdraw from every v1 CLMM pool; stop deposits. If withdrawal fails, use official support without sending more tokens to the pool.
inTheWild: 'yes'
inTheWildNote: Choice confirms exploitation of 15 v1 CLMM pools on Injective.
cves: []
fixed: []
timeline:
- date: Dec 13, 23:40–23:59 UTC
  title: Fifteen v1 CLMM pools are drained
  body: Choice later reports about $36,800 taken, comprising 7,187 INJ, 1,143 USDC and 747 USDT. The announcement explicitly gives this UTC attack window.
- date: Dec 14, 2026
  title: Choice discloses the shared flaw and withdrawal instructions
  body: The team says all v1 CLMM pools share the bug, excludes v2 from this flaw and reports no sign of involvement in v1 standard XYK pools. It urges withdrawal, no further deposits and support tickets for failed withdrawals. The public post’s displayed clock time has no timezone, so only its date is used.
checklist:
- title: Withdraw liquidity from every v1 CLMM position
  hint: "Use your existing trusted Choice interface on Injective to identify the version and pool type of each liquidity position. Withdraw from all v1 concentrated-liquidity pools, including ones not among the 15 drained pools. The team says every v1 CLMM pool shares the bug. Check transaction confirmation and your resulting wallet and position balances; a submitted transaction is not proof that the withdrawal completed."
- title: Stop deposits and seek support if a withdrawal fails
  hint: "Do not add liquidity to any v1 CLMM pool and do not send tokens to a pool to try to repair a failed withdrawal. Choice directs affected users and users with failing withdrawals to open a ticket in its Discord at https://discord.gg/cex, linked in the original announcement. Verify the destination through that original post or your established project channel; keep the failed transaction hash and position details for support. Never provide a seed phrase."
- title: Preserve evidence and check the published Ethereum destination
  hint: "Keep your Injective wallet address, pool/position identifiers and transaction hashes for withdrawals or unexpected movements. Choice says stolen funds were bridged to Ethereum and sent to 0x9164Bf7dda8DB3A95d5c178F0C1bD62bA2237655. This is the sole fund-destination indicator published in the cited notice; an address match alone does not prove compromise, ownership or your loss. Offer tracing information through the project’s known channels, without transferring funds to that destination."
- title: Verify later recovery and replacement instructions
  hint: "Choice says it will never DM first or ask for your seed phrase; independently verify support and recovery messages. Its notice says v2 has different contracts and does not have this bug, while v1 standard XYK pools show no sign of involvement. Those are bounded findings, not a universal safety guarantee or an instruction to migrate automatically. Follow the original channel for a technical report, any repaired v1 contracts and verified recovery or compensation; none is established by this notice."
sources:
- name: Choice original exploit and withdrawal announcement
  url: https://x.com/ChoiceXchange/status/2132293480856641944
  primary: true
  says: December 14 public post confirms the December 13 UTC attack window, 15 pools, approximate dollar loss and token quantities, shared v1 CLMM flaw, v2 and XYK boundaries, complete customer steps, support route and Ethereum destination. No detailed exploit mechanism, fixed v1 contract or completed recovery is supplied.
---

Choice Exchange confirms that an attacker exploited its **v1 concentrated-liquidity (CLMM) pool contracts on Injective**. Its December 14 public announcement dates the drain of 15 pools to **December 13, 23:40–23:59 UTC**, and reports approximately **$36,800: 7,187 INJ, 1,143 USDC and 747 USDT**. These are the project’s reported quantities and valuation, not a fresh mark-to-market estimate or a count of affected people.

The team says **all v1 CLMM pools share the bug**, so its withdrawal instruction extends beyond the pools already drained. Choice v2 uses different contracts and, according to the team, does not have this bug. It reports no sign that v1 standard constant-product (XYK) pools were involved. These boundaries do not establish that every other contract is safe.

The notice identifies the vulnerable pool-contract family but does not explain the precise exploit mechanism, publish a CVE or provide a repaired v1 release or replacement-contract list. This is L4 because the project confirms actual exploitation; the rating is not a claim of ecosystem-wide or internet-scale impact. Liquidity providers should withdraw from every v1 CLMM pool and stop adding funds. **Do not send tokens to a pool to fix a failed withdrawal**; open a ticket through the official support route instead.

Choice reports that the stolen funds were bridged to Ethereum and sent to the address listed in the checklist. That statement does not establish an attacker’s identity or a completed recovery. The cited notice confirms neither returned funds nor reimbursement, and the entry does not infer either from transfers or contact with support.
