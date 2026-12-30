---
title: "Panoptic reports $438,000 V2 exploit; remaining funds withdrawable while trading stays paused"
level: 4
date: 2026-12-19
updated: 2026-12-30
tags: [Panoptic, Ethereum, DeFi, options]
summary: >-
  Panoptic's postmortem puts losses near $438,000 across Ethereum, Robinhood Chain and Base. V2/V2.1 pools using Uniswap V3 were affected. Remaining pool balances are withdrawable; vault requests follow separate processing. Trading remains paused and compensation is undecided.
splash: "Direct and vault depositors in Panoptic V2/V2.1 pools built on Uniswap V3 on Ethereum, Robinhood Chain and Base."
wipe: "Use the official portfolio to withdraw remaining pool funds or request vault withdrawals; preserve records and verify processing status."
inTheWild: 'yes'
inTheWildNote: "Panoptic's December 29 postmortem confirms exploitation and about $438,000 taken."
timeline:
  - date: Dec 18, 23:26:35 UTC, 2026
    title: First attack drains four Ethereum pools
    body: Panoptic later dates the initial attack to this block; follow-on attacks reached three chains. Public disclosure followed on December 19.
  - date: Dec 19, 2026
    title: Panoptic announces the V2 halt
    body: The project says the markets remain paused and that it has temporarily disabled its interface while it investigates.
  - date: Dec 24, 2026
    title: Positions closed across 29 pools
    body: Panoptic reports unwinding 13 Ethereum, 3 Base and 13 Robinhood Chain pools and restoring the original RiskEngine. This freed remaining balances; it did not recover stolen funds.
  - date: Dec 29, 2026
    title: Postmortem confirms scope, losses and withdrawal routes
    body: Direct pool withdrawals are open. volUSDC and ETH Yield holders can submit requests, with processing announced to start December 30. USDG withdrawals are open. Trading remains paused; no compensation decision or reopening date is announced.
checklist:
  - title: Identify your pool or vault and withdraw through the official route
    hint: Open https://panoptic.xyz/ independently and follow its link to https://app.panoptic.xyz/portfolio. Direct pool depositors can withdraw remaining balances; previously open positions were closed. volUSDC and ETH Yield holders must request withdrawals at current share value, below their deposits. USDG withdrawals are open. The December 29 notice schedules request processing from December 30; it does not confirm that your payout has completed.
  - title: Save the records for your positions
    hint: Keep wallet addresses, position identifiers, vault shares, withdrawal requests and transaction hashes. Compare remaining balances on the appropriate Ethereum, Base or Robinhood Chain explorer with your own deposit history; a pool-wide loss estimate is not your personal claim amount.
  - title: Check transaction history against the disclosed attacker-linked wallets
    hint: "The postmortem identifies initial attacker 0xadaa9de625c73ec8565290497a532ce9af2fa798, follow-on wallets 0xb929c7215c0ec8ebad5fbf73b1da63bccfff1896 and 0x000000000000e4735758ae082fcdcf4f84317e7c, and onward recipient 0x53a5d47adf5fc8cab80d26a76bdd0477f9130613. See its linked transactions for chain context. Seven other senders are counted but not individually listed there. Recovery contracts, pool addresses and Panoptic's multisig in the same report are legitimate response infrastructure, not attacker indicators. A match alone does not prove compromise."
  - title: Check any recovery instructions independently
    hint: Use the official notice and linked channels; trading is still paused while a fix is developed and reviewed. Panoptic says wallets and token approvals were not at risk from this exploit and no revocation is needed because of it. It will not send unsolicited requests for signatures or approvals or external recovery links. Ignore unsolicited claims or migration offers; never share your seed phrase or sign an unverified transaction. Compensation remains undecided.
sources:
  - name: Panoptic V2 incident notice
    url: https://panoptic.xyz/
    primary: true
  - name: Panoptic incident announcement linked from its website
    url: https://x.com/Panoptic_xyz/status/2134102528132632884
    says: This is the project announcement linked from the incident page. The public site provides the readable operator notice.
  - name: BitsDay review of Ethereum transaction receipts
    url: https://bitsday.com/en/panoptic-v2-pause-usdc-transfers-december-19/
    says: Identifies several transfers to one address and reports the public announcement date. Those transfers alone do not establish losses.
  - name: Panoptic December 18 exploit postmortem, published December 29
    url: https://panoptic.xyz/blog/december-18-exploit-post-mortem
    primary: true
    says: Operator accounting, affected versions and chains, remaining balances, completed position unwind and separate pool/vault withdrawal instructions; compensation undecided.
---

Panoptic's December 29 report supersedes the missing scope and loss accounting in its initial notice. It attributes the attack to three interacting premium-accounting bugs that credited nonexistent collateral. No special permissions or failed price feed were required. Both V2 and V2.1 pools built on Uniswap V3 were affected; the earlier V2.1 migration did not introduce the bugs. The operator found no exploit transactions in the four V4 pools it reviewed. These findings do not imply an independent audit of every deployment.

The reported $438,000 is withdrawals minus deposits, valued at pool prices immediately before the attack, not the total of every observed transfer. Panoptic does not know whether the identified wallets share an operator. BitsDay's earlier approximately 351,024-USDC transfer observation remains a different measure, not a final loss total. The first attacker converted proceeds to ETH and routed funds onward to Tornado Cash; Panoptic says recovery of those stolen funds is unlikely.

On December 24, Panoptic temporarily changed the RiskEngine, closed all open positions across 29 pools, then restored the original engine. That released remaining assets and realized outstanding losses; it was not reimbursement. The report puts remaining value at about 10% for volUSDC and 35% for ETH Yield, while the Robinhood Chain USDG vault had no material loss. Individual outcomes depend on the pool and deposited token. These are residual asset values, not compensation percentages.

As checked December 30, the official homepage permits withdrawals but still pauses trading. The December 29 report announces December 30 as the start of volUSDC/ETH Yield request processing, without establishing completed payouts. The fix is still described as in progress under auditor review; compensation has not been decided. Keep checking the official portfolio and subsequent notices for your own request rather than assuming a calendar date guarantees payment.
