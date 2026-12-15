---
title: "NiftyConnect approval exploit: first theft confirmed, later transfer scope and intent differ"
level: 4
date: 2026-12-14
tags:
  - NiftyConnect
  - NFT
  - Ethereum
  - approvals
summary: Chainalysis confirms 29 NFTs stolen through old NiftyConnect approvals. Anceta traces 372 transfers by its earlier cutoff; OnchainBeat later reports at least 595 from 119 wallets, unverified. Some later transfers may be rescue. Revoke the old Ethereum spender per collection; disconnecting is insufficient.
splash: Ethereum NFT holders with remaining collection or token approvals to the old NiftyConnect exchange contract.
wipe: Check Ethereum NFT approvals and revoke the old NiftyConnect spender for every affected collection; verify the confirmed result.
inTheWild: yes
inTheWildNote: Chainalysis confirms the first 29-NFT theft; later transfers are not all proven malicious.
cves: []
fixed: []
timeline:
  - date: Dec 14, 2026
    title: Auditor warns of attacks against residual marketplace approvals
    body: Quit describes zero-price orders that transfer another owner’s NFT and identifies the old NiftyConnect contract whose approvals should be revoked. The post displays a time without a timezone, so no clock time is assigned here.
  - date: Dec 14, 2026
    title: Independent tracing separates two transfer waves
    body: "Anceta counts 372 NFTs from 78 owner addresses across 43 transactions: 29 from six addresses, then 343 from 74 with two addresses overlapping. Four first-wave sales yielded about 8.76 ETH. The second wave may be theft or rescue; neither its value nor the actor’s identity is established. Read through 16:22 UTC, not a current total."
  - date: Dec 14, 2026
    title: Chainalysis confirms the first theft and reports another actor
    body: Chainalysis confirms 29 NFTs stolen and four sold for about $12.9K, with Railgun funding and proceeds flow. It also reports 434 NFTs/74 victims using a similar method, without naming that contract or address; that count cannot simply be added to the NiftyConnect transfer sets.
  - date: Dec 15, 2026
    title: Later report expands transfer scope at a later cutoff
    body: OnchainBeat updates its own event-log count to at least 595 NFTs from 119 wallets, adding 223 NFTs from five more addresses between 18:00 and 23:50 UTC on December 14. Its cutoff is December 15, 03:32 UTC. This later count is unverified independently and does not establish that every transfer was theft.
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
  - name: Chainalysis original NFT-theft investigation statement
    says: December 14 primary confirmation of 29 NFT theft/four sales about $12.9K and Railgun trail. Another reported actor took 434 NFTs from 74 victims using a similar method; no address/contract supplied for that independently unverified figure. Does not establish all 372/595 transfers as malicious.
    url: https://x.com/chainalysis/status/2132525802398900440
    primary: true
  - name: OnchainBeat later event-log analysis and correction
    says: Updated December 15, 03:45 UTC; reports at least 595 NFTs/119 wallets through named NiftyConnect contract, seven taking addresses, adding 223 evening transfers; cutoff 03:32 UTC. Original reported event-log analysis, independently unverified. Corrects earlier direct-call-only count and distinguishes unidentified Chainalysis 434 figure.
    url: https://onchainbeat.com/news/2026/12/old-niftyconnect-contract-flaw-drains-at-least-29-nfts/
    primary: false
updated: 2026-12-15
---

On December 14, security auditor **Quit** warned that someone was draining NFTs from holders who retained approvals to an old **NiftyConnect** marketplace contract on Ethereum. The report describes the attacker submitting a zero-price order with the attacker as both buyer and seller and embedded instructions that transfer a victim’s NFT. Quit attributes this to the exchange failing to check that the NFT owner is the seller who signed the order. Chainalysis independently confirms the first 29-NFT theft; the later tracing below adds source-specific transfer counts, without establishing a vendor-final forensic conclusion or total stolen value.

The actionable prerequisite is an existing NFT permission to **`0xad7ce050e176fdf23520330f0e7f342276b3c891`**, not merely having visited a marketplace. A permission granted years ago can remain active. Revocation must remove that spender’s authority in each affected NFT collection, including any token-specific permissions. Disconnecting a wallet from the website does not do that, and hardware storage of the signing key does not cancel permissions already recorded on-chain.

This entry is raised from L3 to L4 because Chainalysis’s original investigation confirms real theft in the first wave. That does not settle every later transfer: the 343-NFT wave may have been a rescue, and no individual attacker identity is established. No CVE, installable fixed version, complete affected-wallet list or total stolen value is established here. Reports concerning other NFT marketplaces require their own contract and evidence checks; the NiftyConnect spender must not be applied to them by analogy.

Revoke through a trusted approval interface, confirm the resulting permission on Ethereum and preserve evidence of unexpected transfers. Revocation prevents further use of the removed permission; it does not reverse completed transfers. No recovery service or replacement contract is endorsed by this warning.

Anceta’s original December 14 study and data reconstruct **372 NFTs transferred from 78 distinct owner addresses** in 43 transactions. The first wallet moved 29 NFTs from 6 addresses between 03:39 and 04:19 UTC; four sales returned approximately **8.76 ETH**. That is observed sale proceeds, not the value of all 372 NFTs, a confirmed recovery or a final loss total. The second wallet moved **343 NFTs from 74 addresses**, two shared with the first group, between 15:49 and 16:09 UTC. Anceta could not determine whether the second wave was theft or a rescue, and did not value it. Neither wallet is tied to a named person.

The report read transfers through **December 14, 16:22 UTC** and found the second group unsold and unmoved at that cutoff. It reports 286 historical approving wallets, 49 still holding exposed NFTs at 16:18 UTC, and no revocations in the 88 minutes after the warning. These are historical research observations, not current balances or a claim that only 49 wallets can be exposed. It separately describes 129 NFTs moved through another unnamed marketplace and explicitly excludes them from 372; that does not identify Kreatorhood or justify applying NiftyConnect’s spender to another contract.

Chainalysis’s **December 14 original statement** confirms the first **29 NFTs stolen**, four sold for about **$12.9K**, and a Railgun funding/proceeds trail. The dollar figure describes those sales, not all transferred NFTs. It separately reports another actor moving **434 NFTs from 74 victims** using a similar method, without identifying the contract or address for that count; that second figure remains independently unverified here. Do not add 434 to 372 or 595, or equate it with the 343-NFT wave.

**OnchainBeat’s December 15 update** reports **at least 595 NFTs from 119 wallets**, including the earlier 372 plus 223 evening transfers by five more addresses. Its **December 15, 03:32 UTC cutoff** is later than Anceta’s. The report corrects an earlier count that considered direct calls but missed intermediary calls; its larger total remains **independently unverified** here. It reports no public intent statement from the seven addresses and does not resolve whether every later movement was theft or rescue. The earlier Anceta reconstruction is retained as a historical subset, not a current final loss total.
