---
title: Attackers use old PoolTogether Pod approvals to drain wallets
summary: Revoke.cash estimates $157,000 in USDC and DAI was taken from 478 wallets with old approvals. About $8,000 more came from balances held by the Pods.
splash: Ethereum wallets with outstanding approvals for the affected legacy contracts can be at risk even when they currently hold no approved token.
wipe: Check the affected Ethereum approvals and revoke any that remain active, including approvals with zero token balance.
inTheWildNote: Revoke.cash traced both unauthorized withdrawals from legacy Pods and transfers using historical wallet approvals.
level: 4
date: '2026-12-15'
tags:
- PoolTogether
- Ethereum
- token approvals
- crypto
inTheWild: 'yes'
timeline:
- date: Dec 15, 2026, 12:55 UTC
  title: Legacy deployment authority is abused
  body: Revoke.cash attributes the initial loss of roughly $8,000 to funds held by the two Pods.
- date: Dec 15, 2026, 14:47–14:52 UTC
  title: Old wallet approvals are used
  body: The researchers trace about $157,000 in wallet transfers through prior approvals.
- date: Dec 15, 2026, 15:14 UTC
  title: Researchers identify additional legacy contracts at risk
  body: Revoke.cash reports that another address acquired administrative control over eight legacy contracts in total, including the two Pods.
checklist:
- title: Revoke exposed Ethereum approvals
  hint: Check every wallet that interacted with old PoolTogether contracts using the incident checker in the Revoke.cash report. On Ethereum, revoke any active approvals for the eight listed contracts even if your balance is zero. Verify the network and approval target before signing, and confirm the allowance shows zero once the transaction succeeds.
- title: Review wallet history for unauthorized transfers
  hint: Compare your Ethereum USDC and DAI transfers with the incident timing. Save transaction hashes and affected wallet addresses for any report you make through trusted channels. Revoking a remaining approval does not recover assets already transferred.
sources:
- name: Revoke.cash incident investigation
  says: Documents transfers, separates wallet and Pod balances, and provides the Ethereum approval checker.
  url: https://revoke.cash/exploits/pooltogether
  primary: true
- name: Revoke.cash incident index
  says: Gives the estimate of 478 wallets with losses from old Pod approvals.
  url: https://revoke.cash/exploits
  primary: true
- name: PoolTogether co-founder’s revocation advice
  says: Urges users of the old Pods to revoke USDC and DAI approvals.
  url: https://x.com/lay2000lbs/status/2133335338235941017
  primary: true
- name: PoolTogether protocol documentation
  says: Describes the current V5 architecture separately from the legacy deployment.
  url: https://v4.docs.pooltogether.com/protocol/design/
  primary: true
---

Revoke.cash traced the incident to compromised administrative control of Ethereum Pods built for PoolTogether v2. The attacker could use approvals that users had granted to the old contracts. The report identifies the two Pods and six other legacy contracts as the scope for checking and revoking approvals. Its findings concern legacy contracts and do not establish a compromise of the current V5 prize pools or of users’ private keys.

The researchers distinguish roughly **$8,000** taken from Pod balances from approximately **$157,000** in USDC and DAI taken from **478 wallets** through existing approvals. Their headline estimate of **$165,000** includes both. The wallet count comes from the researchers’ incident index. Revoke.cash’s separate snapshot counted about **1,460 active approvals across 1,345 wallets** for the eight contracts. That count measures outstanding approvals and exposure. The address controlling the eight contracts was unidentified. PoolTogether co-founder Leighton Cusack urged old Pod users to revoke their DAI and USDC approvals. Verified on-chain misuse of old approvals supports L4.
