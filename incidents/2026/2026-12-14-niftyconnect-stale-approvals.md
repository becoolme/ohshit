---
title: Researcher reports NFT drains through old NiftyConnect marketplace approvals
level: 3
date: 2026-12-14
tags:
  - NiftyConnect
  - NFT
  - Ethereum
  - approvals
summary: "Quit reports NFT drains through old NiftyConnect approvals. Anceta traces 372 NFTs from 78 owner addresses: 29 in a first wave and 343 in a second whose theft-versus-rescue status is unresolved. Revoke the old Ethereum spender for each affected collection; disconnecting is insufficient. This is not a confirmed total of stolen NFT value."
splash: Ethereum NFT holders with remaining collection or token approvals to the old NiftyConnect exchange contract.
wipe: Check Ethereum NFT approvals and revoke the old NiftyConnect spender for every affected collection; verify the confirmed result.
inTheWild: disputed
inTheWildNote: Quit reports drains; tracing corroborates transfers but leaves the second wave unresolved.
cves: []
fixed: []
timeline:
  - date: Dec 14, 2026
    title: Auditor warns of attacks against residual marketplace approvals
    body: Quit describes zero-price orders that transfer another owner’s NFT and identifies the old NiftyConnect contract whose approvals should be revoked. The post displays a time without a timezone, so no clock time is assigned here.
  - date: Dec 14, 2026
    title: Independent tracing separates two transfer waves
    body: "Anceta counts 372 NFTs from 78 owner addresses across 43 transactions: 29 from six addresses, then 343 from 74 with two addresses overlapping. Four first-wave sales yielded about 8.76 ETH. The second wave may be theft or rescue; neither its value nor the actor’s identity is established. Read through 16:22 UTC, not a current total."
checklist:
  - title: Revoke the identified spender across your affected NFT collections
    hint: On Ethereum, inspect approvals to 0xad7ce050e176fdf23520330f0e7f342276b3c891. Independently open Revoke.cash or Etherscan’s Token Approvals page, enter your public wallet address and check ERC-721 and ERC-1155 permissions, including Show all approvals on Etherscan. Search the full spender address; for collection-wide permission, revoke with setApprovalForAll(spender, false) on each affected NFT collection, not on the exchange contract. Review the transaction and network in your wallet, pay the network gas fee and verify confirmation and the resulting permission. Never supply a seed phrase or private key.
  - title: Check token-specific and older nonstandard approvals too
    hint: A collection-wide approval is not the only permission type. Inspect any single-token approval to the same spender and clear it through the NFT collection’s approval controls; standard ERC-721 uses approve(zero address, tokenId). Revoke.cash warns that older collections may not emit standard approval events and can be missing from an indexer. Use the collection’s trusted interface or block explorer to check those permissions. A blank checker result is not a guarantee that every collection is safe.
  - title: Preserve transfer evidence and stop renewing the old permission
    hint: Retain wallet addresses, collection contracts, token IDs and transaction hashes for unexpected transfers and seek your established wallet or incident-response support. The published warning identifies the spender above. An active approval to that spender establishes exposure; an address match alone does not prove compromise or theft. Do not reapprove the old contract after revocation. Disconnecting the website leaves on-chain permissions active, and a hardware wallet does not neutralize an existing approval.
  - title: Use the full tracing set without treating every recipient as a thief
    hint: Anceta lists the spender 0xad7ce050e176fdf23520330f0e7f342276b3c891, first-wave wallet 0x3b56568b1633e2593a166f23729334c828c9cfb6, second-wave wallet 0x44ab518e261788da2a088963aca8f12dfd063acc and second-wave holding wallet 0xad1aa6b6c16bd45e45953ea3cd9f27fef7aad054. Its linked CSV contains all 50 transaction references (43 NFT transfers, 4 sales, 3 funding/proceeds transfers). Compare your collection/token IDs and transaction records with that complete set. A match alone does not establish theft, owner identity or malicious intent; the 343-NFT second wave remains unresolved, and the 16:22 UTC cutoff on December 14 is historical.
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
  - name: Anceta original NiftyConnect tracing study
    says: December 14 source-backed reconstruction of 372 NFTs/78 owner addresses, two waves with overlap, four sales/~8.76 ETH, 43 transfer transactions and 102 permissions; second-wave theft/rescue unresolved. Cutoff 16:22 UTC; 49 still-exposed wallets at 16:18 is a historical observation, not current scope.
    url: https://anceta.com/research/niftyconnect-exploit-372-nfts-traced
    primary: true
  - name: Anceta complete transaction and permission-age data
    says: CSV lists 43 transfer transactions, four sales and three funding/proceeds transfers with explicit UTC; transfer sums 29 + 343. Does not disclose victim addresses, prove named actors, or value the 343 NFTs.
    url: https://anceta.com/research/niftyconnect-exploit-372-nfts-traced/data.csv
    primary: true
updated: 2026-12-15
---

On December 14, security auditor **Quit** warned that someone was draining NFTs from holders who retained approvals to an old **NiftyConnect** marketplace contract on Ethereum. The report describes the attacker submitting a zero-price order with the attacker as both buyer and seller and embedded instructions that transfer a victim’s NFT. Quit attributes this to the exchange failing to check that the NFT owner is the seller who signed the order. This is the auditor’s analysis; the independent tracing below adds transfer counts, without establishing a vendor-confirmed final forensic conclusion or a total stolen value.

The actionable prerequisite is an existing NFT permission to **`0xad7ce050e176fdf23520330f0e7f342276b3c891`**, not merely having visited a marketplace. A permission granted years ago can remain active. Revocation must remove that spender’s authority in each affected NFT collection, including any token-specific permissions. Disconnecting a wallet from the website does not do that, and hardware storage of the signing key does not cancel permissions already recorded on-chain.

This entry remains L3 for the publicly described contract flaw, actionable mitigation and researcher-reported abuse corroborated by independent tracing. Attribution remains qualified: no vendor or incident-response-firm confirmation is established, and the second transfer wave may have been a rescue. No CVE, installable fixed version, complete affected-wallet list or total stolen value is established here. Reports concerning other NFT marketplaces require their own contract and evidence checks; the NiftyConnect spender must not be applied to them by analogy.

Revoke through a trusted approval interface, confirm the resulting permission on Ethereum and preserve evidence of unexpected transfers. Revocation prevents further use of the removed permission; it does not reverse completed transfers. No recovery service or replacement contract is endorsed by this warning.

Anceta’s original December 14 study and data reconstruct **372 NFTs transferred from 78 distinct owner addresses** in 43 transactions. The first wallet moved 29 NFTs from 6 addresses between 03:39 and 04:19 UTC; four sales returned approximately **8.76 ETH**. That is observed sale proceeds, not the value of all 372 NFTs, a confirmed recovery or a final loss total. The second wallet moved **343 NFTs from 74 addresses**, two shared with the first group, between 15:49 and 16:09 UTC. Anceta could not determine whether the second wave was theft or a rescue, and did not value it. Neither wallet is tied to a named person.

The report read transfers through **December 14, 16:22 UTC** and found the second group unsold and unmoved at that cutoff. It reports 286 historical approving wallets, 49 still holding exposed NFTs at 16:18 UTC, and no revocations in the 88 minutes after the warning. These are historical research observations, not current balances or a claim that only 49 wallets can be exposed. It separately describes 129 NFTs moved through another unnamed marketplace and explicitly excludes them from 372; that does not identify Kreatorhood or justify applying NiftyConnect’s spender to another contract.
