---
title: NFTStrategy Seaport-enabled vaults exploited; Chimpers reports 343 NFTs recovered
level: 4
date: '2026-12-05'
tags:
- NFTStrategy
- TokenWorks
- Seaport
- NFT
- DeFi
summary: TokenWorks confirms exploitation of custom Seaport-enabled strategies. Chimpers says 362 NFTs were taken, 19 sold and 343 recovered to its treasury; CHMPSTR remains frozen. Quit’s earlier counts differ. No completed holder compensation is announced.
splash: Custom NFTStrategy vaults with an OpenSea approval; the reported flaw is in strategy contracts, not all NFT holders’ wallets.
wipe: Follow verified strategy-specific updates; CHMPSTR holders need no action. Reject recovery offers and preserve your position records.
inTheWild: 'yes'
inTheWildNote: TokenWorks and Chimpers confirm exploitation; Quit describes the call sequence.
oneLiner: A vault with an existing marketplace approval could be made to list its own inventory cheaply, then an attacker bought the remainder.
cves: []
fixed: []
timeline:
- date: Dec 5, 2026, 06:27 UTC
  title: Chimpers says the CHMPSTR inventory is taken
  body: The project reports 362 Chimpers taken, detection at 06:29 UTC, sales of 19 between 06:41 and 06:52 UTC, and a transfer block at 06:58 UTC.
- date: Dec 5, 2026, 08:12 UTC
  title: Quit publishes the exploit and initial containment figures
  body: The researcher reports 366 Chimpers, 37 Quirkies and 15 Sweeps, with 344 Chimpers frozen after 22 sales and 340 FWOGS protected. These early counts differ from Chimpers’ later report; frozen assets are not the same as recovered assets.
- date: Dec 5, 2026, 10:13 UTC
  title: Chimpers reports 343 NFTs returned to its treasury
  body: The team says a recovery function was temporarily added for about eight minutes and then removed by restoring the NFT contract. The 19 sold NFTs remain with buyers; CHMPSTR remains frozen and holder plans are undecided.
- date: Dec 5, 2026, 12:12 UTC
  title: TokenWorks reports disabled Seaport integrations
  body: TokenWorks acknowledges the custom implementation bug and says it disabled the GVC and Quirkies integrations to prevent further transfers. This is containment, not proof that every deployment is repaired or that all assets are recovered.
checklist:
- title: Identify the strategy behind your position
  hint: Use your existing records and independently verified project channels to establish the vault and its marketplace approvals. Quit limits this route to strategies with an OpenSea approval; TokenWorks identifies custom Seaport integrations. Do not infer that every NFTStrategy vault, Seaport user or personal wallet is compromised.
- title: Avoid new recovery interactions and retain position records
  hint: Chimpers says holders need no action, CHMPSTR cannot buy or sell, and the NFT collection still trades normally. Keep transaction and position records; do not connect a wallet or sign an unsolicited recovery or refund request. Treasury recovery is not an individual compensation payment.
- title: Use the complete published identifiers for investigation
  hint: Chimpers identifies attacker wallet 0xe969ef90ed7b81382a7126abed9367d38c60b0b0 and recovery transaction 0xeedb1f0b419811eff02087635060994290aa3b956c3fb6c316ec6c3a681de1c8. Compare relevant activity and timing on Ethereum; a match alone does not prove your position was compromised. Transfers alone do not establish cause, ownership or total loss.
- title: Require deployment-specific remediation before resuming
  hint: Track TokenWorks and Chimpers for the affected contract list, disabled or repaired call paths and any holder plan. TokenWorks says GVC and Quirkies Seaport integrations were disabled; Chimpers says CHMPSTR is frozen and its future review may take weeks. The cited sources give no universal fixed version, complete recovery of Quirkies/Sweeps or completed compensation.
