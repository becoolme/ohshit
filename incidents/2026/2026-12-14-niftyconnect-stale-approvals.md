---
title: Researcher reports NFT drains through old NiftyConnect marketplace approvals
level: 3
date: '2026-12-14'
tags: [NiftyConnect, NFT, Ethereum, approvals]
summary: Security researcher Quit reports attackers abusing old NiftyConnect approvals to transfer users’ NFTs through zero-price orders. The prerequisite is a remaining approval to the old Ethereum marketplace contract. Revoke that permission for each affected collection; disconnecting a wallet does not remove it. Loss totals remain unverified.
splash: Ethereum NFT holders with remaining collection or token approvals to the old NiftyConnect exchange contract.
wipe: Check Ethereum NFT approvals and revoke the old NiftyConnect spender for every affected collection; verify the confirmed result.
inTheWild: disputed
inTheWildNote: Auditor reports drains; vendor confirmation and verified loss totals are unavailable.
cves: []
fixed: []
timeline:
- date: Dec 14, 2026
  title: Auditor warns of attacks against residual marketplace approvals
  body: Quit describes zero-price orders that transfer another owner’s NFT and identifies the old NiftyConnect contract whose approvals should be revoked. The post displays a time without a timezone, so no clock time is assigned here.
checklist:
- title: Revoke the identified spender across your affected NFT collections
  hint: "On Ethereum, inspect approvals to 0xad7ce050e176fdf23520330f0e7f342276b3c891. Independently open Revoke.cash or Etherscan’s Token Approvals page, enter your public wallet address and check ERC-721 and ERC-1155 permissions, including Show all approvals on Etherscan. Search the full spender address; for collection-wide permission, revoke with setApprovalForAll(spender, false) on each affected NFT collection, not on the exchange contract. Review the transaction and network in your wallet, pay the network gas fee and verify confirmation and the resulting permission. Never supply a seed phrase or private key."
- title: Check token-specific and older nonstandard approvals too
  hint: "A collection-wide approval is not the only permission type. Inspect any single-token approval to the same spender and clear it through the NFT collection’s approval controls; standard ERC-721 uses approve(zero address, tokenId). Revoke.cash warns that older collections may not emit standard approval events and can be missing from an indexer. Use the collection’s trusted interface or block explorer to check those permissions. A blank checker result is not a guarantee that every collection is safe."
- title: Preserve transfer evidence and stop renewing the old permission
  hint: "Retain wallet addresses, collection contracts, token IDs and transaction hashes for unexpected transfers and seek your established wallet or incident-response support. The published warning identifies the spender above; An active approval to that spender establishes exposure; an address match alone does not prove compromise or theft. Do not reapprove the old contract after revocation. Disconnecting the website leaves on-chain permissions active, and a hardware wallet does not neutralize an existing approval."
- title: Treat revocation as prevention and verify recovery messages
  hint: "Revoke.cash cannot recover already transferred NFTs. Verify unsolicited recovery or migration requests through known channels and do not sign new permissions offered by strangers. If there is separate evidence that a seed phrase or private key leaked, revocation is insufficient: use a newly generated wallet and trusted support to move remaining assets. This approval exploit itself does not establish a leaked seed, a confirmed reimbursement program or a patched replacement marketplace."
sources:
- name: Quit original NiftyConnect attack warning
  url: https://x.com/0xQuit/status/2132489862569738746
  primary: true
  says: December 14 auditor observation of NFT drains, attacker-controlled zero-price orders, missing owner-to-seller check and exact spender to revoke. No victim count or loss valuation is given.
- name: Etherscan NiftyConnectExchange contract record
  url: https://etherscan.io/address/0xad7ce050e176fdf23520330f0e7f342276b3c891#code
  primary: true
  says: Ethereum contract identity and published takeOrder_ interface. A contract record or transfer alone does not prove attacker identity, victim ownership or the total loss.
- name: Revoke.cash approval-revocation instructions
  url: https://revoke.cash/learn/approvals/how-to-revoke-token-approvals
  primary: true
  says: Network and spender selection, Etherscan token-type filters, NFT false-value revocations, gas requirements and why disconnecting is insufficient. General response guidance, not independent confirmation of this attack.
- name: Revoke.cash NFT approval types
  url: https://revoke.cash/learn/approvals/what-are-token-approvals
  primary: true
  says: Collection-wide setApprovalForAll permissions and token-specific approvals have distinct revocation controls.
- name: Revoke.cash frequently asked questions
  url: https://revoke.cash/learn/faq
  primary: true
  says: Indexing limitations for older collections, hardware-wallet approval exposure, no recovery of stolen assets and separate seed-compromise precautions.
---

On December 14, security auditor **Quit** warned that someone was draining NFTs from holders who retained approvals to an old **NiftyConnect** marketplace contract on Ethereum. The report describes the attacker submitting a zero-price order with the attacker as both buyer and seller and embedded instructions that transfer a victim’s NFT. Quit attributes this to the exchange failing to check that the NFT owner is the seller who signed the order. This is the auditor’s analysis; the cited materials do not establish a vendor-confirmed forensic conclusion or a verified victim or loss total.

The actionable prerequisite is an existing NFT permission to **`0xad7ce050e176fdf23520330f0e7f342276b3c891`**, not merely having visited a marketplace. A permission granted years ago can remain active. Revocation must remove that spender’s authority in each affected NFT collection, including any token-specific permissions. Disconnecting a wallet from the website does not do that, and hardware storage of the signing key does not cancel permissions already recorded on-chain.

This entry uses L3 for a publicly described exploitable contract flaw with a concrete mitigation and an auditor’s report of active abuse. Exploitation remains qualified because the cited original is an individual researcher’s observation, without vendor or incident-response-firm confirmation. No CVE, installable fixed version, complete affected-wallet list or monetary loss is established here. Reports concerning other NFT marketplaces require their own contract and evidence checks; the NiftyConnect spender must not be applied to them by analogy.

Revoke through a trusted approval interface, confirm the resulting permission on Ethereum and preserve evidence of unexpected transfers. Revocation prevents further use of the removed permission; it does not reverse completed transfers. No recovery service or replacement contract is endorsed by this warning.
