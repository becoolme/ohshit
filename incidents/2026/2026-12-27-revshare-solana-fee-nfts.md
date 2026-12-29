---
title: RevShare patches Solana vault exploit, but stolen fee NFTs retain future revenue rights
level: 4
date: '2026-12-27'
tags:
- RevShare
- Solana
- fee NFTs
- vault
summary: RevShare confirms its Solana vault was exploited and patched. Stolen fee NFTs can still divert affected projects’ fees; patching cannot recover transferred positions. The project reviewed 599 exploit transactions and 104 transferred Meteora positions. Permanently locked liquidity and future Token-2022 withdrawal rights have different exposure.
splash: Projects with tokens, fee positions or withdrawal authority tied to the affected RevShare Solana vault; mixed setups need both checks.
wipe: Verify vault assets and Token-2022 authority; affected 50/50 fee-position projects should assess migration with official support.
inTheWild: 'yes'
inTheWildNote: RevShare confirms exploitation and stolen positions; reviewed transactions are not victims.
cves: []
fixed: []
timeline:
- date: Dec 27, 2026, 20:43 UTC
  title: RevShare discloses vault exploitation and completed emergency upgrade
  body: The original post’s UTC metadata establishes disclosure before December28 media reports. The project says already-transferred positions cannot be recovered by the patch and recommends migration assessment for affected 50/50 fee splits.
checklist:
- title: Classify what your project held in the affected vault
  hint: With your project administrator, check direct token balances, Meteora positions, Raydium fee NFTs and Token-2022 withdrawal authority separately. Mixed projects must check both mechanisms. RevShare says projects with none of these tied to the affected vault are outside scope. Direct token balances may have been partly or entirely lost; the 50/50 safeguard applies only to fee positions.
- title: Assess migration if fee positions were stolen
  hint: RevShare recommends affected 50/50 projects evaluate a new token and liquidity pool with its official support. The stolen NFT can still collect half of the project’s claimable fees; the other half is in a separate program. A completed contract upgrade does not return transferred NFTs or their fee rights. Confirm your new ownership and fee destination before using a replacement; no completed restitution program or total monetary loss is announced.
- title: Verify Token-2022 authority and the upgraded operation
  hint: For projects using only Token-2022 transfer-fee withdrawal authority, verify that authority is unchanged. RevShare says this category retains future collection rights and needs no migration because of the stolen fee NFTs; resume claiming through the upgraded program only once normal operation is confirmed. Accrued fees were nevertheless collected from 20 tokens. Do not extend this exclusion to a project that also lost fee NFTs.
- title: Preserve and compare all published transaction references
  hint: RevShare publishes receiving wallet HYw1qEwtVxcX9cYDo3g2WZyxr8nkbVRf3CqwL6GgPBVQ; example exploit transaction 25ZHfDvYystef8Fv4YeesYEzbqR9KxpHX34fbnVNuYb6kYiENjEseyUwAMFY2CCQfft1JMYfeCHh3vEkVePQqoak; verified upgrade transaction 2HryCFwwgHpdyFJaqrmSrZxjwPiqe1sLiaSVkuNjnu9zdmgRUXXbPRxbePsMBwx5mwcGZWbciHESPFtcgKAWPuba. Compare vault position ownership, fee destinations and your own transaction records; a reference match alone does not prove your exposure or total loss. Retain evidence and verify support/migration messages through an independently known official channel, without sharing wallet recovery material.
sources:
- name: RevShare original vault incident and migration notice
  url: https://x.com/revshare_app/status/2137288314184941700
  primary: true
  says: 'Full original read through the public author-attributed copy below: exposure categories, 599 reviewed transactions, 104 positions, locked-liquidity qualification, completed upgrade, three references and conditional migration. Original web reader unavailable.'
- name: Public copy of the same RevShare original
  url: https://api.fxtwitter.com/revshare_app/status/2137288314184941700
  primary: true
  says: Complete text and explicit December27 20:43:37 +0000 2026 timestamp read. Same evidentiary origin, not independent corroboration; December28 media dates do not replace the original disclosure date.
---

RevShare says an authorization flaw in its Solana mainnet vault allowed an external program to misuse vault signing authority and transfer fee positions. It reports an emergency mainnet patch and no evidence that deployer keys or administrative credentials were compromised. The confirmed asset theft supports L4; this is not a cryptographic-signature break.

Its review covers **599 exploit transactions**, **104 transferred Meteora positions** and accrued fees collected from **20 tokens**. These are different populations, not unique victims or a monetary total. The project reports permanently locked liquidity in all 104 positions; 75 had no unlocked liquidity and 29 had less than 0.000001% unlocked. Its claim that permanently locked liquidity cannot be withdrawn must not become a claim that every underlying unit was locked or that no assets were lost.

For stolen fee NFTs, fee ownership persists after the patch. The 50% figure concerns the project’s claimable fees, not half of all liquidity or direct token balances. Token-2022-only projects whose authority is verified unchanged retain future rights, although accrued fees were taken. RevShare says it escalated evidence to authorities and will support migration; neither action establishes completed recovery or compensation.