sources:
- name: Quit initial NFTStrategy analysis
  url: https://x.com/0xQuit/status/2129126736181043509
  primary: true
  says: Researcher reports the arbitrary-call exploit, OpenSea approval prerequisite, early NFT counts and ERC721C List 13 containment; the early Chimpers figures differ from the later project report. Original disclosure; full public copy listed next.
- name: Quit initial NFTStrategy analysis — public full-text copy
  url: https://teapawt.org/0xQuit/status/2129126736181043509
  says: Accessible copy of the same original disclosure, read in full; not an independent source.
- name: Quit detailed call-sequence explanation
  url: https://x.com/0xQuit/status/2129138669319778535
  primary: true
  says: Explains the partially filled Seaport order and attacker-supplied NFTs satisfying the strategy balance check before the remaining inventory was bought in the next block. Original disclosure; full public copy listed next.
- name: Quit detailed call-sequence explanation — public full-text copy
  url: https://teapawt.org/0xQuit/status/2129138669319778535
  says: Accessible copy of the same original disclosure, read in full; not an independent source.
- name: TokenWorks incident response
  url: https://x.com/token_works/status/2129187157000470923
  primary: true
  says: Confirms a bug in custom Seaport-enabled strategies and disabled integration on GVC and Quirkies; does not say GVC inventory was stolen or that compensation is complete. Original disclosure; full public copy listed next.
- name: TokenWorks incident response — public full-text copy
  url: https://teapawt.org/token_works/status/2129187157000470923
  says: Accessible copy of the same original disclosure, read in full; not an independent source.
- name: Chimpers complete CHMPSTR incident report
  url: https://x.com/ChimpersHQ/status/2129169034016890990
  primary: true
  says: Project reports 362 Chimpers taken, 19 sold and 343 recovered to its treasury, UTC response times, a temporary recovery function, frozen CHMPSTR strategy and no action required from holders. Original disclosure; full public copy listed next.
- name: Chimpers complete CHMPSTR incident report — public full-text copy
  url: https://teapawt.org/ChimpersHQ/article/2129169034016890990
  says: Accessible copy of the same original disclosure, read in full; not an independent source.
---

TokenWorks confirms exploitation of custom NFTStrategy implementations that added Seaport support. Confirmed theft from strategy inventory warrants L4. The prerequisite matters: Quit’s analysis concerns vaults with an existing OpenSea approval, rather than a compromise of every holder’s wallet or of Seaport itself.

Quit explains that `buyTargetNFT()` accepted a caller-directed external call. A crafted Seaport order made the vault its own offerer, so Seaport did not require a separate signature from it. The attacker supplied NFTs that satisfied the strategy’s balance-increase check while leaving its inventory order partly filled, then bought the remaining units for 1 wei each in the next block. This was more than a suspicious transfer: the researcher describes the mechanism and both projects acknowledge exploitation.

The counts remain source-specific. Quit initially reports **366 Chimpers, 37 Quirkies and 15 Sweeps**, with 344 Chimpers frozen after 22 sales; Quit also says the block protected 340 FWOGS still in FWOGSTR. Chimpers’ later report instead gives **362 Chimpers taken, 19 sold and 343 recovered**. These totals differ; the cited primary statements do not reconcile them. No dollar loss is established here.

Chimpers says the 343 recovered NFTs are in its treasury for future rewards, the 19 sold remain with buyers, and CHMPSTR remains unable to buy or sell. The recovery used a temporary NFT-contract function, removed after about eight minutes; the team says other holders’ assets were not moved or at risk. That treasury recovery is separate from a holder refund. Future CHMPSTR plans remain undecided and may take weeks.

TokenWorks identifies custom work for Chimpers, Quirkies and GVC and says it disabled Seaport integrations on GVC and Quirkies. Naming GVC in that response is not evidence that its inventory was stolen. There is no universal patched release or completed compensation announcement in these disclosures, and the Chimpers recovery does not establish a return of the Quirkies or Sweeps. Full public copies are listed alongside the original X disclosures because those originals were not directly readable through the web reader.
