---
title: Bittensor security investigation prompts TAO service restrictions at exchanges
level: 3
date: 2026-12-30
updated: 2026-12-31
tags:
  - Bittensor
  - TAO
  - exchange
  - investigation
ecosystems:
  - crypto
summary: Kraken marks TAO funding, Custody and staking operational on December 31, after Coinbase resolved its own incident on December 30. Bitvavo still reports a precautionary transfer pause. These provider notices do not establish a network-wide recovery, attack cause or loss total.
splash: TAO transfer and staking workflows; exchange restrictions differ. No confirmed affected-wallet population is established.
wipe: Hold affected transfer automation, reconcile pending requests and follow your exchange’s incident notice before resuming.
inTheWild: unknown
inTheWildNote: Bitvavo reports a suspected incident; confirmed exploitation remains unestablished.
timeline:
  - date: Dec 30, 2026
    title: Exchanges publish TAO service restrictions
    body: Bitvavo reports a precautionary transfer pause and a Bittensor network halt; its notice says balances are unaffected and trading remains available. Coinbase’s initial notice disables trading and staking, delays TAO sends/receives and excludes fiat deposits/withdrawals.
  - date: Dec 30, 08:56 UTC
    title: Kraken reports TAO funding delays
    body: Its first incident update warns that TAO deposits and withdrawals may be delayed; other funding methods are operating normally.
  - date: Dec 30, 12:03 UTC
    title: Kraken specifies additional Custody restrictions
    body: TAO deposits, withdrawals and staking on Kraken Custody are unavailable. The notice still describes general TAO funding as potentially delayed, not a universal suspension of all Kraken services.
  - date: Dec 30, 18:21 UTC
    title: Coinbase re-enables TAO trading and staking
    body: Coinbase enters monitoring with possible delays; this update says sends/receives remain disabled, without establishing when that restriction began.
  - date: Dec 30, 18:46 UTC
    title: Coinbase re-enables TAO sends and receives
    body: Some users may still experience delays. At this point the incident is monitoring, not resolved; this does not establish Bitvavo or Kraken Custody recovery.
  - date: Dec 30, 23:08 UTC
    title: Coinbase marks its TAO service incident resolved
    body: Its final update and resolved timestamp end Coinbase's monitoring phase. The notice adds no network-wide recovery, attack-cause, loss or compensation findings; Bitvavo and Kraken still had separate restrictions at that point.
  - date: Dec 31, 10:32 UTC
    title: Kraken resolves its TAO funding and Custody incident
    body: The final update marks the incident resolved and changes TAO funding, Institutional Custody and staking components to operational. It does not establish that every pending request has completed or that Bitvavo has reopened transfers.
checklist:
  - title: Identify TAO dependencies and suspend automatic transfer retries
    hint: Inventory TAO deposits, withdrawals, staking jobs and treasury workflows. Check your provider’s incident detail before submitting another transfer. Hold new automated sends and retry jobs while its service is paused or delayed; preserve request IDs, timestamps, network and transaction hashes for reconciliation. These are precautionary operational steps, not evidence your account was breached.
  - title: Check restrictions on the platform you actually use
    hint: Read the linked Bitvavo, Coinbase and Kraken incident pages separately. Kraken’s December 31 resolution supersedes its earlier funding delays and unavailable TAO Custody transfers/staking; its three affected components are now operational. An available balance, an open trading market and an enabled withdrawal route are different checks. Match each platform’s current notice with the operation you need; do not assume another exchange’s open market means TAO transfers or staking have resumed.
  - title: Reconcile pending operations before restarting automation
    hint: Compare local requests with exchange receipts and the latest transaction status. Keep pending, failed and completed operations separate, investigate unexpected debits through the provider’s support channel, and avoid duplicate sends while status is unresolved. Coinbase resolved its incident on December 30 at 23:08 UTC and Kraken on December 31 at 10:32 UTC, but confirm your own pending receipts before restarting jobs. Bitvavo still reports a transfer pause. Resume each workflow only after an explicit applicable recovery notice and reconciliation; none of these incident notices gives a universal restart deadline.
  - title: Keep exposure evidence distinct from loss claims
    hint: For incident response, retain affected account and operation records. A transfer, sale, displayed balance or temporary service halt alone does not establish unauthorized access, ownership or a reconciled loss. Wait for the affected service’s investigation before asserting a cause or total; this source set supplies no forensic indicators, patch version or recovery procedure for compromised wallets.
