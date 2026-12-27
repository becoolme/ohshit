---
title: Sifi swap flaw drains wallets with old unlimited approvals
level: 4
date: '2026-12-25'
tags:
- Sifi
- DeFi
- token approvals
- wallet drain
summary: Attackers used Sifi Diamond to take tokens from wallets with old unlimited approvals. Blockaid initially saw about $235,000 across three transactions; Revoke.cash estimated about $320,000 across four chains. Its alert says the contract remains unpatched. Revoke Sifi approvals on every relevant network; disconnecting the site is insufficient.
splash: Wallets with outstanding token approvals to Sifi Diamond, including users who stopped using Sifi or approved it through another app.
wipe: Revoke Sifi Diamond token allowances on every network where granted; verify the spender and confirm each revocation on-chain.
inTheWild: 'yes'
inTheWildNote: Blockaid confirms ongoing transfers from approved wallets through Sifi Diamond.
timeline:
- date: Dec 25, 2026, 14:35 UTC
  title: Blockaid warns of an ongoing approval drain
  body: 'Initial snapshot: about $235,000 across three transactions on Polygon, Optimism and Ethereum. Old unlimited approvals let the contract pull tokens from wallets.'
- date: Dec 25, 2026
  title: Revoke.cash broadens the affected-network warning
  body: Its incident page estimates about $320,000 across Polygon, Optimism, Ethereum and Arbitrum and also flags vulnerable deployments on BNB Chain, Base and Avalanche. No publication time is supplied; this dated snapshot is not a final audited total.
checklist:
- title: Find old Sifi allowances on every network
  hint: Open the known https://revoke.cash/exploits/sifi page and check your public wallet address. Review token allowances to Sifi Diamond 0x65c49e9996a877d062085b71e1460ffbe3c4c5aa on Ethereum, Polygon, Optimism, Arbitrum, BNB Chain, Base and Avalanche, and any other network where you approved Sifi. Check the spender and network, including permissions granted through aggregators. A recent Sifi visit or a new signature is not required for an old unlimited allowance to remain dangerous.
- title: Revoke the spender allowance and confirm the result
  hint: Use a trusted token-approval manager or the token contract’s approval controls to set the Sifi spender allowance to zero for each affected token on each relevant chain. Review the transaction before signing, keep enough native currency for fees and wait for confirmation, then recheck the allowance. Revocation on one chain does not revoke another; disconnecting a website, hiding a token or removing a bookmark does not cancel an on-chain approval. Do not grant a new unlimited approval to a supposed rescue contract.
- title: Hunt the published indicators and preserve evidence
  hint: 'ExVul identifies Sifi Diamond 0x65c49e9996a877d062085b71e1460ffbe3c4c5aa, WarpLink facet 0x7b7b90698be96283c31ed1484c549cbbcdeff6e0, attacker contract 0x000000000000e4735758ae082fcdcf4f84317e7c and observed victim wallets 0xcdd37ada79f589c15bd4f8fd2083dc88e34a2af2, 0xa1e6f3313535205ea1f983b973d27c7bd4327229 and 0x497a67a20a09f00a25fd1e7073a71ee328b5db61. Published transaction leads: Polygon 0x973462b989a998432f7d6e79c3f90d5641a051bde099e3db0359641d2f8d587b and Ethereum 0x7c7757d5c82090b6df83bcca2142e8a7fb778b5dd79c57839bddf7a2771aedce. Also correlate WarpLink.processWarpStatelessMulti, warpLinkEngage and moveTokensTo. Preserve your allowance history, token-transfer receipts, chain and UTC timestamps. A matching address or shared contract alone does not prove your wallet was drained, and the listed victims are not a complete population.'
- title: Keep loss, patch and recovery claims separate
  hint: The approximately $235,000 and $320,000 figures are different published snapshots, not amounts to add together. ExVul’s approximately 85,785 USDC concerns one Ethereum transaction, not the whole incident. Follow original alerts for any verified contract replacement or reimbursement; the checked sources do not establish a completed fix, recovered total or compensation program. Revocation prevents further spending under that allowance but does not return stolen assets. Reject recovery-fee or seed-phrase requests.
sources:
- name: Blockaid original ongoing-exploit alert, public copy
  url: https://api.fxtwitter.com/blockaid_/status/2136470859678179475
  primary: true
  says: Original https://x.com/blockaid_/status/2136470859678179475 posted December 25 at 14:35:21 UTC; confirms public-swap abuse of standing unlimited approvals and approximately $235,000 across three transactions on Polygon, Optimism and Ethereum. Public copy read in full.
- name: Revoke.cash original Sifi incident and revocation guidance
  url: https://revoke.cash/exploits/sifi
  primary: true
  says: Dated December 25; broader approximately $320,000/four-chain estimate, additional vulnerable deployments on BNB Chain, Base and Avalanche, unpatched-contract warning and per-chain allowance-revocation advice. Direct HTTPS returned 403; public web reader was readable. Linked transaction pages could not be opened; their URLs are retained as published leads.
- name: ExVul original technical observation, public copy
  url: https://api.fxtwitter.com/exvulsec/status/2136511082453996005
  primary: true
  says: Original https://x.com/exvulsec/status/2136511082453996005 reports unchecked swap-memory input changing the payer, an approximately 85,785 USDC Ethereum transaction, copied attacks, live facet and all listed contract/wallet indicators. It is a specific observation, not a final incident total.
---

Blockaid reported an **active Sifi approval drain** on December 25. This is theft from externally held wallet balances through permissions previously given to Sifi Diamond, rather than proof that every Sifi user’s wallet software or recovery phrase was compromised. Affected allowances can outlive the original swap and the user’s last visit. Confirmed exploitation supports L4.

ExVul’s original analysis describes unchecked caller-controlled input in `WarpLink.processWarpStatelessMulti` altering the router’s in-memory payer, enabling unauthorized token collection through existing approvals. It identifies the Diamond and facet separately; revoking a permission requires checking the actual spender, not assuming the facet is the approved address. No victim action during the drain or flash loan was needed in the Ethereum transaction ExVul examined.

Blockaid’s first alert counted about **$235,000 across three transactions**. Revoke.cash’s incident page estimated about **$320,000 across four chains** and warned that more deployments remain vulnerable. These observations have different scope and are not an audited final total or a count of unique people. ExVul’s separate approximately 85,785 USDC figure describes one Ethereum transaction. Revoke.cash says the contract remains unpatched; the checked reports do not establish a safe replacement or completed reimbursement. Stop further allowance-based exposure and preserve evidence while following verified updates.
