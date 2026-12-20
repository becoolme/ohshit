---
title: Gala bridge investigation finds abnormal GALA issuance on Ethereum and Solana
level: 4
date: '2026-12-18'
tags: [Gala, bridge, crypto]
ecosystems: [crypto]
summary: Anceta traced 3.5 billion newly minted GALA on Ethereum and about 184.4 billion on Solana, alongside withdrawals of existing bridge assets. Kraken reported possible delays or unavailability for Ethereum GALA funding. Customer losses and the entry point remain unconfirmed.
splash: Users with assets in Gala’s Ethereum or Solana bridge and customers moving GALA on affected routes.
wipe: Pause affected bridge activity, verify the network and contract through official channels, and preserve transaction evidence.
inTheWild: 'yes'
inTheWildNote: Anceta identified abnormal issuance and withdrawals on both chains.
timeline:
- date: Dec 18, 2026, 18:59 UTC
  title: Abnormal issuance and withdrawals on both chains
  body: Anceta traced 3.5 billion newly minted GALA on Ethereum and about 184.4 billion on Solana, along with withdrawals of existing bridge assets.
- date: Dec 18, 2026, 19:06–20:14 UTC
  title: Ethereum bridge paused and Solana bridge program closed
  body: Anceta recorded the Ethereum bridge pause at 19:06 UTC, the Ethereum GALA token pause at 19:20 UTC and closure of the Solana bridge program at 20:14 UTC.
- date: Dec 18, 2026, 21:38 UTC
  title: Kraken opens an Ethereum GALA funding incident
  body: Kraken said GALA deposits and withdrawals on Ethereum might be delayed or temporarily unavailable. It reported that other funding methods were operating normally.
checklist:
- title: Check the exact route before transferring
  hint: Pause affected bridge deposits and withdrawals until Gala confirms which routes and token contracts are supported. Check your exchange’s status separately before sending Ethereum GALA.
- title: Preserve evidence of pending transfers
  hint: Save the network, token contract, transaction hash, timestamp, amount and bridge or exchange reference. Open a ticket through the official support channel and confirm the original transfer status before retrying.
- title: Avoid recovery scams
  hint: Use official Gala and exchange channels for recovery updates. Keep seed phrases and private keys private, and decline unsolicited requests to sign transactions or pay recovery fees.
- title: Reconcile bridge activity before resuming service
  hint: If you operate an integration, preserve bridge and signing logs, reconcile issuance against custody and approved transfers on each chain, and require independent review of bridge authority and route status before re-enabling transfers.
sources:
- name: Anceta original Ethereum and Solana investigation
  url: https://anceta.com/research/gala-hack-184-billion-gala-solana-ethereum-traced
  primary: true
  says: Documents issuance, bridge withdrawals and response actions on both chains, plus gaps in attribution, root cause and loss accounting.
- name: Kraken GALA funding incident
  url: https://status.kraken.com/incidents/5ydjmfrrflgz
  primary: true
  says: Reports the funding impact for its Ethereum GALA route.
---

Anceta linked the December 18 activity across both bridges by tracing flows that converged on Ethereum. It documented withdrawals of assets already held by the bridges alongside the new issuance. The quantities minted describe changes in token supply. Anceta separately estimated about $4.5 million in conversion proceeds across both chains during its observation window. The amount owed to customers and any recoveries require separate accounting.

The investigation could not establish who obtained access, how access was obtained, who controls every receiving wallet, or whether bridges to other chains were affected. Gala’s public news index had no December incident statement when checked on December 20. Kraken confirmed a funding problem on its own Ethereum GALA route and gave no cause. Check Gala and the receiving service for current recovery status before moving funds.
