---
title: "Blockaid reports exploitation of SynFutures V3 markets on Base"
level: 4
date: 2026-12-21
tags: [SynFutures, DeFi, perpetual futures]
ecosystems: [base]
summary: "Blockaid detected an attack on SynFutures V3 on Base and initially reported about 610,000 USDC drained across two transactions. OnchainBeat later estimated about 655,152 USDC in market losses across three transactions. The operator's final assessment remains unavailable."
splash: "Traders, liquidity providers and integrations using the SynFutures V3 BTC and ETH perpetual markets on Base."
wipe: "Avoid adding funds or opening new positions in the affected markets until SynFutures verifies their status."
inTheWild: 'yes'
inTheWildNote: "Blockaid detected ongoing exploitation of SynFutures V3 on Base."
timeline:
  - date: Dec 21, 17:07 UTC
    title: "Blockaid publishes its alert"
    body: "Blockaid observes roughly 610,000 USDC drained across two transactions and describes the incident as ongoing at the time of the alert."
  - date: Dec 21, 17:27 UTC
    title: "OnchainBeat updates its analysis"
    body: "The analysis includes a third transaction and estimates a combined market loss of about 655,152 USDC."
checklist:
  - title: "Pause new exposure to the affected markets"
    hint: "Pause deposits, new positions and automated orders for the affected V3 markets on Base. Confirm each market's status through the official SynFutures application or announcement channels before resuming."
  - title: "Record positions and check instructions before moving funds"
    hint: "Save your wallet address, market, collateral, open positions and transaction IDs. Ask official support how to manage existing positions or withdrawals. Decline recovery links, fee requests and unexpected signature prompts."
sources:
  - name: "Blockaid original alert (public copy)"
    url: https://api.fxtwitter.com/blockaid_/status/2135059557495832702
    says: "Identifies SynFutures V3 on Base, describes observed price manipulation, and gives the initial outflow estimate."
    primary: true
  - name: "OnchainBeat transaction analysis"
    url: https://onchainbeat.com/news/2026/12/synfutures-exploit-on-base-drains-at-least-610-000/
    says: "Separates its estimate of market losses across three transactions from the amount reaching monitored addresses."
---

Blockaid reported exploitation involving manipulated market prices on **SynFutures V3 on Base**. OnchainBeat's follow-up identifies the BTC and ETH perpetual markets. The exact underlying flaw and any additional prerequisites remain unconfirmed. Active exploitation reported by Blockaid supports L4.

Blockaid's initial **approximately 610,000 USDC** covered two transactions. OnchainBeat's later **approximately 655,152 USDC** covers estimated losses to the markets across three transactions. Those estimates cover different observation windows. OnchainBeat separately counted about 632,892 USDC reaching two addresses. Its analysis found both markets were still processing transactions at 17:18 UTC on December 21. These observations do not establish final user losses or who controlled the receiving addresses. The sources reviewed contain no operator confirmation of the loss, a verified reopening, or a recovery amount.

[Blockaid's original alert](https://x.com/blockaid_/status/2135059557495832702) was also available as a public copy.
