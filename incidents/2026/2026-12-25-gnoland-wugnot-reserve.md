---
title: Gno.land loses 1 million GNOT from wugnot reserve; mainnet upgraded but transfers stay paused
level: 4
date: '2026-12-25'
tags:
- Gno.land
- GnoVM
- wugnot
- mainnet
- reserve theft
summary: Gno.land confirms an attacker withdrew 1 million GNOT without backing from the wugnot reserve. Mainnet resumed on security release v1.10.0 after a coordinated halt, but GNOT transfers and GPAS remain disabled in the latest official update. NewTendermint pledges to cover the loss; completed replenishment or reimbursement is not confirmed.
splash: Gno.land mainnet (gnoland-1) wugnot reserve users, GNOT transfer and package-deployment integrations, and mainnet node operators.
wipe: Mainnet nodes must run v1.10.0 after the coordinated halt; keep transfers and GPAS integrations paused until explicitly re-enabled.
inTheWild: 'yes'
inTheWildNote: NewTendermint confirms an unauthorized 1 million GNOT withdrawal from the wugnot reserve.
fixed:
- product: Gno.land mainnet node
  version: 1.10.0
  status: Coordinated VM security upgrade; transfers and GPAS still disabled in official update
timeline:
- date: Dec 24, 2026, 18:55:42 UTC
  title: Unbacked wugnot is redeemed against the reserve
  body: The company’s first transaction table records 1,000,000 GNOT withdrawn from the reserve at block 2508390.
- date: Dec 24, 2026, 20:14:33–20:18:38 UTC
  title: Funds move through a MEXC deposit address
  body: 'The next tables record 1,000,000 GNOT entering the deposit address, then 999,999.9985 GNOT moving to an address labelled MEXC #1. Exchange trade data do not identify account owners.'
- date: Dec 25, 2026, 02:48:31–02:48:59 UTC
  title: Emergency transfer restrictions and address freeze execute
  body: NewTendermint dates Proposal 24 execution to 02:48:31 and an attacker-address freeze to 02:48:59. GPAS is also disabled, without a separate timestamp.
- date: Dec 25, 2026, 05:32 UTC
  title: NewTendermint publishes the incident statement
  body: It confirms the reserve shortfall, reproduced flaw and MEXC user restriction. Fix, chain upgrade and reserve restoration are planned; replacement funding and timing are not yet final.
- date: Dec 25, 2026, 19:32 UTC
  title: Jae Kwon pledges coverage and says a patch is ready
  body: The original post attributes the flaw to GnoVM, values the loss at about $25,000 and says NewTendermint will cover it. This is a commitment, not proof of completed payment.
- date: Dec 25, 2026, 22:21 UTC
  title: v1.10.0 security release is published
  body: The release requires a coordinated restart after block 2546700; its 09:16 UTC halt time is explicitly approximate.
- date: Dec 26, 2026, 09:15 UTC
  title: Mainnet halts for the security upgrade
  body: The later official update reports the actual planned halt at block 2546700 and says the chain resumed about four minutes later on v1.10.0. Older binaries cannot run after the halt.
- date: Dec 26, 2026, 10:14 UTC
  title: Upgrade confirmation keeps business restrictions in place
  body: The project confirms mainnet is live on v1.10.0 while GNOT transfers and GPAS remain disabled; a separate re-enable announcement is promised.
checklist:
- title: Upgrade and verify mainnet nodes through the official release
  hint: Use https://github.com/gnolang/gno/releases/tag/v1.10.0 and confirm gnoland version reports v1.10.0. Verify downloaded artifacts with the release’s checksums and provenance instructions before running them; use its signed container references if applicable. Mainnet’s halt was block 2546700. The gnoland release instructions leave halt_height at 0 in config.toml and add no start flag; gnoweb moves after the halt. Follow the coordinated upgrade procedure rather than treating this as an arbitrary restart.
- title: Follow the historical sequence when syncing from genesis
  hint: The release requires v1.7.1 with GNOROOT at its matching checkout or image up to height 1651500, then v1.8.1 up to 2300800, then v1.9.0 through the security halt, and v1.10.0 afterwards. Do not apply the final binary to the entire historical replay or reuse a mismatched GNOROOT. These instructions concern Gno.land mainnet, not an unsupported claim that every Gno deployment shares the same upgrade boundary.
- title: Keep transfer and package workflows paused until explicitly restored
  hint: Read https://x.com/_gnoland/status/2136767687007363234 and subsequent official updates. The confirmed chain restart does not re-enable GNOT transfers or GPAS package approvals. Keep deposit/withdrawal and new-package workflows gated, retain pending transaction identifiers and verify current restrictions with the network before retrying. Do not use unsolicited bridges, rescue scripts or claim portals to bypass restrictions.
