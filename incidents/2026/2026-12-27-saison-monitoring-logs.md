---
title: Credit Saison confirms monitoring-system log theft and possible customer-data exposure
level: 4
date: '2026-12-27'
tags:
- Credit Saison
- UC Card
- monitoring
- data breach
summary: Credit Saison confirms logs were taken from an internal monitoring system. Possible exposure includes identifiers and 5,919 service/system token records; key customer-authentication tokens were invalidated. UC separately reports15 customer-number records. The figures overlap and are not a confirmed victim total.
splash: Certain Saison-issued and UC card customers whose data appeared in monitoring logs; scope varies by issuer and field.
wipe: Use your card issuer’s official app/site to review activity and sign in again if needed; verify notices and reject requests for codes.
inTheWild: 'yes'
inTheWildNote: Saison confirms unauthorized monitoring access and third-party acquisition of logs.
timeline:
- date: Nov 28, 2026
  title: Initial access through an incompletely disabled built-in ID suspected
  body: Saison estimates this entry date; it is an investigative assessment, not a fully established timeline.
- date: Dec 1, 2026
  title: Added plugin tries to obtain cloud credentials
  body: The company finds traces of a credential-retrieval attempt using an added plugin and says the attempts identified so far failed.
- date: Dec 17–24, 2026
  title: Logs obtained, then monitoring system stopped
  body: Suspicious log-retrieval actions occurred December 17–21. On December 24 Saison confirmed unauthorized access, stopped the system and blocked external access.
- date: Dec 27, 2026
  title: Saison and UC publish category-specific exposure
  body: Saison discloses provisional per-field figures and token invalidation; UC Card separately reports15 internal-customer-number records. Notices for identified Saison-issued card customers are planned from December 28.
checklist:
- title: Identify the issuer and your individual exposure
  hint: Use the issuer printed on your card or statement. Saison’s categories include one person’s email/Net Answer ID, encrypted emails for 172 people, encrypted addresses for 147, encrypted names/birth dates for 4 each, customer identifiers for 1,562 and 5,919 service/system token records. Two employees’ emails are also possibly exposed. Counts overlap; do not add them into a total or read footnote1/2 as leading digits. UC-group-issued cards have a separate15-record internal-customer-number scope, excluding names, addresses, phones, emails and card numbers.
- title: Reauthenticate and review activity through official channels
  hint: Saison says Net Answer, SAISON ID and its official LINE authentication tokens were invalidated and cannot now be used; some services may require a new login. Other internal identifiers/tokens were not all invalidated because the company says they are not authentication identifiers or immediately reusable for access. Token records are not login passwords. The notice reports no confirmed leakage of card numbers, expiry dates, PINs or security codes. Do not infer all customer sessions, passwords or payment cards were stolen.
- title: Verify notices and use the correct support route
  hint: Do not enter login details, PINs or codes through unexpected email/SMS links or provide them to unsolicited callers. Open the official app/site for statements, payment settings or re-login. Saison-issued card notices are planned from December 28, not completed. For Saison-issued cards the notice lists0120-040-300,10:00–17:00,December 28–January 31 excluding January 1–3; Net Answer/At U Net forms require login. UC-group customers use03-6893-4270,09:00–17:00,December 27–January 31 excluding January 1–3.
- title: Track final scope and containment findings
  hint: The company reports confirmed log theft but only possible per-field exposure, no resulting unauthorized use found so far, and continued monitoring. Incomplete built-in-ID invalidation is a suspected entry cause; the observed cloud-credential collection attempt failed. No product CVE, patch version, final unique-customer count or completed recovery/compensation is disclosed.
sources:
- name: Credit Saison original December 27 notice
  url: https://www.saisoncard.co.jp/customer-support/information/20261227/
  primary: true
  says: Log theft, estimated built-in-ID entry, failed cloud-credential attempt, provisional overlapping exposure rows, token invalidation, exclusions, notice schedule and support.
- name: UC Card original notice for Saison-issued cards
  url: https://www2.uccard.co.jp/important/pop/20261227.html
  primary: true
  says: Reproduces the Saison scope with table cells separating footnotes from1,562 people and 5,919 records; same incident and company evidence.
- name: UC Card original notice for UC-group-issued cards
  url: https://www2.uccard.co.jp/important/pop/20261227_uc.html
  primary: true
  says: Separately reports15 internal-customer-number records and field exclusions; individual contacts and authority reporting are planned, not declared complete.
---

Credit Saison confirms that an intruder obtained log data from an internal monitoring system. It suspects initial access through an incompletely disabled built-in ID on November 28. A plugin added December 1 tried to collect cloud credentials, but the attempts identified so far **failed**. Confirmed log theft and possible customer authentication-data exposure support L4; the record does not establish a successful cloud-account takeover.

Saison’s December 27 table describes **possible**, overlapping field exposure, not a final person or stolen-record total. Its customer-identifier row is **1,562 people**, and its service/system-token row is **5,919 records**; adjacent footnote numbers are not extra digits. Some personal fields were encrypted, without a claim they were decrypted. Net Answer, SAISON ID and official LINE authentication tokens have been invalidated. No leakage of card numbers, expiry dates, PINs or security codes is confirmed.

UC Card’s separate notice for **UC-group-issued cards** identifies **15 internal-customer-number records**, not the Saison-issued-card field list. It excludes names, addresses, phones, emails and card numbers. The shared monitoring incident belongs in one entry, with these issuer-specific cohorts kept separate. Notification and final investigation are still in progress; absence of detected misuse does not establish final recovery.
