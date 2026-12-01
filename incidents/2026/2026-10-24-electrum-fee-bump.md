---
title: "Electrum fee-bump flaw: Litecoin Foundation confirms losses in outdated Electrum-LTC"
level: 4
date: 2026-10-24
updated: '2026-12-01'
tags: [Electrum, Bitcoin, exploited]
ecosystems: [electrum]
summary: "A malicious server can replace a pending payment; a fee bump then signs a payment to the attacker. Electrum's fix is 4.8.3. On December 1, the Litecoin Foundation confirmed losses in outdated Electrum-LTC and urged users to stop using it and prefer maintained Litecoin wallets."
splash: "Electrum before 4.8.3 or outdated Electrum-LTC on a malicious main server; loss requires signing the substituted transaction"
wipe: "Upgrade Bitcoin Electrum to 4.8.3 or newer; stop outdated Electrum-LTC, prefer maintained Litecoin wallets, verify downloads and full outputs before signing"
inTheWild: yes
inTheWildNote: "Electrum maintainers and the Litecoin Foundation confirm exploitation and losses"
cves:
  - id: CVE-2026-117601
    name: Malicious-server substitution of an unconfirmed transaction
    description: "A server hides a broadcast and supplies a conflicting transaction with invalid signatures; a manual replace-by-fee operation can authorize the attacker payment."
fixed:
  - product: Electrum
    version: 4.8.3
    status: "Checks wallet-owned input signatures before accepting mempool transactions"
timeline:
  - date: Oct 11, 2026
    title: First private report identifies a substituted transaction
  - date: Oct 18, 2026
    title: A second user privately reports losing funds after a fee bump
  - date: Oct 23, 2026
    title: The fixed 4.8.3 source is tagged
  - date: Oct 24, 2026
    title: Binaries and the public advisory are released
  - date: Oct 28, 2026
    title: Review verifies the maintainer advisory now identifies CVE-2026-117601
    body: This is the same flaw as GHSA-6jp4-8v48-cc5v, not an additional vulnerability or a new disclosure date.
  - date: Nov 4, 2026
    title: SEAL reports a 1.2 BTC fee-bump loss
    body: The response roundup describes one victim. Its relationship to the maintainer reports is unknown.
  - date: Dec 1, 2026
    title: Litecoin Foundation confirms exploitation and losses in outdated Electrum-LTC
    body: The Foundation warns against bumping fees or cancelling suspicious unconfirmed transactions and prefers other maintained Litecoin wallets. Its post gives no loss total or affected-version range.
checklist:
  - title: Upgrade Bitcoin Electrum before signing another transaction
    hint: "Use electrum.org and its GPG verification instructions; confirm the running application is 4.8.3 or newer"
  - title: Check complete outputs on every signing request
    hint: "Compare full destination addresses and amounts with the intended payment, including fee bumps. Reported attacker addresses copied the legitimate address's last four characters; suffix matching is insufficient"
  - title: Use a server you actually trust
    hint: "The advisory excludes clients connected to trusted servers, such as their own. Switching to an arbitrary public server does not establish trust; upgrade anyway"
  - title: Review suspicious pending transactions without signing them
    hint: "Compare wallet history and transaction IDs with an independent trusted view. Preserve conflicting transaction details and server information for investigation. A suspicious entry alone does not prove funds moved"
  - title: Stop using outdated Electrum-LTC before another fee bump
    hint: "The Litecoin Foundation recommends maintained alternatives such as Litecoin Core, hardware wallets or Nexus Wallet; do not bump or cancel suspicious pending transactions. For users staying with Electrum-LTC, ltc-electrum.github.io lists 4.8.3.1 and signature-verification instructions, and that release's notes include this fix. Verify downloads and every full output; never enter a seed into a support message or website"
