---
title: "SynFutures confirms Base market manipulation, pauses contracts and promises compensation"
level: 4
date: 2026-12-21
updated: '2026-12-22'
tags: [SynFutures, DeFi, perpetual futures]
ecosystems: [base]
summary: "SynFutures says manipulation of two markets on Base caused less than $650,000 in losses. The operator paused protocol contracts and promised to cover losses in full. It has yet to announce a reopening date or claim process."
splash: "Traders, liquidity providers and integrations using the SynFutures V3 BTC and ETH perpetual markets on Base."
wipe: "Check official pause, reopening and compensation instructions. Preserve position and transaction records and reject unexpected signatures."
inTheWild: 'yes'
inTheWildNote: "SynFutures confirms manipulation of two markets on Base."
timeline:
  - date: Dec 21, 17:07 UTC
    title: "Blockaid publishes its alert"
    body: "Blockaid observes roughly 610,000 USDC drained across two transactions and describes the incident as ongoing at the time of the alert."
  - date: Dec 21, 17:27 UTC
    title: "OnchainBeat updates its analysis"
    body: "The analysis includes a third transaction and estimates a combined market loss of about 655,152 USDC."
  - date: Dec 22, 2026, 01:59 UTC
    title: SynFutures confirms losses and pauses protocol contracts
    body: The operator reports less than $650,000 in losses, promises to cover them in full and adds risk controls. It has yet to give a reopening date or compensation process.
checklist:
  - title: "Pause new exposure to the affected markets"
    hint: "Pause deposits, new positions and automated orders for the affected V3 markets on Base. Confirm each market's status through the official SynFutures application or announcement channels before resuming."
  - title: "Record positions and check instructions before moving funds"
    hint: "Save your wallet address, market, collateral, open positions and transaction IDs. Ask official support how to manage existing positions or withdrawals. Verify compensation eligibility, steps and timing through official announcements. Decline recovery links, fee requests and unexpected signature prompts."
sources:
  - name: "Blockaid original alert (public copy)"
    url: https://api.fxtwitter.com/blockaid_/status/2135059557495832702
    says: "Identifies SynFutures V3 on Base, describes observed price manipulation, and gives the initial outflow estimate."
    primary: true
  - name: "OnchainBeat transaction analysis"
    url: https://onchainbeat.com/news/2026/12/synfutures-exploit-on-base-drains-at-least-610-000/
    says: "Separates its estimate of market losses across three transactions from the amount reaching monitored addresses."
  - name: SynFutures original incident update (public copy)
    url: https://api.fxtwitter.com/SynFuturesDefi/status/2135193372180742179
    primary: true
    says: Confirms market manipulation, estimated losses, contract pause, compensation pledge and the scope of current findings.
---

Blockaid reported an attack involving manipulated market prices on **SynFutures V3 on Base**. OnchainBeat's follow-up identifies the BTC and ETH perpetual markets. The underlying cause and any additional prerequisites remain unconfirmed. The confirmed manipulation supports L4.

Blockaid's initial **approximately 610,000 USDC** covered two transactions. OnchainBeat's later **approximately 655,152 USDC** covers estimated losses to the markets across three transactions. Those estimates cover different observation windows. OnchainBeat separately counted about 632,892 USDC reaching two addresses. Its analysis found both markets were still processing transactions at 17:18 UTC on December 21. These observations do not establish final user losses or who controlled the receiving addresses.

[Blockaid's original alert](https://x.com/blockaid_/status/2135059557495832702) was also available as a public copy.

At **01:59 UTC on December 22**, SynFutures confirmed manipulation of two markets on Base. It reported approximately **$678 million** in flash-loan volume used and **less than $650,000** in losses. The first figure measures borrowing used in the attack. The operator did not reconcile its loss figure with OnchainBeat’s market-loss estimate. SynFutures says the F token and user funds outside the affected markets were unaffected. It reported no evidence of a smart contract exploit, oracle manipulation, private key compromise or unauthorized access to contract functions. The operator paused contracts, began implementing further risk controls and promised full compensation. It gave no reopening date, claim process or completed payout. The [operator’s original post](https://x.com/SynFuturesDefi/status/2135193372180742179) is also available as a public copy.
