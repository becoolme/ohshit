---
title: NETSTARS reports unauthorized access to its hotel billing service
summary: NETSTARS confirmed unauthorized access to StarPay-Biz for Hotel. Some billing and transaction records were viewable for about 50 minutes and may have been obtained. The company reported full service restoration on December 15.
splash: StarPay-Biz for Hotel merchants and people whose data appeared in affected hotel billing and corporate transaction records.
wipe: Verify invoice and payment requests through the hotel or your established merchant contact, and review any individual notice.
inTheWildNote: NETSTARS confirmed unauthorized access that exploited an access-control weakness.
level: 4
date: '2026-12-15'
tags:
- SaaS
- hospitality
- data leak
inTheWild: 'yes'
timeline:
- date: Dec 8, 2026
  title: Hotel billing data becomes viewable during unauthorized access
  body: NETSTARS blocked access to the management interface, worked to fix the weakness and restored access to the interface that day. Some functions stayed offline.
- date: Dec 15, 2026
  title: NETSTARS discloses potential data exposure and then restores service
  body: NETSTARS gives the record limits, says it is contacting merchants and working through them to reach individuals, and adds that all functions returned after security checks.
checklist:
- title: Verify messages about reservations or invoices
  hint: Open your booking or invoice through the hotel’s usual channel. Confirm unexpected links, attachments, payment changes or requests for personal data by calling a known contact. Keep any suspicious message for reporting.
- title: Check your specific merchant notice
  hint: Merchants should use their established NETSTARS contact to confirm record scope and notification steps. Individuals can contact their hotel or use the NETSTARS address in the notice, pr_nss@netstars.co.jp.
sources:
- name: NETSTARS incident disclosure and restoration update (Japanese)
  says: Documents the access-control issue, possible data scope, service boundaries and December 15 restoration.
  url: https://www.netstars.co.jp/notification/20031/
  primary: true
---

NETSTARS says the affected product handles hotel billing and payment administration for businesses. The December 8 intrusion made certain records viewable for about 50 minutes. External acquisition remains possible. The company says its separate StarPay payment and settlement systems and other products were outside the incident.

The notice describes up to 677 web billing records, potentially including billing names and email addresses, and up to 5,440 corporate transaction records with the lead booker’s name. Some notes could name guests. One record contained a mobile phone number. NETSTARS identifies up to 3,599 payment-history records without name, email or phone fields. Some in-scope data contained the last four digits of one-time virtual cards. Full card numbers and security codes were excluded. These record limits do not give the number of individuals affected.

NETSTARS restored all features after checking their safety on December 15. Its investigation into exposure and its notification process continue. L4 reflects confirmed exploitation of the billing service’s access controls.
