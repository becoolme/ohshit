---
title: Bebop settlement-signature exploit affects two market makers; $5.24 million frozen
level: 4
date: '2026-12-06'
tags: [Bebop, DeFi, signatures, market makers]
summary: Bebop reports a December 5 settlement-contract signature-validation exploit affecting two market makers for about $5.3 million, with $5.24 million frozen. It says user wallets and approvals were not exposed. Options is back online; RFQA and bopAMM restoration remain pending. Frozen funds are not confirmed returned funds.
splash: Market makers exposed to the affected Bebop settlement contract; the project says user wallets and approvals were not exposed.
wipe: Affected makers should verify remediation through Bebop’s established channels; confirm product availability before resuming settlement.
inTheWild: 'yes'
inTheWildNote: Bebop confirms exploitation of settlement-contract signature validation affecting two makers.
cves: []
fixed: []
timeline:
- date: Dec 5, 2026
  title: Reported settlement-contract exploit
  body: Bebop later dates the signature-validation attack to this day and says only market makers could be targeted. It reports two affected makers and approximately $5.3 million involved.
- date: Dec 6, 2026
  title: Bebop reports frozen assets and partial service restoration
  body: The project says $5.24 million has been frozen and all services were paused within 20 minutes of the first report. It reports coordination with market makers and SEAL 911; Options is back online, with bopAMM and RFQA to follow. No completed asset return is announced.
checklist:
- title: Verify the affected settlement path before restarting maker activity
  hint: Use your established Bebop contact and independently opened https://bebop.xyz to obtain contract-specific remediation and authorization guidance. The public notice gives no affected contract address, fixed deployment or technical signing prerequisites; do not assume an upgrade or approval reset is a complete fix. As a precaution, keep the affected settlement flow paused until its remediation is verified.
- title: Preserve maker records and reconcile frozen versus returned assets
  hint: Save your own settlement transaction hashes, signing records and balances for Bebop’s incident response. Compare individual exposure with project-confirmed recovery notices; about $5.3 million affected and $5.24 million frozen are different measures. Freezing is not repayment, and the notice supplies no refund completion or independently verified net-loss total. No public hunting indicators are listed.
- title: Check each product’s recovery separately
  hint: The project reports Options back online while bopAMM and RFQA are to follow; confirm actual availability through established Bebop channels before retrying work. It separately says Options, RFQA and BopAMM were not affected and their funds were not at risk. Operational pauses do not expand the stated exploit scope to ordinary user wallets or approvals. Do not sign unsolicited recovery transactions or share a seed phrase.
sources:
- name: Bebop original incident disclosure
  url: https://x.com/bebop_dex/status/2129674584764891244
  primary: true
  says: December 6 disclosure dates the exploit to December 5, limits it to market makers, reports two affected makers, about $5.3 million affected and $5.24 million frozen, service pauses and product-specific restoration.
- name: Public copy of Bebop’s complete disclosure
  url: https://teapawt.org/bebop_dex/status/2129674584764891244
  says: Full text of the same project statement, including user-wallet/approval exclusions, unaffected products and coordination with SEAL 911. A copy, not independent corroboration.
---

Bebop reports that an attacker exploited **signature validation in its settlement contract on December 5**. The project says the attack could target only market makers, with **two makers affected for about $5.3 million**. Confirmed exploitation supports L4. It has not published the affected contract address, detailed signing prerequisites, a CVE or a verified fixed deployment in this notice.

Bebop says **$5.24 million has been frozen**. This is a containment claim, not confirmation that the assets were returned, that compensation has been paid or that final net losses are known. The figures come from the project and have not been independently reconciled here; do not add the frozen amount to the affected amount.

The project says **user wallets and approvals were not exposed**, and that **Bebop Options, RFQA and BopAMM were unaffected, with no funds at risk**. Those are its scope statements, distinct from its precautionary service shutdown: it says all services were paused within **20 minutes of the first report**, not necessarily within 20 minutes of the attack’s start. It reports working with market makers and SEAL 911; the statement is not independent SEAL confirmation.

As of the disclosure, Options is back online, while bopAMM and RFQA are expected to follow. No exact recovery deadline, final technical report, completed fund return or compensation process is supplied. Makers need verified contract-specific instructions; ordinary users should not infer that their seed phrases or approvals were stolen from this report.