sources:
  - name: Bitvavo TAO incident detail
    url: https://status.bitvavo.com/incidents/01MB31AN287BY654P3SYS9Y7PW
    primary: true
    says: First-party December 30 precautionary transfer pause, suspected network security incident, reported halt and platform-specific balance/trading statement; no restart deadline.
  - name: Coinbase TAO incident detail
    url: https://status.coinbase.com/incidents/s6h7wngjbs7h
    primary: true
    says: "First-party history: initial restrictions, trading/staking restored at 18:21 UTC and sends/receives at 18:46 UTC with possible delays; incident resolved at 23:08 UTC, fiat unaffected."
  - name: Coinbase incident detail API
    url: https://status.coinbase.com/api/v2/incidents/s6h7wngjbs7h.json
    primary: true
    says: "The same Coinbase notice and its timestamp metadata, not independent corroboration: opened December 30 at 07:20 UTC, initial update edited at 08:26 UTC; restoration notices at 18:21 and 18:46 UTC, final resolution at 23:08:38 UTC."
  - name: Kraken TAO funding and custody incident
    url: https://status.kraken.com/incidents/jxpsvyxv8hhb
    primary: true
    says: December 30 funding-delay and Custody restriction notices, followed by December 31 resolution at 10:32 UTC; the incident detail records provider-specific recovery.
  - name: Kraken incident detail API
    url: https://status.kraken.com/api/v2/incidents/jxpsvyxv8hhb.json
    primary: true
    says: Same Kraken notice and timestamp metadata, not independent corroboration; resolved December 31 at 10:32:25 UTC with TAO funding, Institutional Custody and staking components changed to operational.
---

Three exchanges document operational restrictions during a suspected Bittensor security incident. Bitvavo reports a network halt in its precautionary notice, while Coinbase and Kraken have now marked their own incidents resolved after service restoration. L3 reflects the disruption to a widely used crypto network’s exchange and staking workflows, with the security cause still unresolved in these sources. It does not mean a confirmed exploit or a verified mass theft.

**The platforms’ statements differ in scope.** Bitvavo says its customers’ TAO balances are unaffected and its trading market remains open. Coinbase initially disabled TAO trading and staking and reported transfer delays; its later updates re-enable those services while warning of possible delays. Fiat deposits and withdrawals remain unaffected. Bitvavo’s balance statement is not a guarantee about every wallet or platform. These notices do not establish how many accounts were affected or a reconciled loss total.

Coinbase’s API records the incident opening at **07:20 UTC on December 30**, and the initial update’s edit at **08:26 UTC**. The displayed post time is not proof that every restriction began at the opening timestamp. Bitvavo’s visible clock has no timezone, so only its December 30 date is used. The original notices supplied no restart deadline. Coinbase subsequently reports staged restoration, as detailed below; that does not establish recovery at the other providers.

This event is separate from [Coinbase’s December 25 deposit-processing theft](/incidents/coinbase-deposit-processing-theft/). These status notices do not link the causes or establish that these exchanges’ own systems were compromised. The immediate task for operators is to preserve and reconcile pending TAO operations, rather than infer a cause from transfers or treat a resumed trading market as network recovery. The checklist gives precautionary operational guidance; it does not assert a vendor-mandated universal credential reset or wallet migration.

**Kraken’s scope differs by service.** Its December 30 **08:56 UTC** incident notice warns of possible TAO deposit and withdrawal delays. At **12:03 UTC**, it additionally reported that TAO deposits, withdrawals and staking on **Kraken Custody** were unavailable. That update described other funding and custody services as normal and provided no restart deadline; it is superseded by the December 31 resolution below. These are notice-publication times, not proof of the precise onset of every restriction. The detail page and API carry the same account and are not two independent confirmations of an exploit. A generic status index or an open spot market does not establish that this Custody workflow has recovered.

**Coinbase staged restoration.** At **18:21 UTC on December 30**, Coinbase re-enabled trading and staking while describing sends/receives as still disabled. At **18:46 UTC**, it re-enabled sends and receives as well, warning that some users may still see delays. At **23:08:38 UTC**, its final update and resolved timestamp mark the incident resolved, superseding the monitoring state. These times are converted from the API's explicit UTC−08:00 offset; they are notice times, not proof that every individual pending operation completed then. This supersedes the earlier Coinbase restrictions; Kraken’s later recovery is recorded separately below, while Bitvavo still reports a transfer pause. Resume only the applicable operation after reconciliation; this is no confirmation of compensation, network-wide recovery, attack cause or losses.

**Kraken recovery on December 31.** At **10:32:25 UTC**, Kraken marked this incident resolved. Its update explicitly changes the affected **TAO funding, Kraken Institutional Custody and staking** components to operational. This supersedes its December 30 restriction notices. It is a provider-specific recovery statement, not proof that every queued transfer or staking request completed at that instant. Reconcile pending operations before restarting automation. Bitvavo’s separate notice still reports a pause; no network-wide recovery, completed reimbursement or final attack findings follow from Kraken’s closure.
