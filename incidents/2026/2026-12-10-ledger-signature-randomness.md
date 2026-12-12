---
title: Ledger fixes biased signature randomness across eight apps; exposed Taproot accounts need migration
level: 3
date: '2026-12-10'
updated: '2026-12-12'
tags:
- Ledger
- hardware wallet
- private keys
- Taproot
summary: Ledger confirms biased signature randomness can expose a key after enough signatures. Bitcoin app 2.6.0 corrects the Taproot path, but previously exposed accounts need migration. Seven more device apps require OS/app updates. Recovery phrases are unaffected. Reported drains remain unverified as exploit losses.
splash: Pre-2.6.0 Bitcoin-app Taproot spenders; seven other apps with many signatures from one key. Recovery phrases are unaffected.
wipe: Update OS/apps through Ledger Wallet, then migrate exposed accounts; original Nano S Taproot users must move to bc1q. Verify on-device addresses.
inTheWild: disputed
inTheWildNote: Researcher reports drains; correlated on-chain sweeps do not establish exploit losses.
cves: []
fixed:
- product: Ledger Bitcoin app (Nano S Plus, Nano X, Nano Gen5, Flex, Stax)
  version: 2.6.0
  status: Corrected app; migrate previously exposed accounts after updating
- product: Ledger Stax OS
  version: 1.11.2
  status: Update, then reinstall latest affected device apps
- product: Ledger Flex OS
  version: 1.7.2
  status: Update, then reinstall latest affected device apps
- product: Ledger Nano Gen5 OS
  version: 1.2.2
  status: Update, then reinstall latest affected device apps
- product: Ledger Nano X OS
  version: 2.8.2
  status: Update, then reinstall latest affected device apps
- product: Ledger Nano S Plus OS
  version: 1.7.2
  status: Update, then reinstall latest affected device apps
- product: Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi, Solar device apps
  version: Latest via My Ledger
  status: Vendor says fixes available; individual app version numbers not supplied in the notice
timeline:
- date: Nov 12, 2026
  title: Bitcoin app 2.6.0 predates public security disclosure
  body: The vendor changelog uses day-month-year and dates 2.6.0 to this day. Ledger later identifies it as the corrected Bitcoin app; its changelog does not name the Taproot flaw.
- date: Dec 10, 2026
  title: Researcher reports a potential Taproot-key exposure
  body: Robert Clarke says affected users had drained Taproot addresses while other addresses under the same recovery phrase were untouched, and that technical details were sent privately to Ledger. No public technical write-up accompanies this warning.
- date: Dec 11, 2026
  title: Ledger confirms the Bitcoin-app scope and migration sequence
  body: For Taproot accounts that sent bitcoin using a Bitcoin app below 2.6.0, treat the whole account as potentially exposed. Update supported devices/apps before moving funds; a new address in the same Taproot account is insufficient. Original Nano S gets separate bc1q migration instructions.
- date: Dec 11, 2026
  title: SDK investigation extends the same issue to seven other apps
  body: Ledger identifies Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi and Solar, provides five OS update versions and requires affected apps to be reinstalled. It attributes biased one-time secrets to SDK range conversion, not the Secure Element hardware RNG or recovery-phrase generation; the full technical report is pending.
- date: Dec 11, 2026
  title: Galaxy revises correlated sweeps, without proving exploit losses
  body: Its later count is 25 sweeps totaling 5.67 BTC, replacing 22 and 1.1 BTC. The update adds an initially missed December 5 sweep, an owner-reported November 24 sweep and one after the warning. These are unverified correlations, not a confirmed Ledger victim or theft total.
checklist:
- title: Identify the affected app, account type and prior signing
  hint: For Bitcoin, check whether the account uses Taproot (bc1p) and ever sent bitcoin with a Ledger Bitcoin app older than 2.6.0. Ledger says receive-only Taproot, Native SegWit (bc1q), nested SegWit and legacy are outside this Bitcoin issue. The threshold is the Bitcoin app version, not a universal Ledger OS version. For Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi or Solar, review repeated signing from the same address/key. The vendor does not give a universal safe signature count; do not use Galaxy’s approximate 55-input research filter to clear an account.
- title: Update supported devices and apps before migrating Bitcoin
  hint: For Nano S Plus, Nano X, Nano Gen5, Flex and Stax, open Ledger Wallet > My Ledger and update Ledger OS first if needed to install Bitcoin app 2.6.0, then install that app update. For the seven additional apps, use the listed model-specific OS update, confirm it is genuine on the device screen, then reinstall affected apps from My Ledger and verify they are current. OS installation alone is not evidence that each app is updated. The vendor reports fixes available but does not enumerate those seven apps’ numeric versions.
- title: Move previously exposed accounts after updating
  hint: Ledger recommends moving affected Taproot funds to a new recovery phrase generated on the updated device; at minimum use a different account or a Native SegWit bc1q address. The next address in the same Taproot account is not enough. Verify the destination on the hardware screen. Keep access to the existing account/backup until migration is confirmed; do not wipe your only access while funds remain there. For the seven other apps, users who repeatedly signed from the same address should move funds to a new account after updating. An app update prevents future vulnerable signing but cannot make a previously exposed private key secret again.
- title: Follow the original Nano S route separately
  hint: 'For Bitcoin Taproot on the original Nano S, Ledger says to move funds promptly to Native SegWit bc1q with a fee sufficient for quick confirmation, verify the address on the device and stop using Taproot in the old account. Do not assume the five newer models’ Bitcoin app 2.6.0 instructions apply. For the seven additional apps on Nano S, updated apps are available on Ledger OS 2.1.0: update OS if required, then update apps and migrate repeatedly used signing accounts. That OS baseline is not a replacement for the separate Bitcoin migration.'
