---
title: Lookonchain reports a 1B-IBS mint-and-sell involving POTS Money
level: 3
date: '2026-11-29'
tags:
- POTS Money
- IBS
- DeFi
- BNB Chain
ecosystems:
- crypto
summary: Lookonchain reports minting 1B ibs-3:native tokens and selling them for 5.71M USDT, calling IBS/POTS Money hacked. The amount is a single-source estimate, not a verified customer-loss total. No project explanation, entry point, safe contract or recovery plan has been verified.
splash: Users and liquidity providers in the IBS/POTS Money deployment identified by the researcher; do not identify a token by its ticker alone
wipe: Pause new IBS/POTS Money deposits and approvals; verify your exact contract and await verified project recovery instructions.
inTheWild: disputed
inTheWildNote: Researcher reports a hack; cause and relevant account control remain unverified.
cves: []
fixed: []
timeline:
- date: Nov 29, 05:30 UTC
  title: Lookonchain publishes its IBS mint-and-sell report
  body: Its own page reports 1 billion ibs-3:native tokens minted and sold for 5.71 million USDT, and calls @pots_money hacked. The page metadata gives 13:30:02 +08:00, or 05:30:02 UTC; this is publication time, not a verified attack-start time.
checklist:
- title: Pause new interactions with the affected deployment
  hint: Use the POTS Money site and contract addresses you already recorded to identify your exposure. Pause new deposits, liquidity additions and token approvals while the incident is clarified. Do not infer that a new contract, migration or withdrawal route is safe from a social reply or an unverified recovery link; no verified recovery procedure is available in the original report.
- title: Match the exact transaction and preserve your own records
  hint: Lookonchain cites BNB Chain transaction 0xb4afba99752a799184c642046d9a9ef950c27f5204790f477901b83550136cd6. Preserve your transaction hashes, chain, token/pool contract addresses, amounts, approvals and times from your existing wallet records. The linked explorer could not be read in this check, so no wallet ownership or contract role is inferred from it. A transaction or address match alone does not establish compromise, attribution or your loss; an unrelated token sharing the IBS ticker is not automatically in scope.
- title: Review approvals without signing an unfamiliar replacement transaction
  hint: Inspect existing wallet approvals and protocol positions using your established wallet or a trusted read-only tool. If you decide to revoke an allowance, verify the chain, token contract and spender in the wallet before signing; revocation does not recover tokens already transferred or repair a protocol mint permission. No universal revoke-all, forced migration or safe withdrawal claim is established by this report.
- title: Verify later project and researcher updates before relying on recovery
  hint: Reopen Lookonchain’s original report and the project channels you used before the incident. Look for a technical explanation, exact affected contracts, containment and recovery instructions. Treat unsolicited refund requests, requests for seed phrases/private keys and payments to unlock assets as suspicious. The current source gives no confirmed victim count, compensation completion or final customer-loss total.
sources:
- name: Lookonchain original IBS/POTS Money report
  url: https://lookonchain.com/feeds/84639
  primary: true
  says: Original researcher page, read in full by ordinary public request. Reports 1B ibs-3:native tokens minted and sold for 5.71M USDT, calls @pots_money hacked and cites one BNB Chain transaction. This is one evidentiary origin, not independent confirmation of customer losses or how control was obtained.
---

Lookonchain’s own report calls **IBS (@pots_money)** hacked and says an actor minted **1 billion ibs-3:native tokens** and sold them for **5.71 million USDT**. These are the researcher’s reported observations and estimate. The report links a BNB Chain transaction, `0xb4afba99752a799184c642046d9a9ef950c27f5204790f477901b83550136cd6`; the explorer was inaccessible during verification. The amount must not be presented as an audited net loss, a count of victims or proof that all POTS Money customer assets were stolen.

The material read does not explain how the mint was authorized, who controlled the relevant account, whether signing credentials were stolen, or whether an insider acted. It does not establish a specific software vulnerability or supply a safe contract/version, a project containment statement or a verified recovery plan. This entry therefore keeps exploitation disputed and is provisionally rated L3 for the reported token issuance and sale affecting a DeFi deployment, rather than claiming a confirmed platform-wide compromise or an established technical cause.

Media copies attribute privileged-governance and pool-drain claims to Blockaid, but the corresponding original Blockaid disclosure has not been read. Those claims are not used as facts here. Copies of a common post are not independent corroboration. Lookonchain’s original is now readable; a project explanation, independent tracing and final scope still need follow-up. A token price change, on-chain transfer or displayed wallet label alone cannot establish the cause, ownership or final loss.
