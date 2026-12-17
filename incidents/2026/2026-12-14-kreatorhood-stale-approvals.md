---
title: Kreatorhood’s old marketplace approvals expose Ethereum NFTs and WETH
summary: Revoke.cash traced 827 NFTs taken from 125 wallets in the December attack, worth about $80,000 at collection floor prices. It also found a smaller earlier WETH theft.
splash: Ethereum wallets with outstanding NFT or WETH approvals for the retired Kreatorhood marketplace contract are exposed.
wipe: Revoke all remaining NFT and WETH approvals to the old Kreatorhood spender on Ethereum and verify they are inactive.
inTheWildNote: Revoke.cash traced NFT and WETH theft through old marketplace approvals.
level: 4
date: '2026-12-14'
tags:
- Kreatorhood
- NFT
- Ethereum
- approvals
inTheWild: 'yes'
timeline:
- date: Dec 5, 2026
  title: Earlier WETH theft identified
  body: Revoke.cash later traced about 0.12 WETH taken from seven wallets.
- date: Dec 14, 2026, 21:40 UTC
  title: NFT theft wave begins
  body: Revoke.cash traces 827 NFTs taken from 125 wallets over roughly two hours.
- date: Dec 14, 2026
  title: Researcher warns former users to revoke
  body: Quit identifies the affected spender and urges holders to remove outstanding permissions.
checklist:
- title: Revoke old NFT and WETH permissions
  hint: Use the Revoke.cash incident checker or Ethereum’s Etherscan Token Approval Checker for each wallet you used. In the ERC-721, ERC-1155 and ERC-20 views, display all approvals and match spender 0x086c81a5bd098c8c54c91e5921473281e972f305. Revoke matching approvals, including collection-wide permissions and WETH allowances even for assets you no longer hold. After confirmation, reload and verify that each approval is gone. Disconnecting a wallet leaves its on-chain approvals active.
- title: Check transfers and retain evidence
  hint: Review NFT and WETH activity around December 5 and 14. Save the transaction hashes, token IDs and wallet addresses for any support request. A spender match identifies an approval to review and does not establish a loss.
sources:
- name: Revoke.cash original investigation
  says: Reports the two waves, affected approvals, estimated exposure and floor-price valuation.
  url: https://revoke.cash/exploits/kreatorhood
  primary: true
- name: Quit’s original public warning
  says: Identifies the affected Ethereum spender and urges revocation.
  url: https://x.com/0xQuit/status/2132612296245457133
  primary: true
---

Kreatorhood operated on Ethereum from October 2023 to April 2024. Revoke.cash found that its closed marketplace’s contract could still use authorizations previously granted by users without correctly checking the token owner’s approval for an order. Outstanding permissions exposed both NFTs listed by former users and WETH that users had authorized for offers. The researchers say the contract cannot be paused or fixed and that more than 600 wallets still had open approvals when they checked.

Revoke.cash traced a smaller theft of about **0.12 WETH from seven wallets** on December 5. The larger wave began on December 14, when researchers also publicly warned about the contract. They estimate **827 NFTs from 125 wallets** over about two hours, with a **roughly $80,000** value based on collection floor prices. That estimate describes the NFT cohort and does not establish realized proceeds. **L4** reflects repeated confirmed abuse of live approvals.

The [NiftyConnect incident](/incidents/niftyconnect-stale-approvals/) involved different spender addresses. Check each marketplace separately and do not add their transfer counts as a unique-victim total.