sources:
  - name: Electrum security advisory
    url: https://github.com/spesmilo/electrum/security/advisories/GHSA-6jp4-8v48-cc5v
    says: "Active attacks, two reports, one reported loss, prerequisites, affected versions and disclosure timeline"
    primary: true
  - name: Electrum fix commit
    url: https://github.com/spesmilo/electrum/commit/90fe30822561e515a9d2d6e5a352cc07780999eb
    says: "Validates signatures for wallet-owned inputs of mempool transactions"
    primary: true
  - name: Electrum 4.8.3 release notes
    url: https://raw.githubusercontent.com/spesmilo/electrum/4.8.3/RELEASE-NOTES
    says: "October 23 source release is a security update"
    primary: true
  - name: Electrum official downloads
    url: https://electrum.org/
    says: "Official downloads and GPG verification instructions; the current site lists 4.8.4, above the 4.8.3 security threshold"
    primary: true
  - name: Security Alliance incident-response roundup
    url: https://radar.securityalliance.org/seal-weekly-stats-28-oct-3-nov-2026/
    primary: true
    says: Reports one 1.2 BTC loss tied to the fee-bump flaw. Overlap with maintainer reports is unknown.
  - name: Litecoin Foundation original Electrum-LTC warning
    url: https://x.com/LTCFoundation/status/2127857761748988341
    primary: true
    says: "Original December 1 warning read in full during review; the web reader returned 403, but ordinary public HTTP access succeeded and matched the public copy"
  - name: Public copy of the Litecoin Foundation warning
    url: https://teapaw.org/LTCFoundation/status/2127857761748988341
    primary: true
    says: "Full Foundation post confirms exploitation and losses, explains the fee-bump trap and recommends maintained Litecoin alternatives; the copy is the same statement, not independent corroboration"
  - name: Electrum-LTC download site
    url: https://ltc-electrum.github.io/
    primary: true
    says: "Lists 4.8.3.1 released October 27, download signatures and backup instructions; identifies Electrum-LTC as a community port unsupported by Electrum Technologies"
  - name: Electrum-LTC 4.8.3.1 release notes
    url: https://raw.githubusercontent.com/ltc-electrum/electrum-ltc/4.8.3.1/RELEASE-NOTES
    primary: true
    says: "Includes the October 23 4.8.3 security-update notes linking the same malicious-server fee-bump advisory"
---

The malicious server withholds a newly broadcast payment and inserts a conflicting transaction with attacker-controlled outputs into the wallet's pending history. Its old signatures are invalid for those changed outputs. If the user then signs a replacement to increase the fee, the replacement authorizes the attacker payment.

This needs a malicious main server and a further user signature. It is not automatic seed theft. The original payment may never have reached Bitcoin peers. Even a transaction previously checked on a hardware wallet must be checked again when signing a fee bump.

Version 4.8.3 rejects invalid signatures on inputs belonging to the wallet before accepting mempool history. It does not turn this light client into a full consensus validator: incoming unconfirmed payments remain outside that added check.

The project received two reports and says one reporter lost money. It gives no total loss or wider victim count. Active exploitation in a widely used wallet warrants L4; no broader loss estimate is inferred.

**Update, October 28:** The maintainer advisory now identifies this same vulnerability as **CVE-2026-117601**, also tracked as **GHSA-6jp4-8v48-cc5v**. The October 24 disclosure date and Electrum 4.8.3 fix are unchanged; the advisory does not specify when the CVE was added.

SEAL’s November 4 incident-response roundup reports one victim lost 1.2 BTC to the malicious-server fee-bump flaw. The roundup does not establish whether this is the loss already reported by the maintainers. Keep the reported amount separate from any wider loss estimate. The 4.8.3 fix and output-verification steps still apply.

**Update, December 1:** The Litecoin Foundation now confirms that the same malicious-server fee-bump mechanism is being exploited against outdated **Electrum-LTC**, with actual losses. This Litecoin port is distinct from the Bitcoin Electrum application. The Foundation describes a pending transaction with invalid signatures and attacker-controlled outputs, often using an address with a matching four-character suffix. Signing a fee bump makes the redirected payment valid. It advises stopping outdated Electrum-LTC, avoiding both fee bumps and cancellation of suspicious pending transactions, and preferring other maintained Litecoin wallets such as Litecoin Core, hardware wallets or Nexus Wallet.

The Foundation says an update is forthcoming but supplies no version range or release date. Separately, the community port's download site already lists **4.8.3.1**, released October 27; its tagged release notes include the upstream 4.8.3 security fix and the same GHSA. These are different statements: do not treat the Foundation's wording as proof that the existing release lacks the fix, or promise a new release date. The site provides signature-verification links and advises backing up the wallet/seed before upgrading. Use a verified Litecoin wallet and check full destinations and amounts before any transfer; the Bitcoin Electrum download is not a Litecoin migration destination.

No Litecoin victim count, total stolen amount or overlap with the earlier Bitcoin reports is established. The old Bitcoin 1.2 BTC report must not be relabelled as an LTC loss. No new CVE, automatic seed extraction, or Litecoin network compromise is established by this warning.
