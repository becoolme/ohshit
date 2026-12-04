---
title: DAISO confirms theft of 266,080 store special-order records after administrator access was stolen
level: 4
date: '2026-12-04'
tags:
- DAISO
- data breach
- retail
summary: DAISO confirms unauthorized administrator access exposed 266,080 special-order records, including names, phone numbers, order details and some email addresses. New store special orders are paused; normal stores, online shops and collection of accepted orders continue.
splash: Store special-order customers from February 18, 2021 through November 30, 2026; 266,080 records, not a unique-person count.
wipe: Verify individual notices through DAISO; reject order-themed credential or payment requests and track the investigation.
inTheWildNote: DAISO says access logs confirm customer information was viewed and obtained.
timeline:
- date: Nov 30, 2026
  title: Access disruption triggers investigation
  body: DAISO begins investigating and changes the administrator ID as a precaution.
- date: Dec 1, 2026
  title: Special-order system closed
  body: After detecting possible unauthorized access, DAISO closes the system and stops new orders. It subsequently finds logs confirming customer information was viewed and obtained.
- date: Dec 3, 2026
  title: Authorities notified
  body: DAISO reports to the Personal Information Protection Commission and contacts the local police.
- date: Dec 4, 2026
  title: Public disclosure and individual notification plan
  body: The company identifies 266,080 special-order records and plans phased SMS, phone and email notifications from December 4; website and store notices cover customers difficult to reach individually.
checklist:
- title: Check your special-order notice through a known DAISO channel
  hint: Independently open the December 4 company notice or use DAISO customer support at 0120-152-206, 09:00–17:30 excluding Sundays and holidays. The scope concerns store special orders placed during the stated period; it is not all shoppers or all online accounts.
- title: Do not trust a message just because it knows your order
  hint: The company warns about impersonation using product names. Do not open unexpected links or attachments or enter personal information in response. DAISO says it will not ask for card numbers, PINs or passwords by email, SMS or phone. Verify an individual notification independently; genuine outreach is also planned from December 4.
- title: Separate the paused service from unaffected purchases
  hint: New special-order acceptance is stopped across all stores. DAISO says normal store operations, its Net Store and Online Shop remain available, and already accepted special orders can still be collected normally. Ask your store through a known channel about an existing order; do not pay a new fee demanded by an unsolicited message.
- title: Track the final investigation and your own affected fields
  hint: The notice lists names, phone numbers, optionally supplied emails and product/quantity/collection-store details. It says cards, bank accounts, addresses, birth dates and passwords were not stored in this system. Entry-path investigation continues with outside specialists and the contractor; no completed remediation, restart date or public IoCs are announced.
sources:
- name: DAISO December 4 original incident notice, complete three-page PDF
  url: https://www.daiso-sangyo.co.jp/wp-content/uploads/2026/12/cebb524ac5ae51e506d5a38c002c45b7.pdf
  primary: true
  says: Confirms administrator-privilege compromise, log-proven access/acquisition, 266,080 special-order records, fields and exclusions, system closure, authority reports, notification routes and unaffected services.
inTheWild: 'yes'
cves: []
fixed: []
---

DAISO disclosed the breach on December 4. An attacker obtained administrator privileges in an internally operated store special-order system on a company-managed server; logs confirm customer information was viewed and acquired. The initial entry path remains under investigation. Confirmed theft at this scale supports L4.

The affected set comprises 266,080 records for store special-order applications made from February 18, 2021 through November 30, 2026. This is the registration/order period, not a proven intrusion window or unique victim count. Fields are names, phone numbers, some voluntarily registered email addresses and order details (product, quantity and collection store). DAISO says the system held no card data, bank accounts, addresses, dates of birth or passwords.

After a November 30 disruption, DAISO investigated and changed the administrator ID. It closed the system on December 1, then confirmed data acquisition from logs. Regulatory and police reports followed December 3. Phased individual notifications are planned from December 4. New special orders are paused, while ordinary stores, online shops and collection of already accepted orders remain available. No resulting secondary harm has been confirmed; this does not rule out future targeted phishing. Investigation and security improvements continue.
