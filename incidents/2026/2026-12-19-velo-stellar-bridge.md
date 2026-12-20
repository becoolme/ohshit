---
title: "Velo pauses a partner bridge after 829.2 million VELO in unauthorized transfers"
level: 4
date: 2026-12-19
tags: [Velo, Stellar, DeFi, bridge]
summary: >-
  Velo Labs confirmed that approximately 829.2 million VELO moved without authorization from a cross-chain bridge partner's Stellar account on December 17. Velo suspended bridge operations with the affected partner.
splash: "The suspension applies to the affected partner's cross-chain service. Velo said its products continued operating normally."
wipe: "Avoid the suspended route. Save the transaction details for any pending transfer and check its status through official support."
inTheWild: 'yes'
inTheWildNote: "Velo Labs confirmed unauthorized transfers from a bridge partner's Stellar account."
timeline:
  - date: Dec 17, 2026
    title: Unauthorized transfers leave a bridge partner's account
    body: Velo Labs estimates that approximately 829.2 million VELO moved from the partner's Stellar account.
  - date: Dec 19, 2026
    title: Velo Labs confirms the transfers and partner suspension
    body: Velo says it is tracing funds with exchanges and security specialists and reconciling cross-chain reserves against outstanding bridged tokens.
  - date: Dec 20, 2026
    title: Researchers publish their Stellar transaction analysis
    body: Anceta reports a set of transfers matching the date and approximate amount Velo disclosed.
checklist:
  - title: Check the route before bridging VELO
    hint: Use Velo's official announcements and the bridge interface to confirm the network and route. Avoid the suspended partner route until Velo confirms it has reopened. If the provider is unclear, ask official support before sending.
  - title: Save evidence of any pending transfer
    hint: Save the transaction hash, sending and receiving addresses, networks, UTC timestamp, amount and any bridge reference. Ask official support to check the original transfer before attempting it again. Ignore unsolicited recovery links and never share a seed phrase or private key.
  - title: Keep affected integrations paused
    hint: If you integrate the affected bridge, disable that route and review pending transfers. Reconcile reserves against outstanding bridged tokens and confirm reopening with Velo before restoring the route.
sources:
  - name: Velo Labs cross-chain bridge incident statement
    url: https://t.me/s/veloupdates/1921
    primary: true
  - name: Anceta Stellar transaction analysis
    url: https://anceta.com/research/velo-bridge-hack-829-million-velo-traced
    primary: true
---

Velo's preliminary findings point to the bridge's off-chain transaction verification infrastructure. Its statement did not name the partner or give a final cause. Velo reported no evidence of compromise elsewhere in its ecosystem at the time of the statement.

Anceta traced 829,213,668 VELO in transfers that matched the date and approximate amount in Velo's disclosure. It estimated gross proceeds of about 3,062,400 XLM, or $372,000, from sales by the traced wallet. That total includes VELO the wallet bought separately. Anceta found no payment back to the bridge through its December 20 cutoff at 01:13 UTC. Velo has not confirmed the traced wallet’s ownership, a dollar figure for customer or reserve losses, a recovery amount, a compensation plan or a reopening date.
