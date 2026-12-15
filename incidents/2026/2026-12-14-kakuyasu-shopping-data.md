---
level: 4
date: '2026-12-14'
updated: '2026-12-15'
tags:
- HitoMile
- Kakuyasu
- data breach
ecosystems: []
inTheWild: 'yes'
inTheWildNote: HitoMile confirms customer data was taken through unauthorized access.
cves: []
fixed: []
title: Kakuyasu confirms personal data from 1,291,116 accounts leaked
summary: HitoMile confirms Kakuyasu shopping data from 1,291,116 accounts leaked. December 15 adds corporate names and invoice-payment information. Passwords, cards and bank accounts are excluded. Individual emails are due by December 16; watch for impersonation and verify unfamiliar orders.
splash: 1,291,116 Kakuyasu shopping accounts; corporate accounts also have company and invoice-payment information involved.
wipe: Verify the notice through HitoMile, check individual scope and unfamiliar orders, and reject fake delivery or payment requests.
timeline:
- date: Dec 11, 2026
  title: Unauthorized access takes customer information
  body: The company dates access and data leakage to this day, detects it and blocks the source. Its displayed clock times have no explicit timezone, so no UTC conversion is made.
- date: Dec 14, 2026
  title: Original public disclosure identifies account count
  body: The issuer reports 1,291,116 accounts with names, birth dates, sex, addresses, phone numbers and email addresses. It stops the abused program and continues service with stronger monitoring.
- date: Dec 15, 2026
  title: Updated notice adds corporate information
  body: The corporate notice adds company names for corporate accounts and corporate invoice-payment information. It excludes passwords/hashes, cards and bank-account information; police reporting is still being prepared.
- date: Dec 16, 2026 (scheduled)
  title: Individual email notices are due
  body: The company plans notices to registered email addresses by this date; the deadline is not proof they have all arrived.
- date: Dec 18, 2026 (scheduled)
  title: Dedicated telephone support is planned
  body: A toll-free incident line is planned; the company will publish its number when available. The existing inquiry form is available now.
checklist:
- title: Verify your individual scope through the corporate notice
  hint: Open https://www.hitomile.co.jp/topics/20261214_notice.html independently and check the registered email account for the notice planned by December 16. Ask which fields apply, especially corporate company names and invoice-payment information added December 15. The count is accounts, not a verified unique-person total. The company says personal information of members who withdrew before the intrusion was deleted and is outside scope; do not assume the same for other historical records.
- title: Reject fake delivery and payment contacts
  hint: Expect possible email, SMS, phone and delivery impersonation using leaked names and contact details. Do not open suspicious URLs or attachments or provide passwords, card details or verification codes. For business invoices, independently confirm unexpected payment requests or changed bank details through a known company contact; this is a precaution for exposed invoice information, not a confirmed invoice-fraud finding.
- title: Report unfamiliar orders through the published inquiry form
  hint: Use https://www.kakuyasu.co.jp/sellers/Kakuyasu/inquiry?from=inquiry_top for unrecognized orders, deliveries or scope questions. Do not call a number from an unsolicited message. The special toll-free line is only planned for December 18; check the company page for the number when published. Preserve suspicious messages and order references without circulating leaked datasets.
- title: Follow containment and investigation without assuming new losses
  hint: HitoMile blocked the source, stopped the abused program, checked related programs and strengthened monitoring; service continues. Follow further external assessment and notices. Passwords including hashes, cards and bank-account information are excluded, so the vendor does not require an incident-specific password reset. Use a unique strong password as general protection. No confirmed misuse/public dump, compensation result or published CVE/fix version is supplied.
sources:
- name: HitoMile original issuer disclosure dated December 14
  url: https://tdnet-pdf.kabutan.jp/20261214/140120261214596368.pdf
  primary: true
  says: Original two-page issuer disclosure establishes public date, 1,291,116 accounts, six initial fields, access sequence, containment, planned individual notices and support.
- name: HitoMile corporate notice and Q&A updated December 15
  url: https://www.hitomile.co.jp/topics/20261214_notice.html
  primary: true
  says: Full updated original adds corporate company/invoice information, excludes passwords/hashes/cards/bank accounts, explains withdrawn-member deletion and ongoing service, confirms PPC report and keeps police consultation/report preparation distinct.
---

HitoMile disclosed on **December 14** that unauthorized access to its **Kakuyasu Net Shopping** customer-information system leaked data from **1,291,116 accounts**. The count is not a verified total of distinct people. Its **December 15 update** adds **company names for corporate accounts and corporate invoice-payment information** to the original list: name, birth date, sex, address, phone and email. Large-scale confirmed customer-data theft supports L4.

The intrusion and data leakage occurred on **December 11**. The source gives 20:40 for access, 22:27 for detection and 22:47 for blocking, without an explicit timezone; those clock times are not converted to UTC. The company attributes the access to a program flaw in the customer-information system, stops that program, checks related programs and strengthens monitoring while service continues. July external security testing had not discovered this particular flaw. No specific vulnerability class, CVE, vendor patch or attacker identity is established; an API authorization example in later commentary is not a confirmed cause.

The company excludes **passwords, including password hashes, credit-card details and bank-account information**. It says the affected EC system did not retain card data, and members who withdrew before the intrusion are outside scope because their personal data is deleted daily. It has not confirmed public dark-web disclosure or misuse; absence of observed misuse does not undo the confirmed leakage.

Individual email notices are planned by **December 16**. Do not treat an absent email before that deadline as clearance. The updated Q&A says the Personal Information Protection Commission report has been made, while police consultation/reporting is **being prepared**. Further external security investigation and assessment are planned. The inquiry form is available now; the dedicated telephone line is only planned for **December 18**, with its number to be published. No completed compensation or final external assessment is announced.
