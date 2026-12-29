---
title: Velo reports unauthorized transfers of 220 million VELO across 733 wallets
level: 4
date: '2026-12-28'
tags:
- Velo
- DeFi
- token approvals
summary: Velo preliminarily links unauthorized transfers of about 220 million VELO from 733 wallets to a compromised admin wallet with separate upgrade permissions. Its privileges were removed and privileged access secured under timelock and multisig. Users must still revoke affected approvals, even after unstaking; recovery is only being evaluated.
splash: Wallets with remaining VELO approvals linked to the affected Velo Finance contract, including former stakers.
wipe: Open revoke.cash directly, check every wallet and network, and revoke remaining affected VELO approvals even if already unstaked.
inTheWild: 'yes'
inTheWildNote: Velo confirms unauthorized transfers through existing contract-linked token approvals.
timeline:
- date: Dec 27, 2026
  title: Holders report unauthorized VELO transfers
  body: Velo says reports involved existing token approvals linked to a Velo Finance smart contract.
- date: Dec 28, 2026
  title: Velo publishes preliminary scope and revocation guidance
  body: The official update identifies 733 affected wallets and approximately 220 million VELO transferred without authorization, with both figures still preliminary. It calls for checking all wallets and networks and revoking remaining approvals even after unstaking.
- date: Dec 29, 2026
  title: Preliminary technical update identifies a compromised admin wallet
  body: Velo identifies separate upgrade permissions and reports removing the wallet’s privileges, securing privileged access exclusively under timelock and multisig, blacklisting known attacker-associated addresses, tracing transfers and investigating jointly with the original development partner. A potential recovery program is being evaluated.
checklist:
- title: Review all wallets and networks used with Velo Finance
  hint: Check your VELO token allowances and past Velo Finance interactions, including wallets used before unstaking. The official notice identifies existing contract-linked approvals, not a confirmed compromise of every wallet or private key. The 733-wallet count remains preliminary; absence from that count does not clear a remaining allowance.
- title: Revoke the remaining affected VELO approvals
  hint: Independently type https://revoke.cash/ as directed by Velo. Select your wallet and network, inspect the VELO allowance and spender against your own interaction history, and revoke remaining approval for the affected contract even if you have unstaked. The readable official update gives no contract address or complete network list; verify uncertain spender details through Velo’s official channels before signing. Review the transaction on your wallet; never enter a seed phrase or private key into a site.
- title: Preserve transfer evidence and follow the ongoing investigation
  hint: Retain public wallet addresses, network, transaction hashes, dates and VELO amounts for official support. Revocation can stop future transfers under that approval but cannot reverse earlier transfers. Velo reports removing the compromised admin wallet’s privileges, securing privileged access under timelock and multisig and blacklisting known attacker-associated addresses; those actions do not replace users’ approval revocation. It is tracing transfers and investigating with the original development partner. A potential recovery program is only being evaluated; no final scope, confirmed dollar loss or completed reimbursement is established.
- title: Reject unsolicited recovery or revocation help
  hint: Use Velo’s published announcement channels directly. The team says it will never DM first or request seed phrases/private keys. Do not follow recovery links in unsolicited messages or send assets to someone claiming a reimbursement is ready.
sources:
- name: Velo official December 28 wallet-transfer update
  url: https://t.me/s/veloupdates/1928
  primary: true
  says: Official channel reports December 27 holder complaints, preliminary 733 wallets and approximately 220 million VELO, existing Velo Finance approvals, revocation even after unstaking, all-wallet/network checks and ongoing investigation. The linked full X statement is not readable; no contract address is supplied in this readable post.
- name: Velo official December 19 bridge statement
  url: https://t.me/s/veloupdates/1921
  primary: true
  says: Earlier event concerned a third-party bridge partner’s Stellar account and off-chain verification infrastructure, with 829.2 million VELO transferred on December 17. This is separate context, not an amount to add to the new approval-related count.
- name: Velo official December 29 technical update
  url: https://t.me/s/veloupdates/1931
  primary: true
  says: Readable official-channel update identifies a compromised admin wallet with separate upgrade permissions, active historical approvals, privilege removal, timelock/multisig control, blacklisting, wallet identification and transfer tracing, joint investigation and only a potential recovery program. The linked full X report remains unreadable; no addresses or complete network list appear here.
updated: '2026-12-29'
---

Velo’s December 28 official update reports **733 wallets and approximately 220 million VELO** transferred without authorization. Both figures remain preliminary. Reports reached the team on December 27, and its investigation links the transfers to existing token approvals for a Velo Finance smart contract. Confirmed unauthorized transfers at this scale support L4; the notice does not establish that all Velo products or users were compromised.

An approval can remain usable after unstaking. Velo tells users to revoke remaining affected VELO approvals through **revoke.cash**, check every wallet and network they use, and protect seed phrases and private keys. Revocation can prevent future transfers under the revoked allowance; it cannot reverse transactions already completed. The readable announcements do not provide a contract address or complete affected-network list; verify the spender before revoking. The finding of one compromised administrator wallet does not establish that users’ private keys were stolen.

In its **December 29 preliminary technical update**, Velo identifies a compromised administrator wallet with separate upgrade permissions. The team says it removed those privileges, placed privileged access exclusively under timelock and multisig control, blacklisted known attacker-associated addresses, identified affected wallets and started tracing unauthorized transfers. It also began a joint investigation with the original development partner. These reported controls do not replace revocation of users’ remaining approvals.

A potential recovery program is **being evaluated**, not announced as completed or guaranteed. The cited notices still do not establish a final wallet count or dollar-denominated loss. The official Telegram updates are readable; their linked full X statements remain inaccessible, so additional implementation details and any unpublished indicators are unverified.

This concerns **wallet token approvals**, whereas the [December bridge incident](/incidents/velo-stellar-bridge/) concerned a third-party partner’s Stellar account and off-chain verification infrastructure. The new notice does not establish a shared root cause. Do not add the earlier 829.2 million VELO to this preliminary 220 million count or carry forward the earlier assurance about other products as a current finding.
