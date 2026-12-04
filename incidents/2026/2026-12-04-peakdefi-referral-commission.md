---
title: PEAKDEFI fund referral commissions manipulated with a flash loan, Defimon reports
level: 4
date: '2026-12-04'
tags:
- PEAKDEFI
- DeFi
- flash loan
summary: Defimon reports flash-loan manipulation of an Ethereum PEAKDEFI fund’s referral commissions, producing about 33,800 USDC in payouts. The 50 million USDC loan was repaid; the report gives no completed recovery or fix.
splash: The Ethereum PeakDeFiFund instance identified by Defimon; commission redemption trusts a temporary balance rather than sustained deposits.
wipe: Verify your fund address against the report, preserve transaction records and await verified project guidance; reject recovery-signature requests.
inTheWild: 'yes'
inTheWildNote: Defimon reports a referral exploit and links its transaction, attacker and fund.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Referenced Ethereum transaction executes
  body: Etherscan records the successful transaction at 12:40:11 UTC. Its transfers include a 50 million USDC loan, deposits and withdrawal of that principal, commission payouts and loan repayment. Transfers corroborate movement, not the vulnerability or ownership by themselves.
- date: Dec 4, 2026
  title: Defimon publishes its referral-manipulation analysis
  body: The researcher attributes the payouts to commission redemption using a flash-inflated current balance. It estimates about 33,800 USDC paid across the controlled referrer and its up-line, distinct from its claimed retained proceeds. The explorer instead routes the swapped ETH to an address labelled BuilderNet; final net proceeds are not established.
checklist:
- title: Establish whether your position uses the identified fund
  hint: Compare your existing position records with Ethereum fund 0x07cdb44fa1e7eceb638c12a3451a3dc9ce1400e4 in Defimon’s original report. The report concerns this fund’s referral accounting; it does not establish that all PEAKDEFI products, its wallet or launchpad were compromised. Avoid new interactions with that instance pending verified project guidance.
- title: Preserve evidence and distinguish payout from borrowed capital
  hint: Save your position and transfer records. Defimon links transaction 0xf73b9bd1eadcbbe58695b1bf2ec84a27c360ef3bb94d58e30e6570e21f07aef7, attacker 0x72aee6fc4cd538001ad3d30d7b5df2ba6f5097d9 and fund 0x07cdb44fa1e7eceb638c12a3451a3dc9ce1400e4. Compare relevant interactions and timing; a match alone does not prove your position was compromised. The 50 million USDC is repaid loan principal, not a theft total, and gross commissions are not net proceeds. Defimon’s retained-ETH estimate conflicts with the explorer’s BuilderNet-directed ETH transfer; do not treat that ETH as verified attacker profit.
- title: Require a verified fix and recovery statement
  hint: Follow the project’s independently verified channels and the original research for affected deployments, disabled commission paths, repaired accounting and recovery terms. The cited report gives no fixed release, pause, completed repayment to victims or compensation plan. Do not infer those from the successful loan repayment; never share a seed phrase or sign an unsolicited recovery approval.
sources:
- name: Defimon original PEAKDEFI referral-manipulation report
  url: https://x.com/DefimonAlerts/status/2128832225487536158
  primary: true
  says: Researcher describes flash borrowing, depositUSDC and immediate referral commission redemption, approximately 33,800 USDC in gross payouts, repayment of loan principal, estimated retained proceeds and three linked investigation identifiers.
- name: Referenced Ethereum transaction on Etherscan
  url: https://etherscan.io/tx/0xf73b9bd1eadcbbe58695b1bf2ec84a27c360ef3bb94d58e30e6570e21f07aef7
  primary: true
  says: Public transaction record corroborates the timestamp and token movements, including 33,819.894047 USDC leaving the fund for commission distribution and repayment of 50 million USDC; also shows the swapped 1.067747872611611149 ETH sent to an address labelled BuilderNet. It does not independently establish malicious intent, ownership or root cause.
---

Defimon’s December 4 analysis describes exploitation of a PEAKDEFI fund on Ethereum. A temporary 50 million USDC deposit enabled immediate referral payouts without requiring capital to remain deposited. The analysis concerns an executed exploit, rather than a hypothetical test; the precise accounting explanation remains attributed to the researcher.

The researcher says the attacker registered a controlled referrer, called `depositUSDC()` and redeemed through `peakReferralRedeemCommissionForCycle` in the fund’s logic. Roughly 33,800 USDC was distributed between the referrer and its up-line. The full loan principal was withdrawn and repaid; Defimon estimates the attacker retained about 15,200 USDC and 1.07 ETH after a swap. However, the explorer shows the swapped 1.067747872611611149 ETH paid to an address it labels BuilderNet, rather than retained at the reported attacker address. Defimon’s retained-ETH estimate is therefore not verified; ultimate recipient ownership and final net proceeds remain unresolved. These are different measures, not additive loss totals. The explorer records commission transfers of 33,819.894047 USDC and loan repayment, but transactions alone do not prove the reported mechanism or ultimate fund ownership.

No project-confirmed final scope, fixed version, service pause, recovery or compensation is supplied by these sources. Do not extend the finding to unrelated PEAKDEFI deployments or to Morpho merely because it supplied the repaid flash loan. Users should reconcile their own fund address and records through trusted channels before accepting any proposed remedy.
