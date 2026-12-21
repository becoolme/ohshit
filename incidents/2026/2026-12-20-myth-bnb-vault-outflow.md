---
title: "777,349 stablecoins flow out of MYTH trading vault on BNB Chain"
level: 4
date: 2026-12-20
tags: [MYTH, BNB Chain, DeFi, trading vault]
summary: >-
  Blockaid reported an attack on a MYTH trading vault on BNB Chain. The Defiant's review of chain data measured a 777,349-unit stablecoin decrease at the vault, with roughly 75,679 units retained by the address flagged in the initial analysis.
splash: "The finding concerns the identified MYTH vault and its liquidity pool on BNB Chain."
wipe: "Pause use of the affected vault and verify the contract and network before interacting with any similarly named token."
inTheWild: 'yes'
inTheWildNote: "Blockaid reported an active incident, and chain data documents the vault outflow."
timeline:
  - date: Dec 20, 2026, 18:21 UTC
    title: Stablecoin leaves the affected vault
    body: On-chain balance analysis measures a decrease of 777,349 units.
  - date: Dec 20, 2026, 18:29 UTC
    title: Blockaid publishes an alert
    body: Blockaid identifies the affected vault on BNB Chain and describes the incident as ongoing at the time of its alert.
checklist:
  - title: Verify the affected integration
    hint: The address Blockaid identifies for the BNB Chain vault is 0x6bBC93B627C1B66f62f175bd907F9222F6fe6335. Compare your integration’s network, vault and token with your records and trusted project documentation. Pause new transactions involving the affected vault while its status is unclear.
  - title: Record exposure and verify follow-up
    hint: Save your transaction hashes, position records, networks and amounts. Check official project announcements before retrying a transfer or reacting to a recovery offer. Never share private keys or sign an unsolicited claim request.
  - title: Isolate affected routes
    hint: If you integrate the vault or its pool, disable those routes where safe. Review pricing and exposure across dependent services and reconcile positions before resuming.
sources:
  - name: Blockaid original alert on X
    url: https://x.com/blockaid_/status/2134717912045043790
  - name: Public copy of the Blockaid alert
    url: https://api.fxtwitter.com/blockaid_/status/2134717912045043790
    primary: true
  - name: Public copy of Blockaid’s vault identification
    url: https://api.fxtwitter.com/blockaid_/status/2134717914322215374
    primary: true
  - name: The Defiant on-chain balance analysis
    url: https://thedefiant.io/news/hacks/myth-vault-loses-777-349-usdt-in-bnb-chain-attack
    primary: true
---

Blockaid attributed the outflow to manipulation of the price used by the vault. The analysis identifies the transferred stablecoin as Binance-Peg BSC-USD. The Defiant measured a decrease of 777,349 units at the vault, of which about 570,189 units went to the liquidity pool. The roughly 75,679 units retained by the flagged address describe its net balance increase in the reported transaction. The figures measure different balances and do not establish total losses for holders or a recovery amount.

The cited investigations identify one vault associated with a token using the MYTH ticker. They do not establish an incident affecting other projects using that ticker. A final operator assessment, payout plan and restoration status remain unverified.
