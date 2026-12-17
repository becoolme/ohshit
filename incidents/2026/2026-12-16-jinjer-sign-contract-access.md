---
title: jinjer confirms unauthorized viewing of e-signature data and six contract PDFs
summary: jinjer reported unauthorized access to Jinjer Sign. It confirmed viewing of personal information for 31 people and possible viewing for 128 more, across 81 contracts from 41 customers. Six contract PDFs were displayed to the third party. Jinjer Sign remains suspended.
splash: Jinjer Sign contract creators, signers and copied recipients, plus certain jinjer employees and former employees.
wipe: Verify unexpected signature requests independently, coordinate document review with jinjer, and track the official restart.
inTheWildNote: jinjer confirmed misuse of signer-side authentication and viewing of personal data.
level: 4
date: '2026-12-16'
tags:
- saas
- data-leak
- japan
inTheWild: 'yes'
timeline:
- date: Dec 13, 2026
  title: Unauthorized access and service suspension
  body: The company reports unauthorized access between approximately 11:30 and 16:40 in its local notice. It says it suspended all services at 16:47 and started investigating.
- date: Dec 14, 2026
  title: Other services restart
  body: The provider restored its other services at 07:00 in its local notice, while Jinjer Sign remained offline.
- date: Dec 15, 2026
  title: Regulators notified
  body: jinjer reported the incident to Japan’s privacy regulator and the Kanto Bureau of Telecommunications.
- date: Dec 16, 2026
  title: Company discloses viewing scope
  body: The provider published affected contract and personal-information counts and said it changed authentication settings and was reviewing signer-side authentication.
checklist:
- title: Verify unexpected signature invitations
  hint: Confirm requests directly with the contract counterparty through an existing channel. Avoid unsolicited links and never disclose passwords or verification codes. Report impersonation using jinjer’s official contact form.
- title: Identify contracts and people in scope
  hint: Review your organization’s contract inventory and the vendor’s individual notification. Ask jinjer which contracts, recipients and documents were affected and coordinate with privacy and legal teams if confidential details were present.
- title: Confirm safe resumption
  hint: Use the vendor’s official notice and support form to confirm when Jinjer Sign can resume. Reconcile outstanding invitations with contract counterparties before resending them.
sources:
- name: jinjer original disclosure
  says: Confirms the service scope and data counts, sets out its notification and containment measures, and links its reporting form.
  url: https://jinjer.co.jp/news/post-14956/
  primary: true
---

jinjer confirmed that a third party abused authentication on a screen for contract counterparties. It found no contracts signed by the third party. At the time of its December 16 notice it had changed authentication settings, was reviewing the signer-side design and was keeping Sign offline pending safety checks. It did not report unauthorized access to customer information in its other services.

The reported scope was 81 contracts from 41 customers and 159 individuals. Logs confirmed viewing for 31 people, with possible viewing for the remaining 128. Signers and copied recipients had names, email addresses, phone numbers and company affiliations in scope. For creators, the scope included names and email addresses. Six contract PDFs from five customers were displayed, putting everything in those documents in scope. jinjer also confirmed viewing of employee and former employee information in its internal system on the same day and is notifying those people separately. It reported no evidence of subsequent misuse at disclosure.

jinjer plans individual contact for affected customers and individuals. Use its [official contact form](https://jinjer.co.jp/contact/general/) and select the Jinjer Sign inquiry category to verify requests or report suspicious contact.
