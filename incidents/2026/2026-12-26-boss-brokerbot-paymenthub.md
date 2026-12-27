---
title: BOSS Brokerbot loses 11,125 share tokens through PaymentHub reentrancy
level: 4
date: '2026-12-26'
tags: [BOSS, Aktionariat, Ethereum, smart contracts]
summary: ExVul and SlowMist report an attack on Boss Info AG's Brokerbot through PaymentHub v12, releasing 11,125 BOSS across 50 purchases for an insufficient payment. ExVul reports 23.4167 ETH in proceeds before gas. The reports do not establish a vendor fix, compensation or compromise of every Brokerbot or investor wallet.
splash: The reported Boss Info AG Brokerbot and integrations using the identified PaymentHub v12 contract; other deployments need separate checks.
wipe: Operators should check PaymentHub dependencies and suspend exposed routes where possible; await verified vendor remediation before restoring them.
inTheWild: 'yes'
inTheWildNote: ExVul and SlowMist independently describe the December 26 contract attack.
timeline:
- date: Dec 26, 2026, 06:27 UTC
  title: ExVul reports a BOSS Brokerbot attack
  body: The researcher reports 11,125 BOSS acquired across 50 purchases and converted into 23.4167 ETH before gas, and identifies the attacker, victim, PaymentHub and transaction.
- date: Dec 26, 2026, 14:20 UTC
  title: SlowMist publishes its own analysis
  body: SlowMist identifies PaymentHub v12, explains insufficient payment and the use of BOSS as collateral to obtain ZCHF, and reports 23.41 ETH in realized proceeds. Its nested-call count is expressed differently from ExVul's; both report 50 purchases.
checklist:
- title: Identify and restrict the exposed payment route
  hint: Operators should compare deployed dependencies with PaymentHub v12 at 0xa537D23a76EC454F0874AD4508794b17eD9BE610 and the reported Brokerbot at 0x3E73d3Fc22A8637b2c16790Aa2c0E2d552d44E69. As a precaution, suspend affected payment or trading routes where you control them and coordinate with Aktionariat and the issuer. Do not assume every deployment is affected or that a different contract is fixed without a verified vendor statement.
- title: Preserve the complete published transaction indicators
  hint: ExVul and SlowMist identify attacker 0xB929C7215c0ec8EbAD5fBf73b1Da63bccfFf1896, victim 0x3E73d3Fc22A8637b2c16790Aa2c0E2d552d44E69, PaymentHub 0xa537D23a76EC454F0874AD4508794b17eD9BE610 and transaction 0x064f951c4c13d2d2d96753d9ad15eadabb4850d184b4ff257048651d48de1b3c. SlowMist also gives function selector 0x5daf206a and abbreviated token/position prefixes 0x65E25Ba0 and 0xE0667E76; these prefixes are not complete addresses. Preserve relevant traces, events, payment and share records. A match alone does not prove cause, asset ownership or loss.
- title: Verify remediation before restoring trading
  hint: Ask Aktionariat and Boss Info through independently verified channels for the affected-contract scope, replacement or patch, validation and recovery status. Check that your integration actually uses the approved deployment before restoring it. The cited researcher reports provide no confirmed fixed version, completed recovery or compensation plan; these operator steps are precautionary engineering advice.
- title: Keep investor-wallet and company-asset claims separate
  hint: Compare your own transactions and official issuer notices without connecting a wallet to unsolicited recovery sites. The reports concern a Brokerbot payment flaw and do not show that every BOSS holder's wallet or private key was compromised. Do not disclose a recovery phrase or sign a supposed reimbursement transaction sent by an unsolicited account. Preserve evidence and ask the issuer for account-specific guidance.
sources:
- name: ExVul original alert, readable public copy
  url: https://api.fxtwitter.com/exvulsec/status/2136710495243501969
  primary: true
  says: Public copy of ExVul's December 26 06:27 UTC post; 11,125 BOSS, 50 purchases, 23.4167 ETH before gas, PaymentHub reentrancy and full transaction/contract indicators. Describes 49 reentries.
- name: SlowMist original alert, readable public copy
  url: https://api.fxtwitter.com/SlowMist_Team/status/2136829400729735275
  primary: true
  says: Public copy of SlowMist's December 26 14:20 UTC post; PaymentHub v12, 48 reentrant payFrom calls plus an initial call and deepest payAndNotify, 50 trades, collateral-based proceeds and 23.41 ETH. Gives full indicators plus two abbreviated address prefixes.
---

ExVul and SlowMist report a confirmed attack against **Boss Info AG's BOSS Brokerbot** through Aktionariat's **PaymentHub v12** on December 26. Both identify the same transaction and **11,125 BOSS across 50 purchases**. The reports describe active contract exploitation, supporting L4. They do not establish that all Aktionariat Brokerbots, Boss Info corporate systems or investor wallets were compromised.

The reported payment check relied on a Brokerbot's ZCHF balance before and after an external token operation. Reentrancy let multiple pending purchases reuse the earlier balance, so an insufficient payment was treated as enough to release shares. ExVul describes **49 reentries**. SlowMist counts **48 reentrant payFromERC20AndNotify calls**, plus the first payFrom call and a deepest payAndNotify. Both totals describe 50 purchases; this entry does not present the differing call descriptions as identical measurements.

ExVul reports **23.4167 ETH before gas**; SlowMist reports **23.41 ETH**, with a publication-time dollar estimate. These are reported realized proceeds, not a separate sum to add to the BOSS tokens or their quoted share value. SlowMist describes pledging the acquired BOSS as collateral to mint ZCHF and then exchanging it, rather than simply selling all shares directly. Its **55,625 ZCHF** mint includes **33,375 to the attacker and 22,250 to a reserve**; the full mint is not the attacker's proceeds. The transaction alone is not independent proof of attack cause or ownership; those conclusions are attributed to the researchers' analyses.

The original [ExVul post](https://x.com/exvulsec/status/2136710495243501969) and [SlowMist post](https://x.com/SlowMist_Team/status/2136829400729735275) were read through the public copies listed above because the native pages were inaccessible. Reposts of these alerts are not counted as additional independent sources. The cited reports do not establish a vendor-approved fix, all affected deployments, final issuer loss, recovered funds or compensation. Operators should preserve evidence and verify remediation with the provider before restoring an exposed route.
