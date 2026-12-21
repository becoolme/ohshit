---
title: "Unbacked wrapped DOGE minted through the doge.gay bridge"
level: 4
date: 2026-12-20
tags: [Dogecoin, Ethereum, BNB Chain, bridge]
summary: >-
  On-chain researchers reported unbacked wrapped DOGE issuance on Ethereum and BNB Chain through the doge.gay bridge. The Block traced about $2.9 million in token sales and separately identified 40 million native DOGE in apparent reserve payouts. The investigations give no operator-confirmed total loss.
splash: "The reported incident concerns the doge.gay bridge, its wrapped tokens on Ethereum and BNB Chain, and apparent payouts from bridge reserves."
wipe: "Pause use of the affected bridge and wrapped tokens. Record any pending transfer and verify notices before taking action."
inTheWild: 'yes'
inTheWildNote: "Independent on-chain investigations documented unbacked issuance and token sales."
timeline:
  - date: Dec 20, 2026, 14:50 UTC
    title: Large unbacked wrapped DOGE mints appear on two networks
    body: On-chain analysis identifies about 10^24 wrapped tokens issued on each of Ethereum and BNB Chain within seconds.
  - date: Dec 20, 2026
    title: Investigators trace token sales and apparent reserve payouts
    body: The Block tracks proceeds of about 1,353 ETH and 1,847 BNB. It associates two Dogecoin transactions totaling 40 million native DOGE with apparent bridge redemptions.
checklist:
  - title: Verify the asset and route
    hint: Check the contract and network against your transaction records and trusted bridge documentation. Pause new transfers, swaps and deposits involving the affected bridge or its wrapped DOGE while the backing and route status are unclear.
  - title: Preserve records and verify support
    hint: Save the transaction hash, wallet address, network, amount and time. Do not retry an unresolved transfer until you have confirmed its status. Ignore unsolicited claim or recovery links and never share a recovery phrase.
  - title: Isolate integrations using the affected wrapped asset
    hint: Disable the relevant route or token in your integration. Review open transfers, liquidity positions and reserve assumptions. Confirm backing and a verified reopening notice before re-enabling the route.
sources:
  - name: DeFi Due Diligence original on-chain investigation
    url: https://defi-due-diligence.com/news/wrapped-doge-ethereum-bridge-exploit-unauthorized-mint/
    primary: true
  - name: The Block original cross-chain transaction analysis
    url: https://www.theblock.co/news/defi/2026-12-20-attacker-mints-two-septillion-fake-doge-on-doge-gay-bridge-walks-off-with-5-million-456245
    primary: true
---

The affected asset is wrapped DOGE issued by a third-party bridge. The reports did not identify a compromise of the Dogecoin network. The number of tokens minted far exceeds the amount sold and cannot measure losses.

The roughly $2.08 million estimate cited by DeFi Due Diligence concerns Ethereum sale proceeds. The Block's roughly $2.9 million sale estimate covers Ethereum and BNB Chain. Its broader $4.9 million estimate also includes the apparent native DOGE payouts, valued at about $2 million at the time. The link between those payouts and the apparent redemptions is the investigators' assessment. The original investigations give no operator confirmation of the cause, reserve or customer losses, recovery, or reopening.
