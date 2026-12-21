---
title: "TAC pauses its TON bridge after a confirmed security incident"
level: 4
date: 2026-12-21
tags: [TAC, TON, DeFi, bridge]
ecosystems: [ton, tac]
summary: "TAC paused its TON bridge and cross-chain routes. GoPlus Security estimated a nominal loss of about $4.97 million after observing unauthorized releases. TAC has yet to publish a reconciled loss figure or recovery plan."
splash: "Users bridging assets between TON and TAC, and integrations that depend on those cross-chain routes."
wipe: "Stop new bridge transactions in both directions and verify service or recovery announcements on TAC's official channels."
inTheWild: 'yes'
inTheWildNote: "TAC confirmed the bridge incident. GoPlus Security reported unauthorized asset releases."
timeline:
  - date: Dec 21, 04:06 UTC
    title: "GoPlus Security reports unauthorized asset releases"
    body: "The firm estimates a nominal loss of about $4.97 million and says the cause of the approval failure remains under investigation."
  - date: Dec 21, 05:17 UTC
    title: "TAC confirms the incident and bridge pause"
    body: "TAC tells users to stop bridging to or from TAC until further notice and warns about fake refund and claim offers."
checklist:
  - title: "Stop bridging in both directions"
    hint: "Pause automated transfers and avoid retrying pending transfers. Check the official TAC announcement channel for the status of your route before resuming."
  - title: "Save transfer and balance records"
    hint: "Record the wallet, origin and destination networks, asset, amount, time and transaction IDs. Check both networks when reconciling pending transfers. An on-chain match alone cannot establish who controls an address or what you lost."
  - title: "Reject refund and claim messages"
    hint: "Open TAC's official X account or announcement channel directly. TAC says it does not send direct messages and has issued no refund or claim links. Decline requests for signatures, seed phrases or fees."
sources:
  - name: "TAC official announcement channel"
    url: https://t.me/s/TACbuild1/44
    says: "Confirms the incident and pause, and identifies the official update channels."
    primary: true
  - name: "GoPlus Security original analysis (public copy)"
    url: https://api.fxtwitter.com/GoPlusSecurity/status/2134863053934166172
    says: "Reports the unauthorized releases and nominal exposure estimate, with the root cause unconfirmed."
    primary: true
---

TAC confirmed a critical incident in the **TON–TAC bridge** and paused the bridge and cross-chain routes. GoPlus Security reports that the bridge had a single voter and authorized releases without matching source events on TON. The reason approval was granted remains unconfirmed. This incident affects the bridge and routes identified by TAC. The available notices do not establish that the TON network itself was compromised.

GoPlus Security's **approximately $4.97 million** is a nominal estimate. TAC has yet to publish a final loss figure, recovery amount or reopening time in the notices reviewed. Confirmed unauthorized releases across bridge routes warrant L4.

The original notices are on X from [TAC](https://x.com/TacBuild/status/2134880986945208354) and [GoPlus Security](https://x.com/GoPlusSecurity/status/2134863053934166172).
