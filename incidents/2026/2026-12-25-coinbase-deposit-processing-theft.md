---
title: Coinbase confirms deposit-processing bug theft of corporate cash; customer funds unaffected
level: 4
date: '2026-12-25'
tags:
- Coinbase
- exchange
- deposit processing
summary: Coinbase says a deposit-processing bug was exploited to take company cash. It reports the bug patched and no customer-fund impact. The company has not disclosed the amount or confirmed that widely reported withdrawal estimates represent its loss.
splash: Coinbase corporate deposit processing; the company says customer funds and operations were not impacted.
wipe: Follow official recovery updates, check account activity through the official app, and distrust incident-themed requests to move funds.
inTheWild: 'yes'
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
checklist:
- title: Separate company confirmation from transfer estimates
  hint: Use the linked company statements for scope. No exact loss, stolen asset list, attacker identity or recovered total is confirmed. Do not label reported on-chain withdrawals as company loss, customer theft or proof of system intrusion.
- title: Verify messages through established channels
  hint: Open Coinbase directly through your usual official app or bookmarked site, review account activity, and report unexpected activity through established support. Neither statement instructs customers to move assets or supplies a recovery wallet. Never provide passwords, recovery phrases or verification codes in response to unsolicited incident messages.
- title: Track remediation and recovery evidence
  hint: Follow Coinbase Support and the CSO for technical findings, reconciled company losses and recovered funds. The patch is a company statement, not independent verification; a recovery effort does not establish returned funds. Keep this separate from the AU10TIX identity-records breach.
sources:
- name: Coinbase Support original statement, readable public copy
  url: https://api.fxtwitter.com/CoinbaseSupport/status/2136434487609184487
  primary: true
  says: Public copy attributes the corporate-cash theft, patch, no systems/accounts access and no customer/operations impact to Coinbase Support.
- name: Coinbase CSO original statement, readable public copy
  url: https://api.fxtwitter.com/JLunglhofer/status/2136448524996812950
  primary: true
  says: Public copy attributes deposit-processing cause and earlier-morning detection to Jeff Lunglhofer. Both statements originate from the same company, not independent corroboration.
---

The original posts are [Coinbase Support](https://x.com/CoinbaseSupport/status/2136434487609184487) and [Jeff Lunglhofer](https://x.com/JLunglhofer/status/2136448524996812950); their public copies were readable while the original X pages were inaccessible. Coinbase describes exploitation of a platform workflow while denying access to systems or accounts. Those are attributed company statements, not evidence of a wider platform intrusion. The company gives no technical prerequisite or confirmed loss figure. This is distinct from the [AU10TIX identity-records exposure](/incidents/coinbase-au10tix-identity-records/).
