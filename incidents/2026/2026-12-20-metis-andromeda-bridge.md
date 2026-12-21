---
title: "Metis confirms unauthorized Andromeda minting and later restores its official bridge"
level: 4
date: 2026-12-20
updated: 2026-12-21
tags: [Metis, cross-chain bridge, unauthorized minting]
ecosystems: [ethereum]
summary: "Metis confirmed 25,975 METIS were minted without authorization and removed about 13,920.86 METIS. The official bridge reopened on December 21. The Foundation pledged to cover incident-related user losses. An estimated 12,025.04 METIS reserve gap under full redemption remains in the postmortem."
splash: "Andromeda users with pending official bridge transfers and protocols holding or settling the affected Andromeda assets."
wipe: "Check pending bridge transfers before retrying. Use official Metis support for missing settlements and ignore unsolicited compensation links."
inTheWild: yes
inTheWildNote: "Metis confirmed unauthorized minting on Andromeda."
timeline:
  - date: Dec 15, 2026
    title: "Metis pauses the official bridge after detecting a chain reorganization"
    body: "The initial notice reported no indication of user asset loss. Metis later identified six unauthorized minting transactions totaling 25,975 METIS that day."
  - date: Dec 16, 2026
    title: "Six more bridged assets are minted without authorization"
    body: "The same amounts were burned on Andromeda when withdrawals were requested. Metis tightened node validation rules."
  - date: Dec 17, 12:11 UTC
    title: "Metis pauses the cross-chain messaging contract on Ethereum"
    body: "The team’s blocking measures for 14 related messages took effect at 16:37 UTC. None of those messages resulted in a payout on Ethereum."
  - date: Dec 18, 2026
    title: "Metis restricts four batches with state discrepancies"
    body: "The restrictions prevent those historical records from being used to authorize cross-chain payments."
  - date: Dec 20, 2026
    title: "Metis confirms the minting and reports a partial supply cleanup"
    body: "At Andromeda block 23,552,355 the upgrade removed about 13,920.86 METIS from eight associated addresses. The official bridge remained suspended."
  - date: Dec 21, 14:40 UTC
    title: "Metis confirms official bridge restoration and publishes a postmortem"
    body: "Metis says the bridge is operating again, with the 14 identified messages still blocked. The Foundation pledges to cover incident-related user losses. The postmortem retains the reserve estimate and details remaining node verification."
checklist:
  - title: "Reconcile old pending transfers before retrying"
    hint: "Save the original transaction hash, asset, amount, source and destination chain, and timestamp. Check the original transaction and destination receipt first. If unresolved, retain the records and ask support through metis.io for transfer-specific guidance before resubmitting."
  - title: "Protect wallet access and verify recovery instructions"
    hint: "The upgrade requires no token migration or exchange. Open Metis announcements yourself and ignore unsolicited links offering migration, unfreezing or compensation. Never share your private key or recovery phrase."
  - title: "Reconcile affected protocol and bridge records"
    hint: "For integrations using the official bridge, reconcile Andromeda transaction records against Ethereum payouts before marking transfers settled. Use the official report to distinguish blocked messages from pending unpaid withdrawals. For older pending transfers, reconcile the original records before taking any retry action."
sources:
  - name: "Metis initial bridge suspension notice"
    url: https://www.metis.io/blog/metis-bridge-temporary-suspension-notice
    says: "December 15 precautionary pause after a reorganization and initial assessment that showed no sign of user asset loss."
    primary: true
  - name: "Metis Andromeda security incident update"
    url: https://www.metis.io/blog/metis-andromeda-security-incident-update
    says: "December 20 confirmation of unauthorized minting, containment, asset accounting, bridge reserve estimate and guidance for pending transfers."
    primary: true
  - name: "Metis December 21 postmortem (public copy)"
    url: https://www.nitter.cf/MetisL2/article/2135022651345375352
    says: "Confirms bridge restoration, the Foundation pledge, continuing blocks on identified messages, four validation fixes and outstanding verification."
    primary: true
  - name: "Metis official Telegram bridge-restoration announcement"
    url: https://t.me/s/metis_announcement/2557
    says: "Confirms the bridge is operational and states the Foundation’s commitment to cover incident-related user losses."
    primary: true
---

Metis confirmed on December 20 that transactions minted assets on its Andromeda network without authorization. The earlier December 15 suspension notice reported a detected reorganization and said the team had seen no indication of user asset loss at that point. The later investigation found Andromeda transactions without matching valid requests on Ethereum. Metis identified gaps in node validation and found issues involving sequencer signatures and authorization. It is still investigating how those weaknesses relate to the incident. Confirmed unauthorized minting and the temporary official bridge shutdown warrant L4.

Of **25,975 METIS** minted without authorization, the December 20 upgrade removed about **13,920.86 METIS** from eight associated addresses, reducing total supply by the same amount. About **12,054.14 METIS** was left uncleared, including amounts sent to two addresses with existing balances, amounts used in third-party swaps and network fees. Transfers alone do not establish who controls the addresses or how much can be recovered.

Metis estimates a **12,025.04 METIS** bridge reserve shortfall if all METIS on Andromeda must be redeemable. This estimate accounts for the existing accounting surplus and three outstanding withdrawals totaling about 446.33 METIS already burned on Andromeda. It excludes blocked withdrawals. The two figures measure different things and should not be added. Metis has yet to determine final losses or how many users and protocols were affected.

Metis reported unauthorized mints of 3,857,965.736295 m.USDC, 1,305,048.220067 m.USDT, 405.10588971 WETH, 194,703.38435510 m.DAI, 0.47859767 m.WBTC and 3,037.85800598 m.BUSD. The same quantities were burned within the same Andromeda block when withdrawals were requested. Six of the 14 blocked Ethereum messages corresponded to those assets. Five had no matching bridge burn and three requested 1.35 METIS in total. Ethereum paid none of the 14. The official findings use records through December 20, 05:38 UTC.

On December 21 at 14:40 UTC, Metis [announced](https://www.nitter.cf/MetisL2/status/2135022651345375352) that the official bridge had resumed normal operations. Its [original postmortem](https://x.com/MetisL2/status/2135022651345375352) says the 14 identified messages remain blocked. The Foundation says it will cover incident-related user losses in full. The report gives no final loss figure or completed payout and retains the **12,025.04 METIS** estimated reserve gap under full redemption. The December 20 supply adjustment did not replenish Ethereum-side reserves.

The postmortem describes four changes to node validation covering cross-chain requests, message senders, sequencer signatures and sequencer-change authorization. The revised rules apply from Andromeda block 23,530,029. Metis has not established that all four weaknesses were used in this incident. Metis still needs to resolve a node synchronization issue and verify historical replay results. Users with older pending transfers should reconcile their original transaction and destination receipt and contact official support if needed before resubmitting.
