---
title: "EVAA freezes four TON lending pools after roughly $1.21 million is taken from its Main Pool"
level: 4
date: 2026-12-19
tags: [EVAA, TON, DeFi, lending]
summary: >-
  EVAA confirmed that an attack on its Main Pool drained about 796,299 USDT, 494,071 TON and smaller amounts of other assets. The protocol estimated the outflow at $1.21 million and paused operations across all four lending pools.
splash: "EVAA Main Pool positions on TON were exposed. Main, LP, Alts and Stable pool operations were paused."
wipe: "Save position records and follow the official recovery updates. Ignore unsolicited claim links or bots."
inTheWild: 'yes'
inTheWildNote: "EVAA confirmed unauthorized borrowing from its Main Pool."
timeline:
  - date: Dec 19, 2026, 04:07–05:30 UTC
    title: Main Pool suffers unauthorized borrowing
    body: EVAA attributes the outflow to deposit accounting in the lending contract.
  - date: Dec 19, 2026, 06:51 UTC
    title: EVAA pauses the Main Pool
    body: The operator then pauses its LP, Alts and Stable pools.
  - date: Dec 19, 2026, 09:26 UTC
    title: EVAA confirms the incident
    body: The operator gives an initial estimate of the two main assets involved.
  - date: Dec 19, 2026, 13:55 UTC
    title: EVAA publishes a follow-up
    body: The operator says all operations remain paused. It is working on a fix and asking exchanges to freeze the funds.
checklist:
  - title: Verify pool status before transacting
    hint: Open EVAA's official app or announcement channel from a trusted bookmark. Confirm the status of your own pool before attempting any deposit, withdrawal, borrow or repayment.
  - title: Preserve position records
    hint: Save your wallet address, relevant transaction IDs and position history privately. EVAA says positions remain recorded on-chain and the displayed tsTON balance may be inaccurate.
  - title: Verify any claim or reopening instructions
    hint: Use EVAA's official announcements for compensation and reopening updates. Ignore unsolicited links, direct messages and bots. Never share a seed phrase or sign a transaction you do not understand.
sources:
  - name: EVAA initial incident notice
    url: https://t.me/s/evaatg/211
    primary: true
  - name: EVAA Main Pool incident follow-up
    url: https://t.me/s/evaatg/212
    primary: true
---

EVAA traced the theft to an accounting flaw in its lending contract that let a borrower obtain more credit than the collateral supported. The operator says the flaw was in the pool contract, and that administrator keys and price oracles were unaffected. EVAA identified only the Main Pool as exploited. The other three pools were paused as a precaution.

The $1.21 million figure is EVAA's estimate of assets borrowed out during the attack. The team has announced work on recovery and a fix. Its update gave no reopening date, compensation terms or confirmed recovery amount.
