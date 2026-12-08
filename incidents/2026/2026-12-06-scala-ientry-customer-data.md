---
title: SIGMA reports possible exposure of 79,798 customer records through Scala i-entry
level: 4
date: '2026-12-06'
tags:
- Scala
- SIGMA
- data breach
- passwords
summary: SIGMA says its i-entry provider reported unauthorised access and traces of customer-data retrieval. Up to 79,798 email-deduplicated records may include site passwords. Its online shop is separate; affected services hold no payment data. Change reused passwords elsewhere now. The cause and final scope remain under investigation.
splash: Users of SIGMA’s Japanese product registration, Professional Service member pages and trial-campaign forms hosted through i-entry.
wipe: Change reused passwords on other services directly; verify SIGMA notices and use its dedicated support contact for individual exposure.
inTheWild: 'yes'
inTheWildNote: SIGMA reports supplier-confirmed unauthorised access and traces of data retrieval.
cves: []
fixed: []
timeline:
- date: Dec 4, 2026
  title: Provider reports access to the i-entry environment
  body: SIGMA says Scala Communications notified it that night of unauthorised access across i-entry and traces of retrieval from SIGMA’s database. The reported access window is 03:28–18:11, without a stated timezone; those clock times are not converted to UTC.
- date: Dec 6, 2026
  title: SIGMA publishes its customer notice
  body: The notice identifies 79,798 potentially exposed records after email-address deduplication, including site passwords, and asks users to change reused passwords elsewhere.
- date: Dec 7, 2026
  title: Dedicated support contact opens
  body: A second notice supplies customer-support phone numbers and an email address, while repeating the scope and ongoing investigation.
checklist:
- title: Change reused passwords on other services now
  hint: Open each other service through its known site or app and replace any password reused with the affected SIGMA service. Use unique passwords. SIGMA has not disclosed the password-storage format; do not assume the potentially exposed passwords are protected by a particular hashing scheme. Follow a verified SIGMA reset instruction when available rather than a link in an unsolicited message.
- title: Check the affected service and your individual notice
  hint: The affected services are Japanese online product registration, SIGMA Professional Service member pages and trial-campaign application forms. The Sigma online shop runs separately and is excluded; the affected services do not hold payment data. Contact info@sigma-photo.co.jp or the dedicated numbers 0120-9977-88 / 044-989-7436, obtained from the official second notice, to ask about your record.
- title: Verify messages using an independent channel
  hint: SIGMA warns about impersonating email, phone calls and SMS. Do not follow unexpected links or reply with passwords or verification codes. Reopen the official notice yourself and use its published support contact, especially when a message already knows your name or address.
- title: For organisations using i-entry, confirm your own scope
  hint: Inventory data entrusted to Scala Communications and ask the provider for your tenant’s access/retrieval evidence, containment and notification requirements. SIGMA’s 79,798 records are its own scope, not the total across i-entry clients or a confirmed count of unique people. The cause, full provider-wide impact and completed remediation are not established by these customer notices.
sources:
- name: SIGMA original December 6 customer notice
  url: https://www.sigma-global.com/jp/news/2026/12/06/012483/
  says: First-party affected-customer notice reports the provider’s access/retrieval findings, possible fields, 79,798 email-deduplicated records, exclusions and reused-password advice. It is not a provider forensic report.
  primary: true
- name: SIGMA December 7 dedicated-contact notice
  url: https://www.sigma-global.com/jp/news/2026/12/07/012484/
  says: Repeats the original scope and supplies dedicated contact details; investigation and coordination with the provider continue. Same company origin, not independent corroboration.
  primary: true
---

SIGMA disclosed on December 6 that Scala Communications’ **i-entry** environment had suffered unauthorised access. The provider told SIGMA on December 4 that it had found traces of customer information being retrieved from SIGMA’s database. SIGMA describes **79,798 potentially exposed records after deduplicating email addresses**, not confirmed theft of every listed field or a count of unique victims. Possible password exposure at this scale supports L4.

The possible fields are names, addresses, telephone numbers, email addresses and the affected sites’ passwords. The scope covers Japanese product registration, SIGMA Professional Service member pages and trial-campaign forms. SIGMA’s online shop uses another system and is excluded; the affected services do not hold credit-card or other payment information. Password storage, the entry technique and any CVE are undisclosed.

SIGMA’s access-window clock times have no stated timezone, so this timeline uses dates only. It is investigating with the provider and proceeding with regulatory reports; that does not establish completed reporting or final remediation. The December 7 update adds support contacts, not a final forensic result or compensation.

Use a unique password elsewhere immediately if you reused the affected password. Other i-entry customers should establish their own scope with the provider; do not extrapolate SIGMA’s count to the whole service. The provider’s separate, earlier i-ask incident is not evidence that these two services share an intrusion or root cause.