- title: Reconcile every published address and transaction indicator
  hint: 'On gnoland-1, inspect contract gno.land/r/gnoland/wugnot, reserve g15vj5q08amlvyd0nx6zjgcvwq2d0gt9fcchrvum, attacker withdrawal wallet g1tjjm867t0psf2qyrvsxs4u7vyfuzwlyhavp0f9, MEXC deposit g1aq0glyvlj7zla5z454m2l5sq9vupf0d5e9p3nq and the address labelled MEXC #1, g1qv7xyf0428mmng6x6cpjdw3t4yt702zs9rgp29. The three fund-flow transaction IDs are 74906d4b21f1fbd8128e4f5c2b9328eccb99fad5a8dda76ee19f2db5e77b769c, cda70c71d6560401b92ae436cd68e7eba1a0c201b16fbbe1051c31cc8f14043d and 83fd3649c28dd804016b989fedaf406ab93791bb665f08a63945d63d751c56b8. The statement links e436006c8a6c21e634133f39d83b877b0895fd6a57bf79dbb9c7f017d78b6933 as governance-containment evidence, not an attack transaction. Preserve balances, node version, logs and UTC timestamps. A match alone does not prove your account was attacked; exchange and reserve addresses are not all attacker-controlled.'
- title: Verify reserve restoration and any recovery separately
  hint: Follow NewTendermint’s official statement and coverage pledge for actual reserve funding, transfer re-enablement or individual support. MEXC account restriction is not confirmation that assets were returned; a company-funded replacement is not attacker recovery. The statement’s police report was planned, not confirmed filed. No completed replenishment, payout schedule or claim procedure is established by the checked sources. Never disclose a recovery phrase or pay an advance recovery fee.
sources:
- name: NewTendermint original incident article, full public copy
  url: https://api.fxtwitter.com/_gnoland/status/2136334314631807161
  primary: true
  says: Original https://x.com/_gnoland/status/2136334314631807161, December 25 at 05:32:46 UTC. Full article and three embedded transaction tables read; confirms 1 million GNOT reserve withdrawal, addresses/hashes, UTC times, MEXC restriction, preserved evidence and planned remediation.
- name: Jae Kwon original coverage and GnoVM statement, public copy
  url: https://api.fxtwitter.com/jaekwon/status/2136545543379894369
  primary: true
  says: Original https://x.com/jaekwon/status/2136545543379894369 at December 25 19:32:07 UTC, despite some December 26 news dates. Pledges company coverage, gives about $25k valuation and says a GnoVM patch exists; does not prove deployment or repayment.
- name: Official mainnet upgrade confirmation, public copy
  url: https://api.fxtwitter.com/_gnoland/status/2136767687007363234
  primary: true
  says: Original https://x.com/_gnoland/status/2136767687007363234 at December 26 10:14:50 UTC. Confirms 09:15 halt at block 2546700, restart about four minutes later on v1.10.0, older-binary rejection and continuing transfer/GPAS restrictions.
- name: Gno official v1.10.0 release
  url: https://github.com/gnolang/gno/releases/tag/v1.10.0
  primary: true
  says: December 25 coordinated mainnet VM security release, verified through the GitHub release API; supplies version, historical replay boundaries, configuration and artifact-verification guidance. Its halt clock time is approximate.
---

NewTendermint disclosed on December 25 that an attacker created an unbacked wugnot balance and redeemed **1,000,000 GNOT from the contract reserve** on December 24. The official article supplies three transaction tables, with the withdrawal at 18:55:42 UTC and subsequent movements through MEXC-linked addresses at 20:14:33 and 20:18:38 UTC. Confirmed reserve theft and mainnet restrictions support L4. This is not a finding that every wallet or signing key was compromised.

The article values the missing tokens at **28,800 USDT using the price of 0.0288 USDT before the sale**. Jae Kwon’s original December 25 post describes about **$25,000**, pledges that NewTendermint will cover it and attributes the issue to GnoVM. Keep these valuations attributed rather than combining them. The article also describes about 1.19 million GNOT sold for about 26,000 USDT in public exchange data; it explicitly says that feed cannot identify the seller. Those market totals do not establish the attacker’s proceeds.

The original statement reports emergency restrictions, an address freeze and a restricted MEXC user, with 31 evidence records preserved. Funding the reserve, a police report and the upgrade were still planned then. The December 26 official update subsequently confirms **mainnet is running v1.10.0** following the coordinated halt and roughly four-minute restart, but explicitly keeps **GNOT transfers and GPAS disabled**. A running chain is not full service restoration, and a coverage pledge is not proof of paid compensation or recovered assets. The release’s approximate 09:16 halt estimate is superseded for the event timeline by the project’s actual 09:15 report.
