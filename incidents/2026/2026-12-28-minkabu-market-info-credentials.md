---
title: Minkabu confirms financial-information service leak affecting about 280,000 ID/password records
level: 4
date: '2026-12-28'
tags:
- Minkabu
- credentials
- data breach
summary: Minkabu confirms a third party viewed about 280,000 ID/password records, 2,300 names and 120 email addresses in a corporate market-information service. Counts may overlap and are not a user total. These are viewing-service credentials, not bank-account logins; users should change the affected and reused passwords.
splash: Users of the affected corporate FX and commodity-futures information-viewing service; bank-account credentials are not the listed logins.
wipe: Use the usual official service website to change the affected password and any identical or similar passwords used elsewhere.
inTheWild: 'yes'
inTheWildNote: Minkabu confirms unauthorized database access and viewing of the listed information.
cves: []
fixed: []
timeline:
- date: Dec 21, 2026
  title: Unauthorized database access confirmed
  body: Minkabu begins investigating and confirms a third party viewed information held by the login-information database. The notice does not establish when intrusion began.
- date: Dec 25, 2026
  title: Privacy-regulator report submitted
  body: The company says it reported to Japan’s Personal Information Protection Commission on this date.
- date: Dec 28, 2026
  title: Company discloses record categories and password instructions
  body: The notice gives potentially overlapping counts, says access was blocked and necessary fixes at the affected point completed, and continues verification and scope/root-cause investigation. Notifications are being coordinated through business partners.
checklist:
- title: Change exposed and reused passwords through known sites
  hint: Open the official viewing service through your usual bookmark or known provider, not a message link. Change its password and promptly change identical or similar passwords on other services. The notice does not disclose whether the affected passwords were hashed, so do not invent an encoding claim or use an assumed hash format to dismiss exposure.
- title: Verify your service and personal scope
  hint: Ask the business partner supplying your market-information service which login and fields were involved. Minkabu’s published contact is https://minkabu.co.jp/contact/. The approximately 280,000 ID/password, 2,300 name and 120 email-address counts may overlap; do not add them into unique people. The service has no trading or fund-transfer function, and these are not financial-institution-account logins.
- title: Reject impersonation and follow verified updates
  hint: Independently verify email, SMS or calls claiming to be Minkabu, a business partner or a financial institution. Avoid their URLs, attachments and requests for personal/authentication information. Retain notices and any suspicious sign-in evidence for the provider. Follow original disclosures for notification completion, fix effectiveness and any revised scope; blocked access is not the final investigation.
sources:
- name: Minkabu December 28 original TDnet disclosure
  url: https://www.release.tdnet.info/inbs/140120261228504603.pdf
  primary: true
  says: Two-page company notice confirms December21 detection, viewed data categories and possible overlap, viewing-only service exclusions, blocked access and point fixes, December25 regulator report, ongoing scope checks and password/contact instructions.
---

Minkabu confirms third-party viewing of login data in part of its corporate financial-information service. It lists **about 280,000 ID/password records**, **2,300 names** and **120 email addresses**. Those categories may overlap; there is no established unique-user total. Confirmed credential exposure at this scale supports L4.

The affected service displays FX and commodity-futures information. It cannot trade financial products or move money, and the exposed logins are not bank-account credentials. Password storage format, entry method and final individual scope are not disclosed.

The company says it blocked access, completed necessary corrections at the affected point and reported to the privacy regulator on December 25. It is still checking effectiveness, related weaknesses and other systems, and arranging user guidance through partners. It says this occurred on a different system from its earlier media-service incident and sees no direct link; do not combine the cases or import the older case’s counts.
