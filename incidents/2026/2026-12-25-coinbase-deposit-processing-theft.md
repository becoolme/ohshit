---
title: Coinbase confirms deposit-processing bug theft of corporate cash; customer funds unaffected
level: 4
date: 2026-12-25
tags:
  - Coinbase
  - exchange
  - deposit processing
summary: Coinbase says attackers used a deposit-processing bug to steal company cash; the bug is patched and customer funds were unaffected. Salus reports coordinating a freeze of about 604,095 USDC sent to six Bybit deposit addresses. This is a researcher-reported freeze, not returned funds; Coinbase has not confirmed its loss total.
splash: Coinbase corporate deposit processing; the company says customer funds and operations were not impacted.
wipe: Follow official recovery updates, check account activity through the official app, and distrust incident-themed requests to move funds.
inTheWild: yes
inTheWildNote: Coinbase Support and its CSO confirm exploitation of the company-funds bug.
cves: []
fixed:
  - product: Coinbase deposit processing
    version: patched
    status: Company reports remediation; technical details and exact patch time undisclosed
timeline:
  - date: Dec 25, 2026, 12:10 UTC
    title: Coinbase Support confirms corporate-funds theft
    body: The statement says the bug is patched, recovery is being pursued, and no Coinbase systems/accounts were accessed or customer funds impacted.
  - date: Dec 25, 2026, 13:06 UTC
    title: CSO identifies deposit-processing bug
    body: Jeff Lunglhofer says detection occurred earlier that morning and repeats the patch and no-customer-fund-impact statements; no total or recovered amount is given.
  - date: Dec 26, 2026, 05:54 UTC
    title: Salus reports a coordinated freeze at Bybit
    body: Darcy Niu reports about 604,095 USDC sent to six Bybit deposit addresses across 17 transactions and says Salus coordinated a freeze. Earlier preparation is an investigative hypothesis. No returned amount or Coinbase-confirmed loss total is established.
checklist:
  - title: Separate company confirmation from transfer estimates
    hint: Use the linked company statements for scope. No exact loss, stolen asset list, attacker identity or recovered total is confirmed. Do not label reported on-chain withdrawals as company loss, customer theft or proof of system intrusion.
  - title: Verify messages through established channels
    hint: Open Coinbase directly through your usual official app or bookmarked site, review account activity, and report unexpected activity through established support. Neither statement instructs customers to move assets or supplies a recovery wallet. Never provide passwords, recovery phrases or verification codes in response to unsolicited incident messages.
  - title: Track remediation and recovery evidence
    hint: Follow Coinbase Support and the CSO for technical findings, reconciled company losses and recovered funds. The patch is a company statement, not independent verification; a recovery effort does not establish returned funds. Keep this separate from the AU10TIX identity-records breach. Salus reports a Bybit freeze, not completed recovery or reimbursement. Confirm any release or return separately through the exchanges; no reader should send funds to a deposit address to help recovery.
  - title: Correlate all six published exchange-deposit leads
    hint: "Salus lists Ethereum: 0xe4117bafbe6493cb383be73aff821e0c7ba304aa (401,992.28 USDC); Base: 0x9607c9b1c59f92be974e2f2ffad8205bd3ead285 (150,985 USDC), 0xfc342fc90728eaadfdc38865a7d35787d24d70e5 (3,031.69 USDC); Arbitrum: 0x30a3445ec138eecba5e823d27ef54984f67206ef (42,956.70 USDC); Ethereum and Optimism: 0xcc55ab3ee09365c9030138e15278b2575359a777 (2,619.69 USDC combined), 0xae72debe8568daa202fccae31824ffe7d28edf7e (2,509.52 USDC combined). Preserve chain, transaction IDs, amounts and UTC times. These are researcher-labelled Bybit deposit addresses, not all attacker-owned wallets; a match alone does not prove compromise or causal attribution. The original post at https://x.com/DarcyAri/status/2136702285522895154 includes three supplemental flow graphs with abbreviated node labels; use those for context and do not reconstruct full addresses from abbreviations."
sources:
  - name: Coinbase Support original statement, readable public copy
    url: https://api.fxtwitter.com/CoinbaseSupport/status/2136434487609184487
    primary: true
    says: Public copy attributes the corporate-cash theft, patch, no systems/accounts access and no customer/operations impact to Coinbase Support.
  - name: Coinbase CSO original statement, readable public copy
    url: https://api.fxtwitter.com/JLunglhofer/status/2136448524996812950
    primary: true
    says: Public copy attributes deposit-processing cause and earlier-morning detection to Jeff Lunglhofer. Both statements originate from the same company, not independent corroboration.
  - name: Salus investigator original freeze report, readable public copy
    url: https://api.fxtwitter.com/DarcyAri/status/2136702285522895154
    primary: true
    says: "Original https://x.com/DarcyAri/status/2136702285522895154, December 26 05:54:57 UTC. Full text read and public-copy mosaic of three flow graphs inspected: six full deposit addresses, approximately 604,095 USDC across 17 transactions, coordinated-freeze claim and tentative earlier preparation. This is the investigator’s report, not a separate Bybit or Coinbase confirmation."
updated: 2026-12-27
---

The original posts are [Coinbase Support](https://x.com/CoinbaseSupport/status/2136434487609184487) and [Jeff Lunglhofer](https://x.com/JLunglhofer/status/2136448524996812950); their public copies were readable while the original X pages were inaccessible. Coinbase describes exploitation of a platform workflow while denying access to systems or accounts. Those are attributed company statements, not evidence of a wider platform intrusion. The company gives no technical prerequisite or confirmed loss figure. This is distinct from the [AU10TIX identity-records exposure](/incidents/coinbase-au10tix-identity-records/).

Salus investigator Darcy Niu subsequently reported that addresses linked in its investigation sent **approximately 604,095 USDC to six Bybit deposit addresses across 17 transactions**, and that Salus coordinated with Bybit to freeze the associated funds. The six listed subtotals sum to 604,094.88 USDC; the post uses a rounded total. Its suggestions of preparations more than two months earlier remain tentative, rather than a company-confirmed start date or proof that every earlier transfer used the same bug. The source’s three graphs show further abbreviated labels and distinguish some pre-incident deposit links as inferred. Exchange deposit, aggregation, hot-wallet and bridge nodes must not all be labelled attacker-controlled.

This adds a **reported freeze**, not proof that assets have been returned, that victims have been reimbursed or that Coinbase has reconciled its overall loss. No separate exchange confirmation of the freeze or completed return is established by the checked sources. The original patch and no-customer-impact statements remain attributed to Coinbase.