- title: Preserve transaction evidence and use official support for losses
  hint: Retain your app/OS versions, model, account type, public addresses, signing/transaction history and timestamps for official support or incident response. The cited reports do not establish a definitive victim list; absence from a research sample does not clear an account. A matching sweep alone cannot establish an attacker, device compromise, this vulnerability as the cause or the confirmed loss. Galaxy’s 52,000-address/1,211-BTC screening population includes any signer, not only Ledger, and is not a victim count. No completed compensation or reimbursement program is established in these notices.
- title: Install only through Ledger Wallet and protect recovery access
  hint: Independently open the existing Ledger Wallet application and official Ledger channels. The company says it will not call, DM, send an update link or request your 24 words. Never enter the recovery phrase into a website or disclose it to someone offering migration or reimbursement help. Avoid reusing Bitcoin addresses after remediation. The existing recovery-phrase generation is unaffected by this flaw; the recommended new phrase is a migration destination, not evidence that every seed was leaked.
sources:
- name: Ledger original Bitcoin Taproot security notice
  url: https://x.com/Ledger/status/2131323321278943706
  says: December 11 app-version scope, receive-only/non-Taproot exclusions, ordered app update and account migration, five supported models and separate original Nano S route; recovery phrases unaffected.
  primary: true
- name: Ledger original completed-investigation and seven-app notice
  url: https://x.com/Ledger/status/2131432810787283039
  says: December 11 SDK randomness range-conversion finding; five OS versions, seven apps, OS then app reinstall/migration, original Nano S OS 2.1.0 baseline. Hardware RNG and recovery-phrase randomness unaffected; detailed report pending.
  primary: true
- name: Robert Clarke original December 10 disclosure
  url: https://x.com/robertjfclarke/status/2131155113192329631
  says: Reports helping people with drained Taproot addresses and a privately supplied proof. Its early OS-2.6.0 wording is superseded for remediation by Ledger’s Bitcoin-app-2.6.0 definition; no public exploit write-up or confirmed loss count.
  primary: true
- name: Galaxy original scope-measurement thread
  url: https://x.com/glxyresearch/status/2131256199534280881
  says: Initial 22 sweeps/1.1 BTC and approximate signing-count screen; 52,000 addresses/1,211 BTC includes all signers, not only Ledger. These are research correlations, not independently confirmed exploit losses.
  primary: true
- name: Galaxy original revised sweep count
  url: https://x.com/glxyresearch/status/2131439309857169701
  says: December 11 revision to 25 sweeps/5.67 BTC; adds a missed December 5 event, owner-reported November 24 event and post-warning sweep. Unspent is a publication-time observation, not a current balance or proof of cause.
  primary: true
- name: Ledger Bitcoin app 2.6.0 original changelog
  url: https://raw.githubusercontent.com/LedgerHQ/app-bitcoin/2.6.0/CHANGELOG.md
  says: Explicit dd-mm-yyyy format dates 2.6.0 to November 12, 2026; the listed changes do not explicitly disclose the Taproot security flaw. Corrected security version is established by the later vendor notice.
  primary: true
---

Ledger confirms a software flaw in how its SDK converts hardware randomness into one-time secrets for certain signature schemes. A small bias can expose a private key once enough signatures from that key are collected. The Secure Element hardware random-number generator and the randomness used to generate recovery phrases are not the cause. The same investigation covers **Bitcoin Taproot plus seven device apps: Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi and Solar**. A detailed technical report is still pending.

The Bitcoin exposure is specific: a Taproot **bc1p account that sent bitcoin with a Ledger Bitcoin app older than 2.6.0** should be treated as potentially at risk. Ledger excludes receive-only Taproot accounts, Native SegWit, nested SegWit and legacy from this Bitcoin issue. Clarke’s initial warning called the boundary “Ledger OS 2.6.0”; the later vendor instructions define it as **Bitcoin app 2.6.0**, with different OS versions for different models. The app’s changelog dates 2.6.0 to **November 12**, before the December 10 public warning, and does not explicitly identify this security flaw.

For Nano S Plus, Nano X, Nano Gen5, Flex and Stax, update Ledger OS if needed and **install Bitcoin app 2.6.0 before moving affected funds**. Ledger recommends a newly generated phrase on the updated device, or at least a different account or bc1q address. Another address within the same Taproot account is insufficient. The original Nano S instead has an immediate bc1q migration route. An upgrade cannot revoke any private key already recovered from old signatures; verify the destination on the device and preserve recovery access until the migration is confirmed.

The broader SDK response requires **Stax OS 1.11.2, Flex 1.7.2, Nano Gen5 1.2.2, Nano X 2.8.2 or Nano S Plus 1.7.2**, followed by reinstalling the affected device apps. For the original Nano S, the seven app updates are available on OS 2.1.0. The vendor does not provide the seven individual app version numbers in this notice. Repeated signers using those apps should migrate to a new account after updating. These are separate model/app prerequisites, not one universal version checker.

Clarke reports helping people whose Taproot balances were drained. Galaxy’s latest, **unverified correlation** is **25 sweeps and 5.67 BTC**, replacing its initial **22 and 1.1 BTC**; the revised set includes a November 24 owner-reported event as well as December events. Its broader **52,000-address/1,211-BTC** estimate excludes exchanges/bridges but includes any signer and is not a Ledger-only exposure or victim total. Neither a sweep nor this screen proves that the SDK flaw caused a theft. This remains L3 for a confirmed mainstream-wallet key-exposure flaw with disputed exploitation attribution; the vendor has not established a final loss total or compensation outcome in the cited notices.
